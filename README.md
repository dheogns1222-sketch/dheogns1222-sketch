# dheogns1222

**게임 QA · 테스트 자동화 · AI 도구 개발**　/　개발 5년 · QA 2년

‘완료’라고 뜬 뒤에도 결과가 남아 있을까? 제가 제품을 만들고 테스트할 때 자주 던지는 질문입니다. VR·MR부터 모바일, PC, 웹까지 여러 환경에서 버그를 재현하고, 반복해서 확인할 부분을 자동화해 왔습니다.

## 대표 프로젝트 · HQ

[![AI Company HQ에서 재고 17개라는 답과 저장 결과를 따로 확인한 가상 시연](https://raw.githubusercontent.com/dheogns1222-sketch/hq-portfolio/main/assets/hq.svg)](https://github.com/dheogns1222-sketch/hq-portfolio)

재고 23개에서 6개를 출고하는 작은 문제로 업무 전달을 시험했습니다. 정답은 17개입니다. 답을 계산했더라도 담당자에게서 회신이 오지 않거나 기록이 사라지면, 사용자는 같은 일을 다시 맡겨야 합니다.

| 만든 도구 | 직접 확인한 질문 |
| --- | --- |
| **AI Company HQ** · 데스크톱 | 요청이 접수되고 답이 돌아온 뒤, 그 답이 업무 기록에도 남았나? |
| **miniHQ** · 휴대용 Windows | 다른 작업 환경에서 백업을 복원했을 때 원본과 같은 파일을 얻었나? |
| **M HQ** · Android | 지운 글과 답글이 검색 결과에서 사라졌나? |

**[세 앱의 설계와 테스트 결과 보기 →](https://github.com/dheogns1222-sketch/hq-portfolio)**　가상 데이터로 재구성한 화면과 각 시험에서 확인한 범위를 정리했습니다.

## QA 도구 모음

| 작업 | 프로젝트 | 사용 예 |
| --- | --- | --- |
| 테스트 설계 | [Test Case Generator](https://github.com/dheogns1222-sketch/qa-testcase-generator) | 명세에서 경계값과 동등 분할 사례 도출 |
| 빌드 비교 | [APK QA Toolkit](https://github.com/dheogns1222-sketch/apk-qa-toolkit) | Android 빌드 사이의 권한 변화 확인 |
| 회귀 테스트 | [Playwright E2E](https://github.com/dheogns1222-sketch/qa-e2e-playwright) | 공개 데모 서비스의 사용자 흐름 재검증 |
| 결과 공유 | [Sheets Automation](https://github.com/dheogns1222-sketch/qa-sheets-automation) | 예시 데이터로 일일 QA 보고서 생성 |

## 게임과 서비스

- **[마녀의 솥 (가제)](https://cauldron-apprentice.onrender.com/)** · 브라우저에서 플레이하는 게임을 만들고 Windows에서도 실행할 수 있도록 구성했습니다.
- **[Taste Journey](https://github.com/dheogns1222-sketch/Taste-Journey)** · 기획과 배포를 거쳐 로그인, 지도 연동, 설치형 웹 앱의 업데이트를 다듬었습니다.

AI와 함께 개발할 때도 어떤 동작을 통과로 볼지 먼저 정합니다. 문제가 생기면 재현 조건, 기대한 결과, 실제 결과를 나란히 놓고 다음 테스트에 반영합니다.

