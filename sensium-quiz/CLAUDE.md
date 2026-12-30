# 이 음악, 어떤 그림일까?

음악 12초를 듣고 그림 네 점 중 어울리는 하나를 고르는 6문제 퀴즈. 결과를 친구에게 보내고, 끝에서 센시엄을 소개하며 의견을 받는다. 모바일이 우선이고, 실습·연구용 비상업 사이트다.

## 실행과 배포
- 빌드 없음. `site/`가 사이트 전부다. 배포할 때는 `site/`만 올린다.
- 로컬 실행: `python3 -m http.server 8000 -d site` 후 http://localhost:8000
- 의존성은 Google Fonts의 Noto Sans KR 하나.

## 구조
- `site/index.html`: 화면, 스타일, 스크립트가 모두 들어 있다.
  - `#start` 시작, `#quiz` 문제와 해설, `#result` 결과, `#more` 더 알아보기, `#cta` 센시엄 소개
  - `D` 그림 설명(alt), `P` 음원 크기 변화(파형), `R` 그림 비율, `Q` 여섯 문제, `W`/`WP`/`YT` 더 알아보기 작품과 유튜브, `T` 결과 이름과 공유 문구
- `site/favicon.svg`: 탭 아이콘. 파형 막대 다섯 개.
- `site/audio/`: 12초 mp3 여섯 개. 음원을 바꾸면 `P`도 다시 계산한다.
- `site/img/`: 그림 17점. 파일 이름이 `Q`, `D`의 키와 같다.
- `window.claude?.hot`은 claude.ai에서 풀던 상태를 되살리는 코드다. 다른 곳에서는 아무 일도 하지 않으므로 지워도 된다. 지울 때는 `start()`를 직접 부르고, 공유 함수의 `window.claude` 조건도 정리한다.
- 화면이 바뀔 때마다 `history`에 상태(`S`, `from`)를 남긴다. 뒤로 가기와 새로고침은 이 기록으로 되살린다. 화면을 옮길 때는 `go()`를 쓴다.
- 음악을 한 번 틀어야 그림을 고를 수 있다(`heard`). 음원을 불러오지 못한 경우에도 재생을 누르면 고를 수 있다.

## 정해진 것
- 문제 순서: 치우를리오니스, 하르트만, 라파엘로, 쿠프카, 호쿠사이, 클림트
- 보기는 같은 크기의 정사각형 2×2. 화면에는 글씨를 넣지 않고 alt로만 설명한다.
- 1, 4, 5번은 직접 짝이라고 밝힌 기록이 없다. 해설에서 그 사실을 말한다.
- 결과: 6개 / 4~5개 / 2~3개 / 0~1개
- 바탕색은 그림에서 가져온다. 다음 문제를 푸는 동안 앞 그림의 색이 남는다.
- 문장은 ~합니다체. 예외는 `맞았어요!`, `아쉬워요, 정답은 이 그림이에요.`
- 피할 것: 서비스와 무관한 보라·네온색, 뜻 없는 배지, 똑같은 카드 반복, 비슷한 크기의 제목과 본문, 이유 없이 계속 움직이는 효과
- 센시엄 설명은 랜딩페이지에 공개된 만큼만 쓴다. 분석 모델과 언어 DB는 적지 않는다.
- 만든 사람의 이름과 연락처를 넣지 않는다. 의견은 구글폼으로만 받는다.

## 만나려는 사람
복지 전문가, 예술·전시 전문가, 시각장애인 조사인단을 연결해 줄 사람, 기관 계약 담당자와 투자자. 일반 관람객은 퀴즈를 퍼뜨려 이들에게 닿게 하는 사람이다.

## 연결 근거
1. 치우를리오니스: https://www.academia.edu/87061430/Imagination_triggered_by_musical_sounds_%C4%8Ciurlionis_s_way_into_musical_painting
2. 하르트만: https://www.hollywoodbowl.com/musicdb/pieces/2879/pictures-at-an-exhibition
3. 라파엘로: https://pinacotecabrera.org/en/media/breramusica-annees-de-pelerinage-deuxieme-annee-italie-sposalizio-franz-liszt
4. 쿠프카: https://uh-ir.tdl.org/server/api/core/bitstreams/1b4538c9-181f-4702-ba49-e1153c52c0f4/content
5. 호쿠사이: https://www.metmuseum.org/en/perspectives/debussy-la-mer
6. 클림트: https://www.getty.edu/art/exhibitions/klimt/beethoven_frieze.html

## 음원
| 파일 | 곡 | 녹음과 이용 조건 |
|---|---|---|
| ciu | 치우를리오니스, 바다 | 장 뒤베, CC BY 4.0 |
| har | 무소륵스키, 전람회의 그림 중 병아리 발레 | Musopen, 퍼블릭 도메인 |
| rap | 리스트, 혼례 | 로베르토 폴리/OnClassical, 파일에는 CC BY-NC-SA 3.0, IMSLP에는 BY-SA로 표기. 상업 이용 불가로 다룬다 |
| kup | 바흐, 2성 푸가 | 이시자카 기미코, CC0 |
| hok | 드뷔시, 바다 3악장 | 미 공군 군악대, Musopen, 퍼블릭 도메인 |
| kli | 베토벤, 교향곡 9번 합창 | Papalin, CC BY 3.0 |

결과 화면의 음원 출처 표기는 이용 조건이므로 지우지 않는다. 유튜브는 임베드하지 않고 링크로만 건다. 상업 전환 시 사이트를 내린다.

## 남은 일
- [ ] 그림을 미술관이나 위키미디어 원본으로 교체. har, rap, kli, goy를 뺀 13점은 공개 저장소에서 받은 임시 파일이다.
- [ ] 배포 주소가 정해지면 링크 미리보기에 og:url과 og:image 추가. 제목과 설명은 넣어 두었다.
- [ ] 화면낭독기로 처음부터 끝까지 풀어 보기
- [ ] 여섯 음원이 잘린 자리를 귀로 확인하기
