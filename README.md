# MLove — 로맨스 영화 사랑 유형 온톨로지

John Alan Lee(1973)의 *사랑의 색상환* 이론에 기반하여 로맨스 영화 속 등장인물 간 사랑 관계를
유형화·구조화한 OWL 온톨로지입니다. 사랑 관계 자체를 독립 개체로 모델링하는 **N항 관계(Reification)**
패턴과 **SKOS 분류체계**로 설계되었습니다.

- **온톨로지 파일**: [`MLove_제출-김가연.owl`](MLove_제출-김가연.owl) (OWL 2 / RDF·XML)
- **웹 설명서**: [`index.html`](index.html) — 브라우저로 열면 전체 구조·설계 원칙·데이터를 볼 수 있습니다.
- **네임스페이스**: `http://www.eiloppang.com/ontology/MLove#`

## 구성

- 클래스 4종: `RomanceMovie` · `Character` · `LoveRelationship` · `Judgment`
- SKOS 분류체계 6종: 사랑 유형(Lee) · Sternberg 삼각형 · MBTI · 강도 · 장르 · 관계 역할
- 데이터: 영화 3편(Titanic · Casablanca · The Notebook), 사랑 관계 11건

## 웹 설명서 보기

로컬에서는 `index.html`을 더블클릭해 브라우저로 열면 됩니다.

### GitHub Pages로 공개하기

1. 저장소에 `index.html`을 푸시합니다.
2. **Settings → Pages → Source**를 `Deploy from a branch`, Branch를 `main` / `/(root)`로 설정합니다.
3. 몇 분 뒤 `https://<사용자명>.github.io/<저장소명>/` 에서 설명서가 공개됩니다.

설계: 김가연 (Gayeon)
