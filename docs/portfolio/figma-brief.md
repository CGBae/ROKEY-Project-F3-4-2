# 팜가드봇 Figma 제작 브리프

이 문서는 `docs/portfolio/포트폴리오디자인양식.png`를 시각 참고자료로 사용해 작성한 Figma 제작 지침이다.  
디자인 이미지를 그대로 복제하지 않고, 현재 팜가드봇 프로젝트에 맞는 페이지 구조와 시각 규칙으로 변환한다.

## 1. 디자인 참고자료 분석

### 그대로 유지할 요소

* 전체 분위기
  * 흰색 또는 밝은 회색 기반의 차분한 포트폴리오 톤
  * 장식보다 정보 계층과 여백을 우선하는 구성
* 페이지 비율과 레이아웃
  * 16:9 가로형 페이지
  * 넓은 좌우 여백과 정렬된 그리드
  * 한 페이지에 하나의 핵심 메시지만 강하게 배치
* 제목, 부제목, 본문 계층
  * 상단 또는 좌측 상단에 큰 제목
  * 제목 아래 짧은 설명과 핵심 태그 배치
  * 본문은 짧은 문장과 카드형 요약으로 구성
* 이미지와 텍스트 배치
  * 대표 이미지는 페이지의 45~60%를 차지하게 배치
  * 설명 텍스트는 이미지 옆 또는 아래에 정렬
* 반복 구조
  * 각 프로젝트 페이지가 제목, 핵심 문장, 이미지, 설명 카드, 페이지 번호를 반복한다.
* 카드, 태그, 구분선
  * 얇은 선, 작은 태그, 낮은 대비의 카드로 정보를 묶는다.
  * 기술 스택은 pill tag로 표시한다.
* 페이지 번호
  * 작은 크기로 모서리에 배치해 문서 흐름을 보여준다.

### 로봇 소프트웨어 포트폴리오에 맞게 수정할 요소

* 분위기
  * 제품 소개형 화면보다 시스템 통합 문서에 가깝게 구성한다.
  * 시각적 중심은 UI 예쁨이 아니라 센서, ROS2, 제어, 웹 연결 구조여야 한다.
* 색상
  * 기본: white, off-white, charcoal
  * 그룹 색상: muted green, teal, blue-gray, amber
  * 경고와 문제 해결: muted red만 제한적으로 사용
  * 기존 UI의 beige/brown 톤은 보조색으로만 사용한다.
* 대표 이미지
  * 웹 UI 스크린샷만 크게 쓰지 않는다.
  * 실제 로봇 영상 프레임, 관제 화면, 시스템 구조도를 함께 사용한다.
* 다이어그램
  * 기존 drawio 이미지를 그대로 넣기보다 Figma에서 편집 가능한 모듈 카드와 화살표로 다시 만든다.
  * topic, message type, QoS, frame 정보를 작은 라벨로 넣는다.
* 문제 해결 표현
  * “문제 → 원인 → 확인 → 해결 → 결과” 5단 구조를 사용한다.
  * 로그, 토픽, 코드 경로를 작은 근거 라벨로 표시한다.

### 사용하지 않을 요소

* 프로젝트 사실을 뒷받침하지 않는 장식 이미지
* 로봇·AI를 강조하기 위한 과도한 네온, 글로우, 미래풍 그래픽
* 긴 코드 캡처를 본문처럼 배치하는 방식
* 모든 정보를 한 페이지에 밀어 넣는 프로젝트 양식 복제
* 현재 코드와 다른 발표자료 수치를 큰 성과처럼 강조하는 방식

## 2. 프로젝트의 핵심 디자인 메시지

핵심 메시지는 다음 문장이다.

**개별 기능 개발자가 아니라, 센서·인식·좌표 변환·제어·웹 기능을 연결해 전체 로봇 동작을 완성한 시스템 통합형 소프트웨어 개발자**

페이지 전반에서 이 메시지가 보이도록 다음 원칙을 적용한다.

* 첫 페이지부터 “통합 흐름”을 보여준다.
* 기술 스택은 단순 나열하지 않고 역할과 연결한다.
* 구조도에는 topic, message type, 상태 전환을 표시한다.
* 문제 해결 페이지는 알고리즘 성능보다 통합 중 발생하는 신호 누락, 데이터 stale, 카메라 점유 문제를 중심으로 구성한다.
* 팀 전체 결과와 개인 담당 영역은 시각적으로 분리한다.

## 3. 권장 페이지 구성

프로젝트 내용과 자료가 충분하므로 6페이지 구성을 권장한다.

### 페이지 1. 프로젝트 개요

* 프로젝트명
* 한 줄 소개
* 기간과 인원
* 담당 역할
* 핵심 기술
* 대표 실행 이미지
* 프로젝트에서 보여주는 핵심 역량

### 페이지 2. 문제 정의와 전체 시스템

* 프로젝트 배경
* 해결 목표
* 하드웨어와 소프트웨어 구성
* 전체 데이터 흐름
* 로봇 시스템 아키텍처

### 페이지 3. 핵심 구현

* 고정 웹캠 감지와 map 좌표 변환
* AMR OAK-D RGB/Depth 위치 계산과 TF/Nav2 목표점 연결
* Nav2 순찰과 `cmd_vel` 추적 제어 연결
* 각 기능의 입력, 처리, 출력

### 페이지 4. 시스템 통합 구조

* ROS2 노드
* 토픽과 메시지 타입
* QoS
* 상태 전환
* 웹 bridge
* DB와 녹화 저장

### 페이지 5. 문제 해결

* one-shot ROS2 신호 누락 방지
* 카메라 장치 점유와 웹 표시 분리
* 오래된 target 데이터로 인한 잘못된 추적 전환 방지
* 변경 전후 흐름

### 페이지 6. 결과와 회고

* 최종 동작 기능
* 시뮬레이션 결과
* 검증 자료
* 한계
* 개선 방향
* GitHub와 Demo 링크

## 4. 페이지별 상세 명세

### 페이지 1

* 페이지 번호: 01
* 페이지 이름: 프로젝트 개요
* 전달 목적: 이 프로젝트가 로봇 시스템 통합 포트폴리오임을 첫 화면에서 보여준다.
* 가장 중요한 한 문장: 센서, 인식, ROS2 제어, 웹 관제를 연결해 유해동물 대응 AMR 시나리오를 구성했다.
* 제목: FarmGuard Bot
* 부제목: 유해동물 감지부터 AMR 출동, 추적, 복귀, 보고서 저장까지 연결한 로봇 시스템 통합 프로젝트
* 본문 문구:
  * 기간: 2026.07.06 ~ 2026.07.13 / 8명 팀 FarmGuardBot
  * 담당: 배철규, 시뮬레이션 및 시스템 통합
  * 고정 웹캠과 AMR OAK-D 카메라로 동물을 감지
  * ROS2 topic과 상태 전환으로 AMR 동작 연결
  * FastAPI/React UI에서 이벤트, 카메라, 보고서 관제
* 강조 문구: “개별 기능이 아니라 최종 로봇 동작 흐름을 통합”
* 사용할 이미지 파일:
  * `docs/portfolio/assets/실시간 화면 관제 페이지.png`
  * `docs/portfolio/assets/최종시연영상.MP4`에서 추출한 대표 프레임
  * `farmguard_bot/src/ui/frontend/public/images/farmguard_logo-removebg-preview2.png`
* 사용할 이미지의 권장 비율: 대표 이미지는 16:9, 로고는 작은 정사각형 또는 가로 로고
* 필요한 카드:
  * 프로젝트 정보 카드
  * 핵심 기술 태그
  * 본인 담당 역할 카드
* 필요한 다이어그램: 작은 전체 흐름 미니 다이어그램
* 텍스트와 이미지의 배치 비율: 이미지 55%, 텍스트 45%
* 시선이 가장 먼저 가야 할 요소: 대표 실행 이미지와 프로젝트명
* 포트폴리오디자인양식.png에서 참고한 부분: 큰 제목, 넓은 여백, 이미지 중심 첫 페이지
* 기존 양식에서 변경한 부분: 단순 소개가 아니라 시스템 통합 메시지를 첫 문장에 배치

### 페이지 2

* 페이지 번호: 02
* 페이지 이름: 문제 정의와 전체 시스템
* 전달 목적: 왜 이 시스템이 필요했고 어떤 구성 요소가 연결되는지 설명한다.
* 가장 중요한 한 문장: FarmGuard Bot은 감지, 판단, AMR 제어, 관제 기록을 하나의 대응 흐름으로 묶는다.
* 제목: Problem & System Overview
* 부제목: 유해동물 대응 시나리오를 위한 센서·로봇·웹 구성
* 본문 문구:
  * 사람이 농지를 지속 감시하는 부담을 줄이기 위한 자동 감지/출동 구조
  * 고정 카메라, AMR 카메라, ROS2 노드, 웹 관제 서버가 역할을 나누어 동작
  * 실제 구현과 계획 문서를 구분해 현재 코드 기준 구조만 표시
* 강조 문구: “감지 결과가 로봇 출동 명령과 관제 보고서로 이어지는 구조”
* 사용할 이미지 파일:
  * `docs/portfolio/assets/UI 시스템 구성도.png`
  * `docs/portfolio/assets/최종시스템구성도.drawio` 참고
* 사용할 이미지의 권장 비율: 구조도 16:9 또는 2:1
* 필요한 카드:
  * 문제 정의 카드
  * 시스템 구성 카드
  * 구현 범위/미확정 범위 카드
* 필요한 다이어그램: 전체 데이터 흐름도
* 텍스트와 이미지의 배치 비율: 다이어그램 60%, 설명 40%
* 시선이 가장 먼저 가야 할 요소: 센서에서 AMR과 UI로 이어지는 화살표
* 포트폴리오디자인양식.png에서 참고한 부분: 좌우 분할 레이아웃과 작은 설명 카드
* 기존 양식에서 변경한 부분: 발표자료식 시스템 소개가 아니라 실제 코드 기준 모듈만 표시

### 페이지 3

* 페이지 번호: 03
* 페이지 이름: 핵심 구현
* 전달 목적: 인식 결과가 로봇 제어에 필요한 정보로 바뀌는 과정을 보여준다.
* 가장 중요한 한 문장: 카메라의 픽셀과 depth 데이터는 ROS2 메시지로 정리되어 AMR 상태 전환과 제어에 사용된다.
* 제목: Perception To Robot Command
* 부제목: YOLO/Depth 결과를 좌표와 target 메시지로 변환
* 본문 문구:
  * 웹캠 bbox 하단 중심점 → homography → `map` 좌표
  * OAK-D RGB/Depth → YOLO 탐지 → Depth 기반 3차원 위치 계산
  * TF 기반 `map` 좌표 변환 → 객체 앞 안전거리 목표점 생성
  * Nav2 goal 접근 → 복귀 → 도킹
* 강조 문구: “인식값을 그대로 보여주는 데서 끝내지 않고 제어 입력으로 변환”
* 사용할 이미지 파일:
  * `docs/portfolio/assets/실시간 화면 관제 페이지.png`
  * `farmguard_bot/src/map_simul/clean_map_horizontal_center_exit.pgm`은 PNG로 변환 후 사용
* 사용할 이미지의 권장 비율: 인식 화면 16:9, 좌표 변환 미니 다이어그램 4:3
* 필요한 카드:
  * 고정 웹캠 구현 카드
  * AMR OAK-D 구현 카드
  * 추적 제어 입력 카드
* 필요한 다이어그램:
  * bbox foot point → homography → `PoseStamped`
  * RGB/Depth sync → `PointStamped`
* 텍스트와 이미지의 배치 비율: 이미지/다이어그램 50%, 구현 카드 50%
* 시선이 가장 먼저 가야 할 요소: bbox에서 map 좌표로 이어지는 화살표
* 포트폴리오디자인양식.png에서 참고한 부분: 이미지와 짧은 설명을 병렬 배치하는 방식
* 기존 양식에서 변경한 부분: 사용 기술 대신 입력·처리·출력 구조를 중심으로 구성

### 페이지 4

* 페이지 번호: 04
* 페이지 이름: ROS2 시스템 통합 구조
* 전달 목적: 노드, 토픽, QoS, 상태 전환, 웹 bridge가 어떻게 연결되는지 보여준다.
* 가장 중요한 한 문장: ROS2 topic과 상태 이벤트를 기준으로 인식, 순찰, 추적, 복귀, 보고서 저장을 연결했다.
* 제목: ROS2 Integration Flow
* 부제목: topic, QoS, state transition, web bridge
* 본문 문구:
  * `/undock_signal`은 mission trigger로 AMR 출동을 시작
  * `/robot11/animal_detected`와 `/robot11/yolo/animal_target`은 순찰 취소와 추적 시작 조건
  * `/tracking_done`, `/tracking_failed`, `/dock_start`, `/dock_done`으로 후속 상태 전환
  * 언도킹, 탐색, 객체 접근, 복귀, 도킹 상태 변경 시 `/status_event`를 발행해 UI에 반영
* 강조 문구: “상태 전환용 토픽과 인식 데이터 토픽을 분리해 통합”
* 사용할 이미지 파일:
  * `docs/portfolio/assets/UI 시스템 구성도.png`
  * `docs/portfolio/assets/데이터베이스.png`
  * `docs/portfolio/assets/통합 보고서 화면 1.png`
* 사용할 이미지의 권장 비율: 메인 구조도 16:9, DB/UI 보조 이미지 3:2
* 필요한 카드:
  * ROS2 topic 카드
  * QoS 카드
  * web bridge 카드
  * DB 저장 카드
* 필요한 다이어그램: 편집 가능한 ROS2 노드 그래프와 상태 시퀀스
* 텍스트와 이미지의 배치 비율: 다이어그램 65%, 보조 설명 35%
* 시선이 가장 먼저 가야 할 요소: ROS2 노드와 topic 연결선
* 포트폴리오디자인양식.png에서 참고한 부분: 반복 카드와 얇은 구분선
* 기존 양식에서 변경한 부분: 기술 스택 나열이 아니라 인터페이스 중심 구조도 사용

### 페이지 5

* 페이지 번호: 05
* 페이지 이름: 문제 해결
* 전달 목적: 통합 과정에서 발생할 수 있는 문제를 시스템 관점으로 분석하고 해결한 구조를 보여준다.
* 가장 중요한 한 문장: TF, DDS, Nav2, 네트워크 로그를 함께 확인해 실기기 통합 문제를 원인별로 분류했다.
* 제목: Integration Troubleshooting
* 부제목: TF timestamp, DDS shared memory, Nav2 planner, network 문제 분석
* 본문 문구:
  * one-shot 신호 누락 → `TRANSIENT_LOCAL` QoS와 반복 발행
  * 카메라 장치 점유 → 공유 프레임 파일 방식
  * stale target → freshness와 timeout 조건
  * `중간로그.webm`에서 TF extrapolation, message filter drop, RTPS shared memory, Nav2 local planner, packet loss 로그 확인
* 강조 문구: “개별 노드가 정상이어도 통합에서 실패할 수 있는 지점을 먼저 확인”
* 사용할 이미지 파일:
  * `docs/portfolio/assets/중간로그.webm`에서 00:05, 01:15, 01:35 부근 프레임 추출
  * 문제 해결 구조는 새 Figma 다이어그램으로 제작
  * 필요 시 `docs/portfolio/assets/실시간 화면 관제 페이지.png` 일부 crop
* 사용할 이미지의 권장 비율: 문제 해결 다이어그램 16:9
* 필요한 카드:
  * 문제 카드
  * 원인 카드
  * 확인 카드
  * 해결 카드
  * 결과 카드
* 필요한 다이어그램: before/after 상태 흐름
* 텍스트와 이미지의 배치 비율: 카드 55%, 다이어그램 45%
* 시선이 가장 먼저 가야 할 요소: “문제 → 원인 → 해결” 흐름
* 포트폴리오디자인양식.png에서 참고한 부분: 작은 카드 묶음과 여백
* 기존 양식에서 변경한 부분: 단순 회고가 아니라 코드 근거가 있는 통합 문제 해결 사례로 구성

### 페이지 6

* 페이지 번호: 06
* 페이지 이름: 결과와 회고
* 전달 목적: 구현 결과, 검증 범위, 한계와 개선 방향을 신뢰성 있게 정리한다.
* 가장 중요한 한 문장: 최종 기능과 검증 범위를 분리하고, 실제 로봇 적용을 위해 보강할 통합 과제를 명확히 정리했다.
* 제목: Result & Next Steps
* 부제목: 동작 결과, 시뮬레이션 검증, 남은 통합 과제
* 본문 문구:
  * 웹 UI와 보고서 저장 흐름 구현
  * TurtleBot4/OAK-D 실기기에서 언도킹, 객체 탐지, Depth/TF 좌표 변환, Nav2 접근, 복귀, 도킹 검증
  * 팀 공동 map simulation 500회 검증: 474회 성공, 26회 timeout, 94.8% 성공
  * 배철규 담당: 통합 시나리오 정의, 실행 로그 확인, 실패 사례 분류
  * 최종 시연 구간: 00:00~00:07 자율주행, 00:07~00:14 몰이 수행, 00:42~01:00 복귀·도킹
  * GitHub: `https://github.com/CGBae/ROKEY-Project-F3-4-2.git`
  * 보강 필요: launch 최신화, 모델 경로 config 분리, 문제별 해결 전후 캡처
* 강조 문구: “성과와 한계를 분리해 실제 시스템 개선 방향까지 제시”
* 사용할 이미지 파일:
  * `docs/portfolio/assets/통합 보고서 화면 1.png`
  * `docs/portfolio/assets/저장된 보고서 화면 1.png`
  * `docs/portfolio/assets/보고서 분석 화면 1.png`
  * `docs/portfolio/assets/최종UI시뮬레이션영상.webm` 링크 또는 QR
  * `docs/portfolio/assets/최종시연영상.MP4` 링크 또는 QR
  * `docs/portfolio/assets/중간로그.webm` 문제 해결 프레임
* 사용할 이미지의 권장 비율: UI 썸네일 16:9, 결과 카드 1:1 또는 4:3
* 필요한 카드:
  * 구현 결과 카드
  * 검증 카드
  * 한계 카드
  * 개선 방향 카드
  * GitHub/Demo 링크 카드
* 필요한 다이어그램: 결과 요약 타임라인
* 텍스트와 이미지의 배치 비율: 결과 카드 45%, 이미지 55%
* 시선이 가장 먼저 가야 할 요소: 최종 동작과 검증 결과
* 포트폴리오디자인양식.png에서 참고한 부분: 결과 이미지와 짧은 회고 문장 배치
* 기존 양식에서 변경한 부분: 배운 점을 과장하지 않고 구현 근거와 남은 과제로 정리

## 5. 시스템 구조도 명세

Figma에서 편집 가능한 구조도를 새로 제작한다.  
기존 drawio와 PNG는 참고 자료로만 사용하고, 현재 코드 기준의 노드와 인터페이스를 우선한다.

### 그룹 1. 센서와 입력

* 표시 이름: Tower Webcam
  * 역할: 농지 또는 실내 환경을 고정 시점에서 감시
  * 입력: camera frame
  * 출력: YOLO frame, bbox
  * 연결 방향: Tower Webcam → Tower World Detector
* 표시 이름: OAK-D RGB/Depth
  * 역할: AMR 전방 target 인식과 depth 측정
  * 입력: RGB image, depth image
  * 출력: 동물 bbox, depth patch
  * 연결 방향: OAK-D → Animal Depth Detector
* 표시 이름: Web Operator
  * 역할: 관제 UI에서 상태, 카메라, 보고서 확인
  * 입력: FastAPI 응답
  * 출력: 시뮬레이션 이벤트 API 요청
  * 연결 방향: Browser ↔ FastAPI

### 그룹 2. 인식과 판단

* 표시 이름: Tower World Detector
  * 역할: YOLO+ByteTrack, homography 기반 `map` 좌표 변환, 출동 이벤트 발행
  * 입력: webcam frame, `ground_homography.npy`
  * 출력:
    * `/world/animal_pose`: `geometry_msgs/PoseStamped`
    * `/undock_signal`: `std_msgs/Bool`
    * `/status_event`: `std_msgs/String`
  * 연결 방향: detector → AMR mission, detector → UI bridge
* 표시 이름: Animal Depth Detector
  * 역할: AMR 카메라 RGB/Depth 동기화, 동물 target 발행
  * 입력:
    * `/robot11/oakd/rgb/preview/image_raw`
    * `/robot11/oakd/stereo/image_raw`
  * 출력:
    * `/robot11/animal_detected`: `std_msgs/Bool`
    * `/robot11/yolo/animal_target`: `geometry_msgs/PointStamped`
  * 연결 방향: detector → Patrol Node, detector → Patrol Tracking

### 그룹 3. 좌표 변환과 경로 생성

* 표시 이름: Homography Mapping
  * 역할: camera pixel을 `map` 좌표로 변환
  * 입력: bbox foot point, homography matrix
  * 출력: map coordinate
  * 연결 방향: Tower World Detector 내부 처리로 표시
* 표시 이름: TF Map Transform
  * 역할: AMR 카메라 기준 객체 위치를 `map` 좌표로 변환
  * 입력: depth 기반 3차원 위치, TF tree
  * 출력: map coordinate
  * 연결 방향: Animal Depth Detector → TF Map Transform → Safe Goal Generator
* 표시 이름: Safe Goal Generator
  * 역할: 객체 앞 안전거리 목표점을 생성
  * 입력: object map coordinate, safety distance
  * 출력: Nav2 접근 goal
  * 연결 방향: Safe Goal Generator → TurtleBot4/Nav2
* 표시 이름: Nav2 Waypoint Patrol
  * 역할: 정해진 waypoint를 따라 순찰
  * 입력: `/patrol_start`, waypoint config
  * 출력: Nav2 followWaypoints goal, cancelTask
  * 연결 방향: Patrol Node → TurtleBot4/Nav2

### 그룹 4. 로봇 제어

* 표시 이름: AMR Undock
  * 역할: 출동 신호 수신 후 dock 상태 확인, undock 수행
  * 입력: `/undock_signal`
  * 출력: `/patrol_start`
* 표시 이름: Patrol Node
  * 역할: waypoint 순찰, target 감지 시 추적 전환, 완료 후 dock 요청
  * 입력:
    * `/patrol_start`
    * `/robot11/animal_detected`
    * `/robot11/yolo/animal_target`
    * `/tracking_done`
    * `/tracking_failed`
    * `/dock_done`
  * 출력:
    * `/tracking_start`
    * `/dock_start`
* 표시 이름: Patrol Tracking
  * 역할: target 중심 정렬, depth lock, odom 기반 접근, target clear 확인
  * 입력:
    * `/tracking_start`
    * `/robot11/yolo/animal_target`
    * `/robot11/animal_detected`
    * `/robot11/odom`
  * 출력:
    * `/robot11/cmd_vel`
    * `/tracking_done`
    * `/tracking_failed`
* 표시 이름: AMR Dock
  * 역할: dock 시작 신호 수신 후 docking 수행
  * 입력: `/dock_start`
  * 출력: `/dock_done`

### 그룹 5. 웹과 외부 시스템

* 표시 이름: FastAPI ROS Bridge
  * 역할: ROS2 status event와 AMR 카메라를 웹 API로 변환
  * 입력:
    * `/status_event`: `std_msgs/String`
    * AMR compressed image topic
    * USB webcam or shared frame file
  * 출력:
    * `/api/status`
    * `/api/report`
    * `/api/reports`
    * `/api/camera/stream`
* 표시 이름: React Control UI
  * 역할: 대시보드, 카메라, 통합 보고서, 저장 보고서, 분석 화면 표시
  * 입력: FastAPI REST/MJPEG 응답
  * 출력: 사용자 조회, 상태 확인, 보고서 조회
* 표시 이름: SQLite Reports
  * 역할: 5단계 이벤트 시각, 보고서 JSON, 영상 경로 저장
  * 입력: normalized report
  * 출력: saved report list/detail
* 표시 이름: Recordings
  * 역할: 감지 이벤트 이후 카메라 녹화 파일 저장
  * 입력: annotated webcam frame
  * 출력: MP4 file path

### 실패 또는 복귀 흐름

* `/tracking_failed`는 `/tracking_done`과 다른 색상으로 표시한다.
* target timeout, odom timeout은 `Patrol Tracking` 카드 안의 작은 warning tag로 표시한다.
* one-shot trigger 토픽은 `TRANSIENT_LOCAL QoS` tag를 붙인다.
* camera device contention은 `Webcam Capture`와 `Shared Frame File` 사이의 우회 흐름으로 표시한다.
* `/status_event`는 AMR 상태 전환과 UI 보고서 저장을 연결하는 주 흐름으로 표시한다.
* 실행 로그 캡처가 없는 문제 해결 사례는 `[로그 보강 필요]` 라벨로 작게 표시한다.

### 색상 그룹

* 센서와 입력: muted green
* 인식과 판단: teal
* 좌표 변환과 경로 생성: blue-gray
* 로봇 제어: charcoal + blue accent
* 웹과 외부 시스템: amber
* 상태 관리와 예외 처리: muted red

## 6. Figma 컴포넌트 제안

### 프로젝트 제목 헤더

* 필드: 페이지 번호, 프로젝트명, 섹션명, 짧은 부제
* 사용 위치: 모든 페이지 상단

### 기술 스택 태그

* 필드: 기술명, 시스템 내 역할
* 예시:
  * `ROS2` / topic 기반 상태 연결
  * `Nav2` / waypoint patrol
  * `YOLO` / animal detection
  * `FastAPI` / ROS-web bridge
  * `SQLite` / report storage

### 프로젝트 정보 카드

* 필드: 기간, 인원, 프로젝트 유형, 본인 담당, 주요 산출물
* 내용: 2026.07.06 ~ 2026.07.13, 8명, 배철규 / 시뮬레이션 및 시스템 통합

### 담당 역할 카드

* 필드: 역할명, 연결한 모듈, 사용 인터페이스, 관련 파일
* 예시: “인식 결과를 `/undock_signal`과 AMR 순찰 흐름으로 연결”

### 문제·원인·해결·결과 카드

* 필드: 문제, 원인, 확인 근거, 해결, 결과, 관련 파일
* 사용 위치: 페이지 5

### 시스템 모듈 카드

* 필드: 모듈명, 역할, 입력, 출력, 관련 토픽, 관련 파일
* 사용 위치: 페이지 2, 페이지 4

### ROS2 인터페이스 칩

* 필드: topic name, message type, QoS, 방향
* 예시:
  * `/undock_signal`
  * `std_msgs/Bool`
  * `TRANSIENT_LOCAL`

### 페이지 번호

* 필드: `01`부터 `06`
* 위치: 우상단 또는 우하단
* 스타일: 작은 글자, 낮은 대비

### 이미지 캡션

* 필드: 이미지 설명, 구현 근거 파일, 주의 사항
* 예시: “UI 시뮬레이션 화면. 샘플 데이터 기준이며 실제 성능 수치가 아님.”

### GitHub 및 Demo 링크 카드

* 필드: GitHub URL, 시연 영상 URL, QR code, repository note
* GitHub URL: `https://github.com/CGBae/ROKEY-Project-F3-4-2.git`
* 주의: 시연 영상의 공개 링크 또는 QR은 별도 준비 필요

### 결과 및 한계 카드

* 필드: 구현 결과, 검증 범위, 미구현 또는 불명확한 기능, 다음 개선
* 사용 위치: 페이지 6

## 7. 디자인 제한 사항

* 지나치게 화려한 그래픽을 사용하지 않는다.
* 로봇·AI라는 이유만으로 네온, 과도한 그라데이션, 미래적인 장식을 사용하지 않는다.
* 기술 설명보다 장식이 더 눈에 띄지 않게 한다.
* 코드 이미지를 본문처럼 길게 사용하지 않는다.
* 한 페이지에 너무 많은 본문을 넣지 않는다.
* 시스템 구조와 본인 역할이 가장 먼저 보이게 한다.
* 이미지와 다이어그램은 실제 구현 근거가 있는 자료만 사용한다.
* 팀 전체 결과를 개인 성과처럼 표현하지 않는다.
* 프로젝트 양식의 모든 항목을 억지로 한 페이지에 넣지 않는다.
* 발표자료, 제안서, 현재 코드가 다를 경우 현재 코드 기준 설명을 우선한다.
* 샘플 UI 수치와 시뮬레이션 수치를 실제 로봇 성능처럼 표현하지 않는다.
* UI의 beige/brown 색을 전체 포트폴리오에 과도하게 확장하지 않는다.
* 구조도 텍스트는 확대하지 않아도 읽히도록 topic 수를 선별한다.
* 최종 제출 전 추가로 준비할 것은 공개 영상 링크/QR, 문제별 해결 전후 프레임, 실제 적용 명령 또는 설정 변경 요약이다.
