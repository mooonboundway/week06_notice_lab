# 6주차 비동기 공지 앱

버튼을 누르면 1초 뒤 공지를 보여 주는 Flutter 앱입니다. 로딩, 성공, 실패, 재시도를 구분합니다.

- 저장소: https://github.com/mooonboundway/week06_notice_lab
- 검증한 코드 commit: https://github.com/mooonboundway/week06_notice_lab/commit/4f597c7

## 실행 방법

```bat
flutter pub get
flutter run -d chrome
```

정적 분석은 flutter analyze 입니다.

## 파일 안내

- lib/main.dart: 앱 코드. 이번에 loadNotice 함수를 완성했다
- evidence/verification.md: AC1~AC5 검증표
- 프롬프트_실습.md: AI 요청 A/B 비교
- 도구_계약.md: analyze 도구 계약과 실행 기록

## 내 설명

### await 전후 상태와 오류 처리

await로 기다리기 전에는 상태를 loading으로 바꿔서 로딩 표시가 뜨고 버튼이 잠기고, 기다린 뒤에는 성공이면 공지 본문, 실패면 안내 문구를 보여 주고 버튼이 다시 풀린다.

### Future와 Stream

Future는 나중에 비동기 작업이 끝났을 때 결과를 얻는 것이고, Stream은 여러 이벤트를 전달한다. 이 앱은 공지가 실시간으로 계속 업데이트되는 게 아니라, 버튼을 눌렀을 때 한 번만 결과를 받아와도 돼서 Future가 맞다.

### 동시성과 병렬성

동시성은 혼자 여러 일을 번갈아 하는 것이고, 병렬성은 여러 명이 같은 순간에 각각의 일을 하는 것이다.

### async와 isolate

async를 붙여도 메인 스레드(메인 isolate)가 실행하므로, 무거운 계산은 isolate에게 직접 맡겨야 한다. 브라우저에서는 compute를 써도 메인 스레드가 계산한다.

### 결과 검증의 한계

analyze를 통과해도 실제 작동은 직접 해 봐야 안다. 이번에는 Chrome에서만 AC1~AC5를 확인했고, flutter test는 실행하지 않았다.

## 학습 기록

- 목표: 공지 요청의 로딩, 성공, 실패를 화면에서 구분한다
- 관찰: 시작 코드는 버튼을 눌러도 로딩과 결과가 나오지 않는 TODO 상태였다
- 행동: AI 요청 A/B를 비교해 B를 고르고, 실패 문구를 고쳐 loadNotice에 적용했다
- 결과: Chrome에서 AC1~AC5 통과
- 실패: 녹화 전 한 번 실패 화면이 나왔고 원인은 미확인이다. 자세한 내용은 검증표에 있다
- 남은 것: 요청 중 화면이 사라지는 경우는 미검증이다
