# Traffic Dashboard — Backend

> **대규모 실시간 3D 교통 시뮬레이션의 백엔드 시스템**
> 수천 대 차량의 최단 경로 탐색, 실시간 이동 동기화, 그리고 클라이언트와의 양방향 통신을 담당합니다.

<!-- 데모 GIF/스크린샷 자리: docs/demo.png 등으로 교체하세요 -->
<!-- ![demo](docs/demo.gif) -->

---

## 소개

도로망 위에서 동시에 움직이는 **수천 대의 가상 차량**을 시뮬레이션하고, 각 차량의 위치·진행률과 도로별 혼잡도를 **실시간으로 프론트엔드에 스트리밍**하는 서버입니다.

대규모 동시 객체를 다룰 때 발생하는 **네트워크 I/O 병목**, **경로 탐색 연산 비용**, **동시성** 문제를 해결하는 데 초점을 두었습니다.

**한눈에 보는 특징**

- 도로망 그래프를 메모리에 적재해 **밀리초 단위 최단 경로(Dijkstra)** 탐색
- **Payload Batching**으로 초당 수만 건의 메시지를 **초당 10회 전송**으로 압축
- **병렬 스트림**으로 수백 대 차량 경로를 동시 계산
- 1초 주기로 **상위 10개 혼잡 도로** 집계·브로드캐스트
- **WebSocket(STOMP)** 기반 실시간 양방향 통신

---

## 기술 스택

| 분류        | 기술                         | 버전   |
| ----------- | ---------------------------- | ------ |
| 언어        | **Java**                     | 17     |
| 프레임워크  | **Spring Boot**              | 3.5.11 |
| 보안        | **Spring Security**          | 6.5.8  |
| 실시간 통신 | **Spring WebSocket (STOMP)** | —      |
| 빌드        | **Gradle**                   | 8.14.4 |
| 직렬화      | **Jackson**                  | —      |

> 저장소(DB)는 사용하지 않습니다. 도로망은 정적 JSON을 **인메모리 그래프**로 적재하는 설계로, 실시간 경로 탐색 성능을 우선했습니다.

---

## 시스템 아키텍처

### 전체 구성

```mermaid
flowchart LR
  subgraph FE["Frontend (React + R3F)"]
    UI[3D Dashboard]
  end
  subgraph BE["Backend (Spring Boot)"]
    C[TrafficController]
    SS[TrafficSimulationService]
    PS[PathService · Dijkstra]
    NS[NodeService]
    GM[(GraphMemoryManager<br/>in-memory graph)]
    BRK[[STOMP Broker]]
  end

  UI -- "REST: 배차 / 노드 조회" --> C
  C --> SS
  C --> PS
  C --> NS
  SS --> PS
  PS --> GM
  NS --> GM
  SS -- "@Scheduled 100ms / 1s" --> BRK
  BRK -- "STOMP: positions / top-roads" --> UI
```

### 시뮬레이션 & 브로드캐스트 흐름

```mermaid
sequenceDiagram
  participant FE as Frontend
  participant C as TrafficController
  participant SS as TrafficSimulationService
  participant PS as PathService
  participant BRK as STOMP Broker

  FE->>C: POST /dispatch/bulk (차량 N대)
  C->>SS: startBulkMove(requests)
  SS->>PS: findShortestPath() ×N (parallelStream 병렬 계산)
  SS-->>SS: ConcurrentHashMap에 VehicleInfo 등록
  loop 매 100ms (@Scheduled)
    SS->>SS: 전 차량 move(0.1) + 진행률 계산
    SS->>BRK: BatchedPositionPayload (단일 메시지)
    BRK-->>FE: /topic/vehicle/positions
  end
  loop 매 1s (@Scheduled)
    SS->>BRK: 상위 10개 혼잡 도로
    BRK-->>FE: /topic/vehicle/statistics/top-roads
  end
```

---

## 핵심 기술과 트러블슈팅

<details>
<summary><b>1. Payload Batching을 통한 네트워크 병목 최소화</b></summary>

- **이슈:** 수천 대 차량이 100ms마다 각자의 위치를 개별 웹소켓 메시지로 보내면 초당 수만 건의 I/O가 발생해 서버 스레드 고갈·클라이언트 마비로 이어질 수 있습니다.
- **해결:** 스케줄러(`@Scheduled(fixedRate=100)`)에서 활성 차량의 상태(진행률, 노선 정보)를 일괄 연산하고, 모든 데이터를 **단일 객체(`BatchedPositionPayload`)로 묶어 초당 10회만** 전송하는 배칭 기법을 적용했습니다. I/O가 전체 성능을 좌우하므로 메시지 수를 줄이는 것이 핵심이었습니다.
- 참고: [TrafficSimulationService.java](src/main/java/dashboard/service/TrafficSimulationService.java#L63-L108)

</details>

<details>
<summary><b>2. 병렬(Parallel) 스트림을 활용한 경로 탐색 최적화</b></summary>

- **이슈:** 프론트엔드에서 수백 대의 차량을 한 번에 생성 요청할 때, 차량마다 수행하는 최단 경로 탐색은 무거운 연산이라 싱글 스레드 순차 처리 시 응답 지연이 발생합니다.
- **해결:** `requests.parallelStream()`으로 최단 경로 계산을 여러 CPU 코어에 분배했습니다.
- 참고: [TrafficSimulationService.java](src/main/java/dashboard/service/TrafficSimulationService.java#L47-L61)

</details>

<details>
<summary><b>3. Dijkstra 기반 최단 경로 탐색</b></summary>

- **설계:** `PriorityQueue`(최소 힙)로 다음 방문 노드를 결정하고, `distanceMap`(최소 누적 거리)과 `prevRoadEdgeMap`(역추적)으로 경로를 복원합니다. 시간복잡도 **O((V+E)logV)**.
- 도로망은 **정방향/역방향 양방향 간선**으로 구성되어 양방향 통행을 지원합니다. 간선 가중치는 **하버사인(Haversine) 거리**로 산출합니다.
- 참고: [PathService.java](src/main/java/dashboard/service/PathService.java#L23-L90)

</details>

<details>
<summary><b>4. 실시간 혼잡도 집계</b></summary>

- **설계:** `@Scheduled(fixedRate=1000)`로 매초 활성 차량을 현재 주행 중인 도로(`parentRoadId`) 기준으로 `groupingBy + counting` 집계한 뒤, 내림차순 정렬해 **상위 10개**만 전송합니다. 차량의 진행률로 현재 위치한 간선을 역산해 정확한 도로를 판정합니다.
- 참고: [TrafficSimulationService.java](src/main/java/dashboard/service/TrafficSimulationService.java#L110-L155)

</details>

<details>
<summary><b>5. 동시성 안전 설계</b></summary>

- 활성 차량은 `ConcurrentHashMap`으로 관리하고, 브로드캐스트는 접근 시점의 스냅샷을 순회(약한 일관성)하여 락 경합을 피했습니다. 통계의 미세한 staleness는 허용 가능한 트레이드오프입니다.
- 주행이 끝난 차량은 같은 틱에서 `removeIf(VehicleInfo::isFinished)`로 지연 제거해 순회 오버헤드를 줄였습니다.

</details>

---

## API / 통신 명세

### REST (`/api/traffic`)

| Method | Path             | 요청 본문 / 파라미터                           | 응답                                 | 설명                           |
| ------ | ---------------- | ---------------------------------------------- | ------------------------------------ | ------------------------------ |
| `POST` | `/dispatch`      | `{ vehicleId, startNodeId, endNodeId, speed }` | `Vehicle [id] is ready`              | 단일 차량 배차                 |
| `POST` | `/dispatch/bulk` | `{ requests: [DispatchRequest...] }`           | `N vehicles dispatched successfully` | 다수 차량 일괄 배차(병렬 계산) |
| `GET`  | `/nearest`       | `?lng={}&lat={}`                               | `{ "nodeId": "lng,lat" }`            | 좌표에서 가장 가까운 노드      |
| `GET`  | `/nodeIds`       | —                                              | `{ "nodes": ["lng,lat", ...] }`      | 전체 노드 목록                 |

### WebSocket (STOMP)

| 항목            | 값                                                                  |
| --------------- | ------------------------------------------------------------------- |
| 연결 엔드포인트 | `/ws-dashboard` (+ SockJS fallback)                                 |
| 구독 prefix     | `/topic`                                                            |
| 차량 위치 토픽  | `/topic/vehicle/positions` — `BatchedPositionPayload`, **100ms**    |
| 혼잡도 토픽     | `/topic/vehicle/statistics/top-roads` — `List<TopEdgeStat>`, **1s** |
| 전송 튜닝       | 메시지 1MB · 송신 버퍼 5MB · 송신 타임아웃 10s                      |

---

## 프로젝트 구조

```
src/main/java/dashboard/
├── TaeApplication.java            # Spring Boot 진입점
├── controller/TrafficController   # REST API
├── service/
│   ├── TrafficSimulationService   # 시뮬레이션 + 스케줄러 브로드캐스트
│   ├── PathService                # Dijkstra 최단 경로
│   └── NodeService                # 노드 조회
├── manager/GraphMemoryManager     # 인메모리 그래프(노드맵 + 인접리스트)
├── state/VehicleInfo              # 차량 주행 상태(진행률)
├── dto/                           # record 기반 DTO
├── config/                        # SecurityConfig, WebSocketConfig
├── handler/GlobalExceptionHandler # @RestControllerAdvice 전역 예외 처리
└── utils/Geo                      # 하버사인 거리 등 지오 연산
src/main/resources/static/split_edges.json   # 도로망 그래프 데이터(~363KB)
```

**레이어 구성:** `Controller → Service → Manager(graph)`. 모든 DTO는 불변 `record`로, 서비스는 생성자 주입으로 구성했습니다. 그래프는 애플리케이션 기동 시 `@PostConstruct`에서 JSON을 역직렬화해 노드/간선을 메모리에 적재합니다([GraphMemoryManager.java](src/main/java/dashboard/manager/GraphMemoryManager.java)).

---

## 실행 방법

**요구사항:** JDK 17+

```bash
# 개발 실행
./gradlew bootRun

# 빌드 후 실행
./gradlew build
java -jar build/libs/*.jar
```

- 서버: `http://localhost:8080`
- 프론트엔드(`http://localhost:5173`)의 CORS/Origin이 기본 허용되어 있습니다. 함께 실행하면 시뮬레이션을 확인할 수 있습니다.

---

## 연관 저장소

> [프론트엔드 깃허브 저장소](https://github.com/literate-t/dashboard-frontend)
