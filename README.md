# LLM 기반 전화 초기상담 지원 프레임워크

## 프로젝트 소개

- **목적**: 복지 사각지대에 있는 상담 대상자의 상태를 전화 초기상담으로 파악
- **주요 기능**: LLM 기반 상담 진행, 음성 전사 오류 교정, 후속 상담을 위한 상담 내용 요약

### 기존 프레임워크

<table>
  <tr>
    <td valign="top">
      <ul>
        <li><strong>문제 1. STT 정확도 문제</strong>
          <ul>
            <li>음성을 텍스트로 전사하는 STT(Speech-to-Text) 과정에서 오류가 발생해 상담 대상자의 답변을 정확히 파악하기 어려움</li>
            <li>이로 인해 기존 프레임워크는 인식하기 쉬운 “예·아니오”로 응답을 제한</li>
          </ul>
        </li>
        <li><strong>문제 2. 하드코딩된 질문지</strong>
          <ul>
            <li>미리 정한 질문만 사용하므로, 답변에 맞춰 추가 질문을 하거나 질문지에 없는 상황을 파악하기 어려움</li>
            <li>질문 예시: “주거 문제가 있으신가요?”, “건강 문제가 있으신가요?”</li>
            <li>“어디가 아프신가요?”처럼 구체적인 상황을 자유롭게 설명하도록 유도하는 질문에 한계가 있음</li>
            <li>결국 상담원이 구체적인 상황을 파악하기 위해 다시 상담해야 하므로, 자동 초기상담의 실질적인 활용 효과가 제한됨</li>
          </ul>
        </li>
      </ul>
    </td>
      <td width="40%" align="center" valign="middle">
      <img src="assets/images/Pframework.png" alt="기존 상담 프레임워크 구조" width="300">
    </td>
  </tr>
</table>

### 해결하려는 과제

1. **답변 인식 오류**: STT 오류로 손상된 답변의 의미를 파악하기 어려움
2. **추가 질문의 제약**: 상담 대상자의 정보와 답변에 맞춰 구체적인 상황을 확인하기 어려움
3. **상담 내용 확인 부담**: 후속 상담을 위해 상담 기록에서 핵심 정보를 다시 파악해야 함

### 개선 프레임워크

파인튜닝한 LLM을 활용해 각 과제를 수행하는 기능을 구성.

- **대화 진행 모델**: 상담 대상자의 정보와 답변 맥락에 맞는 반응과 추가 질문 생성
- **STT 평가·교정 모델**: 전사 오류 여부를 평가하고, 교정이 필요한 답변을 질문 문맥에 맞게 복원
- **상담 요약 모델**: 상담 기록의 핵심 정보를 요약해 상담원의 후속 상담 준비 지원

```mermaid
block-beta
    columns 5
    space:2
    block:STT:3
        columns 3
        STTTitle["STT 교정 모델"]:3
        Evaluation["평가 모델"] space Correction["교정 모델"]
    end
    User(["상담 대상자"]) space:4
    space:2 Conversation["대화 진행 모델"] space Summary["상담 요약 모델"]

    User -- "답변 · STT" --> Evaluation
    Evaluation -- "교정 필요" --> Correction
    Evaluation -- "평가 결과" --> Conversation
    Correction -- "교정 답변" --> Conversation
    Conversation -- "반응·질문 · TTS" --> User
    Conversation -- "상담 기록" --> Summary

    classDef model fill:#eff6ff,stroke:#2563eb,color:#0f172a;
    class Evaluation,Correction,Conversation,Summary model;
    style STT fill:#f8fafc,stroke:#94a3b8
    style STTTitle fill:transparent,stroke:transparent,color:#0f172a
```

### 논문 및 수상

| 논문 | 학술대회 |
| --- | --- |
| [A Study on a Framework for Initial Counseling for Vulnerable Populations in Welfare Blind Spots Based on LLM](https://doi.org/10.1109/KST65016.2025.11003300) | KST 2025, IEEE |
| [복지 상담에서의 STT 오류 교정: 파인튜닝을 통한 가능성 탐구](assets/papers/stt-correction.pdf) | 한국지능시스템학회 2024 추계학술대회 · **우수논문상** |
| [LLM 기반 취약 계층 초기 상담을 위한 대화 진행 및 요약 모델 연구](assets/papers/conversation-summary.pdf) | 한국지능시스템학회 2024 추계학술대회 |

- **팀 수상**: 2024년 동국대학교 겨울 종합설계 결과발표회 **최우수상**

### 팀원 역할 분담

| 팀원 | 담당 |
| --- | --- |
| 성시윤 | 대화 진행 모델 개발 |
| 김제민 | 상담 요약 모델 개발 |
| 김준혁 | STT 평가·교정 모델 개발, 학습 데이터 처리 및 성능 분석 |
| 박상은 | 프레임워크 및 모델 간 연동(Mediator) 구현 |

### 개발 정보

| 항목 | 내용 |
| --- | --- |
| 개발 기간 | 2024.03 ~ 2024.12 |
| 프로젝트 | 동국대학교 종합설계 · 한국사회보장정보원 산학연계 |
| 팀 | PM4, 4인 |
| 사용 기술 | Python, GPT-4o mini 파인튜닝, Google STT·TTS, Node.js, React, Twilio |

## 나의 역할과 기여

### 목표

- **담당 목표**: 전사 오류로 손상된 답변을 복원하고, 상담 대상자의 의도를 대화 진행 모델에 전달하는 STT 교정 프로세스 개발
- **처리 원칙**: 정상 답변은 유지하고, 교정이 필요한 답변만 수정하며, 복원이 어려운 답변은 재질문으로 연결

### 최종 프로세스

- **입력**: 직전 질문과 STT로 전사한 답변
- **모델 구성**: 평가·교정 역할을 분리하고, 각각의 역할에 맞게 GPT-4o mini 파인튜닝

```mermaid
flowchart LR
    Input["직전 질문<br/>STT 전사 답변"]
    Evaluation{"<b>평가 모델</b>"}
    Pass["원문 유지"]
    Correction["<b>교정 모델</b><br/>질문 문맥을 활용한 답변 교정"]
    Retry["재질문 신호"]
    Conversation["대화 진행 모델"]

    Input --> Evaluation
    Evaluation -->|통과| Pass
    Evaluation -->|불충분| Correction
    Evaluation -->|완전손상| Retry
    Pass -->|원문 답변| Conversation
    Correction -->|교정된 답변| Conversation
    Retry -->|답변 재답변 요청| Conversation

    classDef model fill:#eff6ff,stroke:#2563eb,color:#0f172a;
    class Evaluation,Correction model;
```

## 개발 과정의 문제 해결

### 1. 실제 상담 데이터 부족 — 모의 상담으로 학습 데이터 제작

- **문제**: 개인정보 문제로 실제 상담 데이터 확보가 제한적이며, 제공된 일부 데이터도 단답형 응답 위주여서 학습에 활용하기 어려움
- **상담 환경 구성**: 제공된 질문지로 상담 모델 프로토타입을 만들고, 가상의 상담 대상자 상황을 설정
- **데이터 제작**: 팀원들과 모의 상담을 반복하며 시나리오·응답·녹음 환경을 조율하고, 답변을 녹음·전사해 원문–STT 결과 쌍 확보
- **처리 자동화**: 음성 파일 변환 → Google STT 호출 → Excel 저장 → 파인튜닝용 JSONL 변환을 Python으로 연결
- **협업 활용**: 상담 모델 프로토타입을 공유해 팀원들의 다른 기능 개발에도 활용
- **관련 구현**: [음성 파일 변환](src/speech/correction/audio.py), [전사·데이터 생성 파이프라인](src/speech/correction/STT.py), [JSONL 변환](src/tuning/convert.py)

### 2. 불규칙한 전사 오류 — 반복 녹음과 질문 문맥 활용

- **관찰**: 소음이 적고 발음이 명확할 때는 전사 정확도가 높지만, 소음이나 불명확한 발음이 포함되면 같은 표현도 다양한 결과로 전사
- **한계**: 특정 발음에서 발생할 오류를 일반화하기 어려워, 미리 정한 치환 규칙만으로 교정을 구성하기 어려움
- **오류 수집**: 같은 예문을 여러 차례 녹음·전사해 실제 STT 과정에서 발생하는 다양한 오류 확보
- **데이터 선별**: 교정용 데이터에서 원문과 동일한 정상 결과와 중복 오류를 제거해 서로 다른 오류–원문 쌍 구성
- **문맥 활용**: 오류 문장과 직전 질문을 함께 입력해 답변의 의미를 추론하도록 구성하고, 복원이 어려운 사례는 `완전손상`으로 분류
- **관련 구현**: [오류 데이터 생성·선별](src/speech/correction/STT.py), [중복 제거](src/speech/correction/util.py), [질문 문맥을 포함한 교정 모델 호출](backend/sttCorrectionModel.js)

### 3. 단일 모델의 판단·교정 한계 — 평가와 교정 분리

- **문제**: GPT-3.5 Turbo·GPT-4o mini 검토 과정에서 정확성 판단과 교정을 동시에 수행하는 데 한계 확인. 정상 문장이나 짧은 긍정·부정 답변까지 변형되는 사례 발생
- **역할 분리**: 교정 필요 여부를 분류하는 평가 모델과 오류 문장을 수정하는 교정 모델을 별도로 구성
- **분기 처리**: `통과`는 원문 전달, `불충분`은 교정 후 전달, `완전손상`은 재질문 신호 전달
- **학습 편향 확인**: 정상 질문·답변 쌍을 추가 학습하는 과정에서 평가 모델이 `통과`만 출력하는 편향 발견
- **데이터 재구성**: 정상·오류 문장 비율을 점검하고, `불충분`·`완전손상` 사례와 단답형 응답을 포함하도록 학습 데이터 조정
- **관련 구현**: [평가 모델 호출](backend/sttEvaluationModel.js), [교정 모델 호출](backend/sttCorrectionModel.js), [평가 결과별 분기와 모델 연동](backend/server.js)

### 4. 정량 평가 기준 부족 — 문장 형태와 의미를 함께 비교

- **문제**: 글자가 달라도 의미가 유지될 수 있어, 문자열 일치 여부만으로는 교정 성능을 설명하기 어려움
- **비교 도구 구현**: 원문·STT 결과·교정 결과를 함께 읽어 교정 전후의 문장 형태와 의미적 유사성 비교
- **음절 오류율(SER, Syllable Error Rate)**: 원문과 비교 문장의 음절이 얼마나 다른지 나타내는 지표로, 낮을수록 문장 형태가 원문에 가까움. 한글의 초성·중성·종성 차이를 반영한 가중 편집거리로 계산하며, 치환 비용은 각각 0.4·0.4·0.2로 설정
- **코사인 유사도(COS, Cosine Similarity)**: 한국어 BERT로 각 문장을 벡터로 변환한 뒤 두 벡터의 방향이 얼마나 유사한지 계산해 의미적 유사성을 비교. 높을수록 원문과 의미가 유사한 것으로 해석
- **결과 분석**: 교정 전후 SER·COS를 새 Excel 파일로 저장하고, SER 감소·COS 증가 여부와 교정 후 오히려 악화된 사례를 함께 확인
- **관련 구현**: [SER·COS 계산](src/speech/correction/calculate.py), [교정 전후 비교·결과 저장](src/speech/correction/evaluate.py)

## 실험 및 결과

### 실험 설계

| 모델 | 데이터 | 평가 방법 |
| --- | --- | --- |
| STT 평가 | 약 150개 상담 데이터에서 약 650개 질문·답변 쌍 구성 | 통과·미통과 구분 정확도 |
| STT 교정 | 오류 유형별 예문을 12회씩 녹음해 약 1,150개 오류–원문 쌍 구성 | 원문과 교정 결과의 의미 일치 여부, SER·COS 변화 |
| 대화 진행 | 모의 상담으로 생성·수정한 다중 턴 상담 데이터 217개 | 동일 시나리오에서 정보 수집·예외 대응·질문 수 기준의 충족 여부를 100회 평가 |
| 상담 요약 | 상담 요약 데이터 150개 | G-Eval 기반 네 가지 항목의 평균 점수가 8점 이상이면 성공 |

- **데이터 분할**: STT 데이터의 70%를 학습, 30%를 검증에 사용
- **교정 평가**: 문장 형태의 오류 정도(SER)와 의미적 유사성(COS)을 함께 비교

### 모델별 정확도

| 모델 | 정확도 | 담당 |
| --- | ---: | --- |
| **STT 평가** | **82%** | **김준혁** |
| **STT 교정** | **74%** | **김준혁** |
| 대화 진행 | 68% | 성시윤 |
| 상담 요약 | 92% | 김제민 |

- **대화 진행 성능**: 같은 시나리오에서 기본 GPT-4o mini 37% → 파인튜닝 모델 68%
- **팀 성과**: 각 담당 모델의 개발과 프레임워크 통합을 팀원들이 분담

### 교정 전후 SER·COS 변화

- **변화량 기준**: 동일한 원문에 대해 측정한 `교정 후 점수 − 교정 전 점수`의 평균

<table>
  <tr>
    <th width="50%">문장 형태의 오류율 — SER</th>
    <th width="50%">의미적 유사도 — COS</th>
  </tr>
  <tr>
    <td valign="top">
      <a href="assets/images/ser-results.png"><img src="assets/images/ser-results.png" alt="STT 오류율에 따른 교정 후 SER 변화량" width="100%"></a>
    </td>
    <td valign="top">
      <a href="assets/images/cos-results.png"><img src="assets/images/cos-results.png" alt="STT 의미 유사도에 따른 교정 후 COS 변화량" width="100%"></a>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <ul>
        <li><strong>지표</strong>: 원문과의 문장 형태 차이. 낮을수록 원문에 가까움</li>
        <li><strong>가로축 / 세로축</strong>: 교정 전 SER / SER 변화량</li>
        <li><strong>해석</strong>: 변화량이 음수이면 오류 감소. 회색 점선은 교정 후 SER이 0인 위치</li>
        <li><strong>결과</strong>: 대부분의 구간에서 오류율 감소. 일부 구간에서는 원문의 형태에 가깝게 복원</li>
      </ul>
    </td>
    <td valign="top">
      <ul>
        <li><strong>지표</strong>: BERT 임베딩의 코사인 유사도. 높을수록 원문과 유사</li>
        <li><strong>가로축 / 세로축</strong>: 교정 전 COS / COS 변화량</li>
        <li><strong>해석</strong>: 변화량이 양수이면 유사도 증가. 회색 점선은 교정 후 COS가 1인 위치</li>
        <li><strong>결과</strong>: 초기 유사도가 낮은 구간에서 개선. 이미 유사한 일부 구간에서는 개선 폭이 작거나 점수 하락</li>
      </ul>
    </td>
  </tr>
</table>

## 실행 영상

- **표시 정보**: 상담 중 전사된 텍스트, STT 평가 결과, 교정 결과
- **시연 흐름**: 정상 답변은 유지하고, 교정이 필요한 답변은 수정한 뒤 다음 질문 생성

[![STT 평가·교정 과정이 표시된 상담 시연 — 클릭하여 영상 보기](assets/images/demo-preview.png)](assets/demo/phone-counseling-1.mp4)

[전화 초기상담 시연 영상 보기 · MP4 · 약 2분](assets/demo/phone-counseling-1.mp4)

## 한계 및 향후 과제

- **교정 가능 여부 판단**: `불충분`과 `완전손상`의 경계가 모호하며, 실제 교정 가능 여부는 교정 모델의 성능에도 좌우됨. 적용 분야와 데이터 특성을 고려한 판단 기준 보완 필요
- **오류 데이터의 다양성**: 동일 문장을 반복 녹음해 만든 데이터만으로는 실제 STT 과정의 다양한 오류를 충분히 반영하기 어려움. 더 다양한 오류 데이터를 확보해 일반화 성능 개선 필요
- **학습 데이터 구축 비용**: STT 교정·대화 진행·상담 요약 모델이 다양한 예외 상황에 대응하려면 양질의 데이터가 필요하지만, 이를 구축하는 데 많은 시간과 자원이 소요됨
- [논문1 — 결론 및 향후 연구](https://doi.org/10.1109/KST65016.2025.11003300), [논문2 — 결론](assets/papers/stt-correction.pdf)

## STT 실행 안내

### 준비 및 설치

- **필수 환경**: Python, FFmpeg, Google Cloud STT·OpenAI API 접근 권한
- **인증 설정**: [auth_.py](src/common/auth_.py)의 로딩 방식에 맞게 인증 파일과 API 키 설정
- **모델 설정**: [prompt.json](key/prompt.json)에 프롬프트, [model.json](key/model.json)에 모델 ID 지정
- **패키지 설치**: 저장소 루트에서 Python 가상환경 활성화 후 실행

```bash
python -m pip install -e .
```

### 음성 전사와 학습 데이터 생성

```bash
PYTHONPATH="$PWD/src" python src/speech/correction/main.py
```

- **입력**: 파일 선택 창에서 녹음 폴더와 원문이 담긴 Excel 파일 선택
- **처리**: 음성 변환·전사 → 원문 비교 → 정상·중복 결과 제거 → 학습용 데이터 생성
- **형식·옵션**: [main.py](src/speech/correction/main.py), [audio.py](src/speech/correction/audio.py) 참고

### 교정 전후 SER·COS 계산

- **입력**: 원문 <code>User content</code>, 전사 결과 <code>STT Result</code>, 교정 결과 <code>Corrected</code> 열을 가진 Excel 파일

```bash
PYTHONPATH="$PWD/src" python - <<'PY'
from common.info import open_dialog
from speech.correction.evaluate import evaluate_score

path = open_dialog(False, filetypes=[("Excel Files", "*.xlsx")])
evaluate_score(path, ser=True, cos=True)
PY
```

- **출력**: 교정 전후 SER·COS를 계산하고, 파일명 뒤에 `_evaluated`를 붙인 새 Excel 파일로 저장
