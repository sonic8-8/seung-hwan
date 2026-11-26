# ISO/IEC 25023·25030으로 품질 요구사항 쓰기: 표준이 실제로 말하는 것

조사일: 2026-11-15

## 목적과 범위

정적 개인 블로그의 품질 요구사항을 다음 순서로 도출하려 한다.

1. 입력(목표, 제약, 기능 요구사항, 이해관계자 관심사)을 모은다.
2. ISO/IEC 25010:2023의 특성·부특성으로 분류한다.
3. 부특성마다 ISO/IEC 25023의 품질 측정 방법(측정 함수)을 고른다.
4. ISO/IEC 25030이 요구하는 형식으로 요구사항을 적는다.

이 문서는 그 과정에 필요한 사실만 모은다. 조언은 적지 않는다.
표준 본문 중 무료 미리보기에 없는 부분은 "확인 못 함"으로 둔다.
기억으로 채우지 않는다.

## 출처와 신뢰도

| 출처 | 종류 | 본 범위 |
|---|---|---|
| [25023:2016 미리보기(VDE)](https://assets.vde-verlag.de/iec-normen/preview-pdf/info_isoiec25023%7Bed1.0%7Den.pdf) | 표준 원문 미리보기 | 목차, 서문, 머리말, 1·2절 |
| [25023:2016 샘플(iTeh)](https://cdn.standards.iteh.ai/samples/35747/34b91bc957f647ce8bbb2093907d7bc0/ISO-IEC-25023-2016.pdf) | 표준 원문 샘플 | 위에 더해 4~7절, 8.1절 |
| [25010:2023 샘플(iTeh)](https://cdn.standards.iteh.ai/samples/78176/13ff8ea97048443f99318920757df124/ISO-IEC-25010-2023.pdf) | 표준 원문 샘플 | 서문, 1절, 정의 3.1~3.4.4 |
| [25010 FDIS 샘플(iTeh)](https://cdn.standards.iteh.ai/samples/78176/da352588834f46f2a1235f00d1fc23db/ISO-IEC-FDIS-25010.pdf) | 최종안(FDIS) 샘플 | 정의 3.4.5~3.4.8 |
| [25030:2019 샘플(iTeh)](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf) | 표준 원문 샘플 | 목차, 서문, 1~5절, 6.1~6.5.1절 |
| [25030:2019 iTeh 카탈로그 페이지 발췌](https://standards.iteh.ai/catalog/standards/iso/3e4d62fd-ada3-4b60-9848-f444393abb28/iso-iec-25030-2019) | 표준 원문 발췌("Standards Content (Sample)") | 위에 더해 6.5.2~7.3.2절 일부(7.3.2 NOTE 5 중간에서 끊김) |
| [25040:2024 미리보기(VDE)](https://assets.vde-verlag.de/iec-normen/preview-pdf/info_isoiec25040%7Bed2.0%7Den.pdf) | 표준 원문 미리보기 | 서문, 머리말, 1·2절 |
| [25002:2024 미리보기(VDE)](https://assets.vde-verlag.de/iec-normen/preview-pdf/info_isoiec25002%7Bed1.0%7Den.pdf) | 표준 원문 미리보기 | 목차, 머리말, 1절 |
| committee.iso.org 표준 페이지 | ISO 공식 상태 정보 | 판, 단계, 개정 여부 |
| [iso25000.com](https://iso25000.com/en/iso-25000-standards/iso-25010) | 표준 해설 사이트 | 25010:2023 특성·부특성 이름 |
| [Lee 외 2020, 한국산학기술학회논문지](https://doi.org/10.5762/KAIS.2020.21.6.18) | 동료 심사 논문 | 25023 측정 7개의 ID·함수 인용 |
| [Karnouskos 외 2018, IECON](https://arxiv.org/pdf/2108.02921) | 동료 심사 학회 논문 | 25023 측정 이름 전체, 일부 설명 |
| [Kudo 외 2020, MQuaRE](https://arxiv.org/pdf/2008.09459) | 기술 보고서(심사 없음) | 25023 측정 ID 전체 목록(Annex C) |

ISO 공식 페이지(iso.org/standard/...)는 이 환경에서 403으로 막혔다.
같은 내용을 committee.iso.org에서 읽었다.
ISO Online Browsing Platform(OBP)도 403으로 열리지 않았다.

## 1. ISO/IEC 25023의 현재 판과 상태

### 판과 상태

- 현재 판은 ISO/IEC 25023:2016 제1판이다. 2016-06-15 발행이다. ([25023 미리보기](https://assets.vde-verlag.de/iec-normen/preview-pdf/info_isoiec25023%7Bed1.0%7Den.pdf))
- ISO는 2022년 검토에서 이 판을 확인(confirmed)했다. 지금도 유효하다. ([committee.iso.org 35747](https://committee.iso.org/standard/35747.html))
- 같은 페이지에 단계 90.92 "International Standard to be revised"(2024-02-15)가 있다. 개정 대상이라는 뜻이다. ([committee.iso.org 35747](https://committee.iso.org/standard/35747.html))
- 2016판은 ISO/IEC 25010:2011을 연도까지 지정해 인용 표준으로 둔다. ([25023 샘플 3절](https://cdn.standards.iteh.ai/samples/35747/34b91bc957f647ce8bbb2093907d7bc0/ISO-IEC-25023-2016.pdf))
- 즉 현재 발행된 25023은 25010:2023에 맞춰져 있지 않다.

### 개정안

- 후속 문서는 번호가 바뀌었다. ISO/IEC DIS 25000-23.2 "Part 23: Measurement of product quality"이다. ([committee.iso.org 89069](https://committee.iso.org/standard/89069.html), [iss.rs](https://iss.rs/en/project/show/iso:proj:89069))
- 단계는 40.60 "Close of voting"이다. ISO 페이지 기준 2026-06-09, iss.rs 기준 2026-11-06으로 날짜가 서로 다르다. ([committee.iso.org 89069](https://committee.iso.org/standard/89069.html), [iss.rs](https://iss.rs/en/project/show/iso:proj:89069))
- 이 문서는 25023:2016을 대체할 예정이다. ([committee.iso.org 89069](https://committee.iso.org/standard/89069.html))
- 앞서 나온 ISO/IEC DIS 25023(2026-03, 66쪽)은 철회되었다. "ISO/IEC DIS 25000-23:2026-09"로 대체되었다고 적혀 있다. ([DIN Media](https://www.dinmedia.de/en/draft-standard/iso-iec-dis-25023/401281484))
- 초록은 "ISO/IEC 25010에 정의된 특성·부특성"을 측정한다고만 적는다. 연도가 없다. ([online.standard.no](https://online.standard.no/en/isoiec-dis-25000-23))
- 개정안이 25010:2023의 새 부특성(안전성, 저항성, 확장성 등)에 측정을 주는지는 확인 못 함.
- 2026-11-15 현재 최종판(IS)으로 발행되었다는 기록은 찾지 못했다.

### 측정 항목 한 개의 구조

25023:2016 7절이 형식을 정한다. ([25023 샘플 7절](https://cdn.standards.iteh.ai/samples/35747/34b91bc957f647ce8bbb2093907d7bc0/ISO-IEC-25023-2016.pdf))

- **ID**: 세 부분으로 된 식별 코드다.
  - 특성은 대문자 하나, 부특성은 대문자 뒤 소문자다. 원문 예: "PTb"는 성능 효율성(Performance efficiency)의 시간 반응성(Time behaviour) 측정이다.
  - 부특성 안의 일련번호다.
  - G(Generic) 또는 S(Specific)다.
- **Name**: 측정 이름이다.
- **Description**: 측정이 주는 정보다. 질문 형태로 쓰인다(아래 예 참고).
- **Measurement function**: 품질 측정 요소(QME)를 결합하는 수식이다.

G와 S의 뜻은 원문이 이렇게 적는다.

> "Generic measures can be used whenever appropriate and Specific measures could be used when relevant in a particular situation" ([25023 샘플 7절](https://cdn.standards.iteh.ai/samples/35747/34b91bc957f647ce8bbb2093907d7bc0/ISO-IEC-25023-2016.pdf))

측정 함수에 관한 일반 규칙도 있다.

- 대부분의 측정은 값을 0.0~1.0으로 정규화한다. 1.0에 가까울수록 좋다. 아니면 NOTE로 해석을 적는다. ([25023 샘플 6.2절](https://cdn.standards.iteh.ai/samples/35747/34b91bc957f647ce8bbb2093907d7bc0/ISO-IEC-25023-2016.pdf))
- 일부 측정은 요구사항에서 정한 목표값에 대한 상대값을 낸다. ([25023 샘플 6.2절](https://cdn.standards.iteh.ai/samples/35747/34b91bc957f647ce8bbb2093907d7bc0/ISO-IEC-25023-2016.pdf))
- 측정값을 해석하는 방법으로 세 가지를 든다. 요구사항과 비교(conformance, 예: 최대 응답 시간 0.5초), 같은 목적의 제품과 비교(benchmarks), 시간에 따른 추세(time series)다. ([25023 샘플 6.2절 NOTE 3](https://cdn.standards.iteh.ai/samples/35747/34b91bc957f647ce8bbb2093907d7bc0/ISO-IEC-25023-2016.pdf))
- 표준은 측정값 범위를 등급이나 합격 수준에 대응시키지 않는다. 그 값은 시스템 성격과 사용자 요구에 달렸다고 본다. ([25023 미리보기 1절](https://assets.vde-verlag.de/iec-normen/preview-pdf/info_isoiec25023%7Bed1.0%7Den.pdf))
- 측정은 내부 측정(정적, 예: 소스 코드), 외부 측정(실행 중 동작)으로 나뉜다. 외부 측정은 시험과 운영 단계에서만 쓸 수 있다. ([25023 샘플 6.2절](https://cdn.standards.iteh.ai/samples/35747/34b91bc957f647ce8bbb2093907d7bc0/ISO-IEC-25023-2016.pdf))

## 2. 부특성별 25023:2016 측정

### 확인 수준 표기

- **함수 확인**: ID, 이름, 측정 함수, A·B 정의를 동료 심사 논문의 인용으로 확인했다.
- **ID·이름만**: ID와 이름은 확인했다. 측정 함수는 확인 못 함.
- **설명**: Karnouskos 외 논문이 말로 풀어 쓴 설명이다. 표준 원문 인용이 아니다.

ID는 MQuaRE 기술 보고서 Annex C 목록에서 가져왔다. ([MQuaRE Annex C](https://arxiv.org/pdf/2008.09459))
이 목록은 심사를 거치지 않았다. 대소문자 오타("Fcp", "Cin", "Sin")와 이름 오기("Coupling of concepts")가 있다.
이름은 Karnouskos 외 논문 Table I와 대조했다. ([Karnouskos 외 2018](https://arxiv.org/pdf/2108.02921))
두 출처가 다를 때는 그 사실을 적었다.

### 함수까지 확인한 측정

출처는 모두 [Lee 외 2020 Table 1](https://doi.org/10.5762/KAIS.2020.21.6.18)이다. 원문 표를 그대로 옮긴 것이다.

| 부특성 | ID | 이름 | 설명(원문) | 측정 함수 | A, B |
|---|---|---|---|---|---|
| 기능 완전성 | FCp-1-G | Functional coverage | What proportion of the specified functions has been implemented? | X = 1 − A/B | A = 빠진 기능 수, B = 명세된 기능 수 |
| 시간 반응성 | PTb-1-G | Mean response time | How long is the mean time taken by the system to respond to a user task or system task? | X = Σ(Ai)/n | Ai = i번째 측정에서 응답에 걸린 시간, n = 측정한 응답 수 |
| 시간 반응성 | PTb-2-G | Response time adequacy | How well does the system response time meet the specified target? | X = A/B | A = PTb-1-G로 잰 평균 응답 시간, B = 명세된 목표 응답 시간 |
| 시간 반응성 | PTb-3-G | Mean turnaround time | What is the mean time taken for completion of a job or an asynchronous process? | X = Σ(Bi − Ai)/n | Ai = 작업 i 시작 시각, Bi = 작업 i 완료 시각, n = 측정 수 |
| 시간 반응성 | PTb-4-G | Turnaround time adequacy | How well does the turnaround time meet the specified targets? | X = A/B | A = PTb-3-G로 잰 평균 처리 시간, B = 명세된 목표 처리 시간 |
| 시간 반응성 | PTb-5-G | Mean throughput | What is the mean number of jobs completed per unit time? | X = Σ(Ai/Bi)/n | Ai = i번째 관찰 시간에 끝난 작업 수, Bi = i번째 관찰 시간, n = 관찰 수 |

PTb-2-G와 PTb-4-G는 X가 작을수록 좋다. 0~1 규칙의 예외다.
이 해석은 수식에서 나온 것이다. 원문 NOTE는 확인 못 함.

### ID·이름까지 확인한 측정

| 2016 부특성 | ID와 이름 | 설명(Karnouskos 외, 표준 원문 아님) |
|---|---|---|
| 기능 정확성 | FCr-1-G Functional correctness | 올바른 결과를 내는 기능의 비율 |
| 기능 적절성 | FAp-1-G Functional appropriateness of usage objective | 특정 사용 목적에 필요한 기능 중 적절한 결과를 내는 비율 |
| 기능 적절성 | FAp-2-G Functional appropriateness of the system | 사용자 목적 달성에 필요한 기능 중 적절한 결과를 내는 비율 |
| 자원 활용성 | PRu-1-G Mean processor utilization, PRu-2-G Mean memory utilization, PRu-3-G Mean I/O devices utilization, PRu-4-S Bandwidth utilization | CPU, 메모리, I/O, 대역폭 사용량 |
| 상호운용성 | CIn-1-G Data formats exchangeability, CIn-2-G Data exchange protocol sufficiency, CIn-3-S External interface adequacy | CIn-1·2는 "지원하는 형식(프로토콜) 수 / 전체 수"의 비율 |
| 운용성 | UOp-1-G Operational consistency, UOp-2-G Message clarity, UOp-3-S Functional customizability, UOp-4-S User interface customizability, UOp-5-S Monitoring capability, UOp-6-S Undo capability, UOp-7-S Understandable categorization of information, UOp-8-S Appearance consistency, UOp-9-S Input device support | 설명 생략 |
| 사용자 오류 방지 | UEp-1-G Avoidance of user operation error, UEp-2-S User entry error correction, UEp-3-S User error recoverability | UEp-2는 잘못된 입력을 알아채고 올바른 값을 제안하는지 |
| 접근성 | UAc-1-G Accessibility for users with disabilities, UAc-2-S Supported languages adequacy | 설명 생략 |
| 성숙성 | RMa-1-G Fault correction, RMa-2-G Mean time between failure, RMa-3-G Failure rate, RMa-4-S Test coverage | RMa-1은 발견된 결함 중 고친 비율, RMa-4는 시험 묶음이 실행하는 기능 비율 |
| 가용성 | RAv-1-G System availability, RAv-2-G Mean down time | RAv-1은 예정된 운영 시간 중 실제로 쓸 수 있던 시간 비율 |
| 결함 허용성 | RFt-1-G Failure avoidance, RFt-2-S Redundancy of components, RFt-3-S Mean fault notification time | RFt-1은 치명적 장애를 막도록 통제한 결함 패턴 비율 |
| 복구성 | RRe-1-G Mean recovery time, RRe-2-S Backup data completeness | RRe-2는 정기적으로 백업되는 데이터 항목 비율 |
| 기밀성 | SCo-1-G Access controllability, SCo-2-G Data encryption correctness, SCo-3-S Strength of cryptographic algorithms | SCo-1은 접근 통제가 필요한 데이터 중 권한 있을 때만 접근되는 비율 |
| 무결성 | SIn-1-G Data integrity, SIn-2-G Internal data corruption prevention, SIn-3-S Buffer overflow prevention | SIn-1은 보호 대상 데이터 중 손상되지 않은 비율, SIn-2는 권장 방지책 중 구현한 비율 |
| 진정성 | SAu-1-G Authentication mechanism sufficiency, SAu-2-S Authentication rules conformity | SAu-1은 필요한 인증 방식 중 구현한 비율, SAu-2는 명세된 인증 규칙 중 구현한 비율 |
| 모듈성 | MMo-1-G Coupling of components, MMo-2-S Cyclomatic complexity adequacy | MMo-1은 독립이어야 할 구성요소 중 완전히 독립인 비율, MMo-2는 순환 복잡도가 허용 범위인 모듈 비율 |
| 분석성 | MAn-1-G System log completeness, MAn-2-S Diagnosis function effectiveness, MAn-3-S Diagnosis function sufficiency | MAn-1은 필요한 로그 중 실제 기록되는 비율 |
| 수정성 | MMd-1-G Modification efficiency, MMd-2-G Modification correctness, MMd-3-S Modification capability | MMd-1은 수정 1건 평균 시간을 기대 시간으로 정규화, MMd-2는 품질 저하 없는 수정 비율, MMd-3은 정해진 기간 안에 구현된 필요 수정 비율 |
| 시험성 | MTe-1-G Test function completeness, MTe-2-S Autonomous testability, MTe-3-S Test restartability | MTe-2는 다른 시스템 없이 단독으로 돌릴 수 있는 시험 비율 |
| 적응성 | PAd-1-G Hardware environmental adaptability, PAd-2-G System software environmental adaptability, PAd-3-S Operational environment adaptability | 새 환경에서 제대로 동작하는 기능의 비율 |
| 설치성 | PIn-1-G Installation time efficiency, PIn-2-G Ease of installation | PIn-1은 기대 시간 대비 설치 시간 |

출처: ID는 [MQuaRE Annex C](https://arxiv.org/pdf/2008.09459), 이름과 설명은 [Karnouskos 외 2018](https://arxiv.org/pdf/2108.02921).

- 모듈성 MMo-1-G의 이름은 두 출처가 다르다. MQuaRE는 "Coupling of concepts", Karnouskos 외는 "Coupling of components"라 적는다. 원문 확인 못 함.
- 위 표의 측정 함수와 A·B 정의는 모두 확인 못 함. 설명 열은 논문 저자의 풀이다. 수식으로 옮기면 안 된다.
- 질문에 없는 2016 부특성(용량, 공존성, 적절성 인식성, 학습성, UI 심미성, 부인 방지, 책임 추적성, 재사용성, 대체성)도 같은 출처에 측정 목록이 있다.

## 3. 25010:2011과 25010:2023의 대응

### 판

- 25010:2023은 제2판이다. 2023-11 발행이다. ([25010:2023 샘플](https://cdn.standards.iteh.ai/samples/78176/13ff8ea97048443f99318920757df124/ISO-IEC-25010-2023.pdf), [committee.iso.org 78176](https://committee.iso.org/standard/78176.html))
- 25010:2011은 25010:2023, 25002 제1판, 25019 제1판으로 나뉘어 대체되었다. 사용 품질 모델은 25019로, 모델 개요와 사용법은 25002로 옮겨졌다. ([25010:2023 샘플 서문](https://cdn.standards.iteh.ai/samples/78176/13ff8ea97048443f99318920757df124/ISO-IEC-25010-2023.pdf))
- 2023 모델은 특성 9개로 이루어진다. ([25010:2023 샘플 1절](https://cdn.standards.iteh.ai/samples/78176/13ff8ea97048443f99318920757df124/ISO-IEC-25010-2023.pdf))
- 2023판 정의는 "degree to which" 대신 "capability of a product to"로 시작한다. ([25010:2023 샘플 3절](https://cdn.standards.iteh.ai/samples/78176/13ff8ea97048443f99318920757df124/ISO-IEC-25010-2023.pdf))

### 서문이 밝힌 변경

원문 서문의 변경 목록이다. ([25010:2023 샘플 서문](https://cdn.standards.iteh.ai/samples/78176/13ff8ea97048443f99318920757df124/ISO-IEC-25010-2023.pdf))

- 안전성(Safety)이 특성으로 추가되었다. 부특성은 operational constraint, risk identification, fail safe, hazard warning, safe integration이다.
- 사용성(Usability)은 상호작용 능력(Interaction capability)으로, 이식성(Portability)은 유연성(Flexibility)으로 바뀌었다.
- 포용성(Inclusivity)과 자기 서술성(Self-descriptiveness)이 상호작용 능력에, 저항성(Resistance)이 보안성에, 확장성(Scalability)이 유연성에 추가되었다.
- UI 심미성(User interface aesthetics)은 사용자 참여(User engagement)로, 성숙성(Maturity)은 무결함성(Faultlessness)으로 바뀌었다.
- 접근성(Accessibility)은 포용성과 사용자 지원(User assistance)으로 나뉘었다.
- 여러 특성·부특성의 이름과 정의가 더 정확하게 바뀌었다. 어떤 것인지 목록은 없다.

### 2023 구조

| 2023 특성 | 2023 부특성 | 출처 |
|---|---|---|
| Functional suitability | functional completeness, functional correctness, functional appropriateness | [25010:2023 샘플 3.1](https://cdn.standards.iteh.ai/samples/78176/13ff8ea97048443f99318920757df124/ISO-IEC-25010-2023.pdf) |
| Performance efficiency | time behaviour, resource utilization, capacity | [25010:2023 샘플 3.2](https://cdn.standards.iteh.ai/samples/78176/13ff8ea97048443f99318920757df124/ISO-IEC-25010-2023.pdf) |
| Compatibility | co-existence, interoperability | [25010:2023 샘플 3.3](https://cdn.standards.iteh.ai/samples/78176/13ff8ea97048443f99318920757df124/ISO-IEC-25010-2023.pdf) |
| Interaction capability | appropriateness recognizability, learnability, operability, user error protection, user engagement, inclusivity, user assistance, self-descriptiveness | [25010:2023 샘플 3.4](https://cdn.standards.iteh.ai/samples/78176/13ff8ea97048443f99318920757df124/ISO-IEC-25010-2023.pdf), [FDIS 샘플 3.4.5~3.4.8](https://cdn.standards.iteh.ai/samples/78176/da352588834f46f2a1235f00d1fc23db/ISO-IEC-FDIS-25010.pdf) |
| Reliability | faultlessness, availability, fault tolerance, recoverability | [iso25000.com](https://iso25000.com/en/iso-25000-standards/iso-25010?start=2) |
| Security | confidentiality, integrity, non-repudiation, accountability, authenticity, resistance | [iso25000.com](https://iso25000.com/en/iso-25000-standards/iso-25010?start=2) |
| Maintainability | modularity, reusability, analysability, modifiability, testability | [iso25000.com](https://iso25000.com/en/iso-25000-standards/iso-25010?start=5) |
| Flexibility | adaptability, scalability, installability, replaceability | [iso25000.com](https://iso25000.com/en/iso-25000-standards/iso-25010?start=5) |
| Safety | operational constraint, risk identification, fail safe, hazard warning, safe integration | [25010:2023 샘플 서문](https://cdn.standards.iteh.ai/samples/78176/13ff8ea97048443f99318920757df124/ISO-IEC-25010-2023.pdf), [iso25000.com](https://iso25000.com/en/iso-25000-standards/iso-25010?start=5) |

- 신뢰성 이하 다섯 특성은 원문 샘플 밖이다. 해설 사이트에서 이름만 확인했다.
- iso25000.com의 정의 문장은 "Degree to which..."로 시작한다. 2023 원문 형식과 다르다. 그 정의 문장은 인용하지 않았다.
- FDIS 샘플은 유연성을 3.8, 적응성을 3.8.1로 번호 매긴다. ([FDIS 샘플 3.4.7 Note 3](https://cdn.standards.iteh.ai/samples/78176/da352588834f46f2a1235f00d1fc23db/ISO-IEC-FDIS-25010.pdf)) 최종판 번호와 같은지는 확인 못 함.

질문에 나온 부특성의 2023 정의 일부다.

- 포용성: "capability of a product to be utilised by people of various backgrounds" ([FDIS 샘플 3.4.6](https://cdn.standards.iteh.ai/samples/78176/da352588834f46f2a1235f00d1fc23db/ISO-IEC-FDIS-25010.pdf))
- 사용자 지원: "capability of a product to be used by people with the widest range of characteristics and capabilities to achieve specified goals in a specified context of use". Note 2는 소프트웨어 접근성 규칙을 "user assistance"에 적용할 수 있다고 적는다. ([FDIS 샘플 3.4.7](https://cdn.standards.iteh.ai/samples/78176/da352588834f46f2a1235f00d1fc23db/ISO-IEC-FDIS-25010.pdf))
- 자기 서술성: 사용자가 필요할 때 적절한 정보를 보여 기능과 사용법을 바로 알게 하는 능력이다. ([FDIS 샘플 3.4.8](https://cdn.standards.iteh.ai/samples/78176/da352588834f46f2a1235f00d1fc23db/ISO-IEC-FDIS-25010.pdf))
- 상호작용 능력은 사용성의 전제 조건이다. 사용성은 이제 사용 품질 모델(25019) 쪽 개념이다. ([25010:2023 샘플 3.4 Note 1·2](https://cdn.standards.iteh.ai/samples/78176/13ff8ea97048443f99318920757df124/ISO-IEC-25010-2023.pdf))
- 운용성 Note는 ISO 9241-110의 controllability, user error robustness와 관련 있다고 적는다. ([25010:2023 샘플 3.4.3](https://cdn.standards.iteh.ai/samples/78176/13ff8ea97048443f99318920757df124/ISO-IEC-25010-2023.pdf))

### 25023:2016 측정이 1:1로 맞지 않는 곳

아래 표의 "2016 측정" 열은 2절 목록이다. "관계" 열은 서문의 변경 문장에서 직접 나온 것만 적었다.
측정이 새 부특성에 그대로 쓰일 수 있는지는 표준이 말하지 않는다. 확인 못 함.

| 2023 부특성 | 2011 대응 | 2016 측정 | 관계 |
|---|---|---|---|
| faultlessness | maturity를 대체 | RMa-1-G~RMa-4-S | 이름 변경. 측정 재분류 여부 확인 못 함 |
| user engagement | user interface aesthetics를 대체 | UIn-1-S Appearance aesthetics of user interfaces | 대체. 2016 측정은 S 하나뿐 |
| inclusivity | accessibility에서 분리 | UAc-1-G, UAc-2-S | 분할. 두 측정이 어느 쪽으로 가는지 확인 못 함 |
| user assistance | accessibility에서 분리 | UAc-1-G, UAc-2-S | 위와 같음 |
| self-descriptiveness | 없음(추가) | 해당 절 없음 | 2016에는 이름이 비슷한 UAp-3-S(Entry point self-descriptiveness), ULe-4-S(Self-explanatory user interface)가 다른 부특성 아래 있다 |
| resistance | 없음(추가) | 해당 절 없음 | 측정 없음 |
| scalability | 없음(추가) | 해당 절 없음 | 측정 없음 |
| safety의 5개 부특성 | 없음(추가) | 해당 절 없음 | 측정 없음 |
| interaction capability 전체 | usability를 대체 | 8.5절 Usability measures | 특성 이름 변경 |
| flexibility 전체 | portability를 대체 | 8.9절 Portability measures | 특성 이름 변경 |

- 2016판 8.5~8.9절 목차는 2011 이름(Usability, Maturity, User interface aesthetics, Accessibility, Portability)을 그대로 쓴다. ([25023 미리보기 목차](https://assets.vde-verlag.de/iec-normen/preview-pdf/info_isoiec25023%7Bed1.0%7Den.pdf))
- 2016판은 안전과 보안의 구체적 측정을 IEC TC 65와 ISO/IEC JTC 1/SC 27 표준에서 찾으라고 적는다. ([25023 샘플 6.2절 NOTE 1](https://cdn.standards.iteh.ai/samples/35747/34b91bc957f647ce8bbb2093907d7bc0/ISO-IEC-25023-2016.pdf))
- 25010:2023 Annex A "Comparison with the product quality model in ISO/IEC 25010:2011"이 있다. 내용은 확인 못 함. ([25010:2023 샘플 목차](https://cdn.standards.iteh.ai/samples/78176/13ff8ea97048443f99318920757df124/ISO-IEC-25010-2023.pdf))

## 4. ISO/IEC 25030

### 판과 상태

- 현재 판은 ISO/IEC 25030:2019 제2판이다. 2019-08 발행이다. 2007 제1판을 대체했다. ([25030 샘플](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))
- 2025년 검토에서 확인되었다(단계 90.93, 2025-01-03). 지금도 유효하다. ([committee.iso.org 72116](https://committee.iso.org/standard/72116.html))
- 개정(Amendment)은 목록에 없다. 새 DIS나 CD도 없다. ([committee.iso.org 72116](https://committee.iso.org/standard/72116.html))
- 25030:2019는 25010:2011과 25023을 인용 표준으로 둔다. 25010은 연도가 붙어 있다. ([25030 샘플 2절](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))
- 그래서 25030:2019 표 1은 사용 품질 요구사항(QIUR)의 모델을 "ISO/IEC 25010 Quality in use model"로 적는다. ([25030 샘플 6.4절](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf)) 2023년 이후 이 모델은 25019에 있다. ([25010:2023 샘플 서문](https://cdn.standards.iteh.ai/samples/78176/13ff8ea97048443f99318920757df124/ISO-IEC-25010-2023.pdf))

### 범위

- 25030은 시스템, 소프트웨어 제품, 데이터의 품질 요구사항 틀을 준다. 요구사항을 끌어내고(elicit), 정의하고, 쓰고, 관리하는 절차의 요구와 권고를 담는다. ([25030 샘플 1절](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))
- 기능 요구사항 같은 다른 요구사항은 다루지 않는다. 특정 품질 측정이나 개발 절차를 정하지도 않는다. ([25030 샘플 1절](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))
- 25010·25012 모델로 품질 요구사항을 분류한다. 2502n 측정으로 정량화한다. ([25030 샘플 1절](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))

### 품질 요구사항이 갖출 요소

확인한 것:

- 품질 요구사항의 정의: ICT 제품, 데이터, 서비스의 품질 속성에 대한 요구사항이다. 그 제품이 쓰이는 목적에서 나오는 요구를 만족시켜야 한다. ([25030 샘플 3.15](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))
- 요구사항의 정의: "statement which translates or expresses a need and its associated constraints and conditions". ISO/IEC/IEEE 15288에서 가져왔다. ([25030 샘플 3.16](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))
- 2019판의 주요 변경은 정의 단계를 분명히 한 것이다. "stating them exhaustively by using the quality models", "specifying them with the quality measures with criteria for evaluation". ([25030 샘플 서문](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))
- 품질 요구사항은 품질 모델과 품질 측정으로 정의한다. 제품 품질 요구사항(PQR)은 25010 제품 모델과 25023 측정을 쓴다. ([25030 샘플 6.4절 표 1](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))
- 측정 표의 각 항목은 ID, Name, Description, Measurement function을 갖는다고 25030도 다시 적는다. ([25030 샘플 6.4절](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))
- 25023은 목표값을 요구사항 명세에서 정한다고 적는다. 목표값은 요구사항이 바뀌면 함께 바뀐다고 본다. 측정을 한 번이 아니라 반복해서 적용하라고 적는다. ([25023 샘플 6.2절 NOTE 2](https://cdn.standards.iteh.ai/samples/35747/34b91bc957f647ce8bbb2093907d7bc0/ISO-IEC-25023-2016.pdf))

확인 못 한 것:

- 품질 요구사항 한 건이 반드시 담아야 할 요소의 공식 목록(예: 측정, 목표값, 조건, 우선순위)은 7.4.2절 "Definition of steps"에 있을 것으로 보인다. 본문은 유료 범위다. 확인 못 함.
- 부록 C "Example for specifying quality requirements"의 형식도 확인 못 함.

### 품질 요구사항의 종류와 대상

- 세 종류가 있다. ([25030 샘플 6.2절](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))
  - 사용 품질 요구사항(QIUR): 이해관계자 관점의 품질 수준이다. 제품 확인(validation)의 목표가 된다.
  - 제품 품질 요구사항(PQR): ICT 제품 관점의 품질 수준이다. 대부분 QIUR 같은 이해관계자 요구에서 파생된다.
  - 데이터 품질 요구사항(DQR): 제품과 연결된 데이터의 품질 수준이다.
- 기술 제품 품질 요구사항은 다른 PQR을 맞추기 위한 기술 속성(명세, 소스 코드 등)의 요구사항이다. 개발과 유지보수 중 검증(verification) 목표가 된다. ([25030 샘플 6.2절](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))
- PQR은 문서와 매뉴얼 같은 실행되지 않는 산출물에도 쓸 수 있다. ([25030 샘플 6.2절 NOTE 1](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))
- 요구사항의 출처는 두 가지다. 도메인 기반 요구사항은 이해관계자 요구에서 바로 나온다. ICT 요구사항은 설계 중 고른 기술 해법 때문에 새로 생긴다. ([25030 샘플 6.5.1절](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))
- 원문의 ICT 요구사항 예는 웹 기반 시스템이다. 브라우저 뒤로 가기 동작(기능 요구사항), UI의 자기 서술성(PQR: 학습성), 브라우저 호환성(PQR)이 생긴다. ([25030 샘플 6.5.1절](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))

### 이해관계자 요구에서 요구사항을 끌어내는 절차

목차로 확인한 구조다. ([25030 샘플 목차](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))

- 6.5 중요한 고려 사항: 요구사항 출처(6.5.1), ICT 제품 범주(6.5.2), 기능·데이터 요구사항과의 관계(6.5.3), 요구사항 파생(6.5.4), 품질 요구사항 간 상충(6.5.5)
- 7.2 품질 요구사항 절차 개요
- 7.3 품질 요구(needs) 끌어내기: 이해관계자 식별(7.3.1), 이해관계자 요구 정의(7.3.2)
- 7.4 품질 요구사항 정의 단계: 전체 설명(7.4.1), 단계 정의(7.4.2)
- 8 품질 요구사항 사용과 관리: 성공 요인(8.1), 추적성(8.2), 시험 요인(8.3)
- 부록 A 품질 요구 끌어내기 권장 절차, 부록 B 품질 요구를 품질 특성에 대응시키는 예, 부록 F 사용 품질 요구사항에서 제품 품질 요구사항으로 파생, 부록 G 제품 품질 특성 간 관계 예, 부록 I 이해관계자-대상 행렬 예, 부록 J ICT 제품 종류별 요구 품질 수준 예(결정표)

정의된 용어:

- 파생(derivation): 같은 시스템 수준에서 한 종류의 요구사항을 다른 종류로 옮기고 구체화하는 것이다. 예: QIUR에서 PQR로. ([25030 샘플 3.4](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))
- 배치(deployment): 시스템 분해에 따라 요구사항을 할당하는 것이다. ([25030 샘플 3.3](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))
- 이해관계자는 사용자, 개발자, 시험자, 프로젝트 관리자, 인수자, 독립 평가자, 데이터 소유자, 규제 기관 등을 포함한다. ([25030 샘플 3.18](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))
- 사용자는 주 사용자, 보조 사용자(콘텐츠 제공자, 관리자, 유지보수자 등), 간접 사용자로 나뉜다. ([25030 샘플 3.9, 3.11, 3.17](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))

- 7.2절: 품질 요구사항은 ISO/IEC/IEEE 15288의 이해관계자 요구·요구사항 정의 절차와 시스템 요구사항 정의 절차로 끌어내고, 정의하고, 분석하고, 유지해야 한다(shall). 앞 절차에서 QIUR이, 뒤 절차에서 PQR·DQR이 나온다. ([25030 카탈로그 발췌 7.2절](https://standards.iteh.ai/catalog/standards/iso/3e4d62fd-ada3-4b60-9848-f444393abb28/iso-iec-25030-2019))
- 7.3.1절: 품질 요구사항의 출처가 될 수 있는 모든 이해관계자 집단의 대표를 식별해야 한다(shall). ([25030 카탈로그 발췌 7.3.1절](https://standards.iteh.ai/catalog/standards/iso/3e4d62fd-ada3-4b60-9848-f444393abb28/iso-iec-25030-2019))
- 7.3.2절: 이해관계자에게서 품질 요구를 끌어내고, 그 요구에 우선순위를 매겨 선정해야 한다(shall). 원문은 아래 "5. 맞춤 허용 여부"에 인용했다.
- 7.4절(정의 단계) 각 단계의 내용, 입력과 출력은 확인 못 함.

25030은 ISO/IEC/IEEE 15288의 기술 절차에 맞춘다고 적는다. ([25030 샘플 1절](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))

### 25040·25041과의 관계

- 25030 머리말: 품질 요구사항은 평가 절차의 입력으로 쓸 수 있다. ([25030 샘플 머리말](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))
- 25040은 2024년 제2판이 나왔다. 2011판을 대체했다. ([25040:2024 미리보기](https://assets.vde-verlag.de/iec-normen/preview-pdf/info_isoiec25040%7Bed2.0%7Den.pdf), [committee.iso.org 35765](https://committee.iso.org/standard/35765.html))
- 25040:2024는 25030을 인용 표준으로 둔다. ([25040:2024 미리보기 2절](https://assets.vde-verlag.de/iec-normen/preview-pdf/info_isoiec25040%7Bed2.0%7Den.pdf))
- 25040:2024 머리말: 25030은 품질 모델과 측정을 요구사항에 쓰는 법, 25040은 평가에 쓰는 법을 다룬다. ([25040:2024 미리보기](https://assets.vde-verlag.de/iec-normen/preview-pdf/info_isoiec25040%7Bed2.0%7Den.pdf))
- 25040:2024는 평가를 네 종류로 넓혔다. 특정 용도 적합성, 품질 표준 자격, 요구사항 적합성 확인, 시장 적합성이다. ([25040:2024 미리보기 서문](https://assets.vde-verlag.de/iec-normen/preview-pdf/info_isoiec25040%7Bed2.0%7Den.pdf))
- 25041:2012(개발자·인수자·독립 평가자용 평가 지침)는 2024년 검토에서 확인되었다. 대체 문서는 없다. ([committee.iso.org 35766](https://committee.iso.org/standard/35766.html))
- 25023 머리말: 측정은 25010, 25030, 25040, 25041과 함께 쓰도록 되어 있다. ([25023 미리보기 머리말](https://assets.vde-verlag.de/iec-normen/preview-pdf/info_isoiec25023%7Bed1.0%7Den.pdf))
- 25030 본문이 25040·25041과의 관계를 따로 절로 다루는지는 확인 못 함. 목차에는 그런 절이 없다.

## 5. 맞춤(tailoring) 허용 여부

### 25023:2016: 허용, 단 근거를 적어야 함

적합성 조항 원문이다. ([25023 미리보기 2절](https://assets.vde-verlag.de/iec-normen/preview-pdf/info_isoiec25023%7Bed1.0%7Den.pdf))

> Any quality requirement specification or quality evaluation that conforms to this International Standard shall:
> a) select the quality characteristics and/or subcharacteristics to be specified or evaluated as defined in ISO/IEC 25010;
> b) for each selected characteristic or subcharacteristic, all the Generic (G) quality measures defined in Clause 8 should be used. If any are excluded, then provide a rationale;
> c) optionally select any Specific (S) quality measures in Clause 8 that are relevant;
> d) if any quality measure is modified, provide the rationale for the changes;
> e) define any additional quality measures and QMEs as per ISO/IEC 25021 that are not included in this International Standard.

정리하면 이렇다.

- 특성·부특성은 고른다(a). 전부 쓰라는 요구는 없다.
- 고른 부특성의 G 측정은 모두 쓰는 것이 권고(should)다. 빼면 근거를 적는다(b).
- S 측정은 선택이다(c).
- 측정을 고치면 근거를 적는다(d). 새 측정은 25021 형식으로 정의한다(e).

같은 표준의 다른 문장이다.

- "The user of this International Standard can modify the quality measures defined and can also define and use quality measures not identified or defined in this International Standard." ([25023 샘플 6.2절](https://cdn.standards.iteh.ai/samples/35747/34b91bc957f647ce8bbb2093907d7bc0/ISO-IEC-25023-2016.pdf))
- 고치거나 새로 만든 측정은 25010 모델과의 관계를 밝혀야 한다(should). ([25023 샘플 6.2절](https://cdn.standards.iteh.ai/samples/35747/34b91bc957f647ce8bbb2093907d7bc0/ISO-IEC-25023-2016.pdf))
- 측정 목록은 "not intended to be exhaustive"이다. 필요하면 다듬으라고 권한다. ([25023 미리보기 머리말](https://assets.vde-verlag.de/iec-normen/preview-pdf/info_isoiec25023%7Bed1.0%7Den.pdf))
- 사용자는 "quality characteristics of interest"에 맞는 측정을 고를 수 있다. ([25023 미리보기 머리말](https://assets.vde-verlag.de/iec-normen/preview-pdf/info_isoiec25023%7Bed1.0%7Den.pdf))

### 25030:2019: 요구는 빠짐없이 끌어내고, 우선순위로 선정한다

적합성 조항이다. ([25030 샘플 5절](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))

> "Any quality requirements specification that conforms to this document shall meet all the requirements described in Clauses 6, 7 and 8."

이 조항은 6~8절의 요구를 지키라는 뜻이다. 모델의 모든 특성에 요구사항을 쓰라는 문장은 아니다.

7.3.2절 "Defining stakeholder needs" 원문이다. ([25030 카탈로그 발췌 7.3.2절](https://standards.iteh.ai/catalog/standards/iso/3e4d62fd-ada3-4b60-9848-f444393abb28/iso-iec-25030-2019))

> "NOTE 3 Stakeholder needs include not only those stated explicitly but also those implicit or unrecognized. To elicit relevant stakeholder needs in a particular context of use exhaustively, the stakeholder-target matrix can be used, shown in Annex I."
>
> "The elicited stakeholders' quality needs shall be prioritized and be selected based on it, where the categories of the ICT product (6.5.2) should be taken into account to determine which quality characteristics are important to the target entity."

6.5.2절 "Categories of ICT products" 원문이다. ([25030 카탈로그 발췌 6.5.2절](https://standards.iteh.ai/catalog/standards/iso/3e4d62fd-ada3-4b60-9848-f444393abb28/iso-iec-25030-2019))

> "Quality required for one ICT product is different from that for another, and therefore the category of the target system is crucially important to determine which quality characteristics have higher priority and which quality measures should be used."

정리하면 이렇다.

- 빠짐없이 하는 일은 요구를 끌어내는 일이다. 7.3.2절은 "exhaustively"를 "relevant stakeholder needs"를 끌어내는 데 쓴다. 드러나지 않은 요구도 포함한다.
- 끌어낸 품질 요구는 우선순위를 매겨 선정해야 한다(shall). 25030 본문의 의무 조항이다.
- 어떤 품질 특성이 중요한지는 ICT 제품 범주를 고려해 정한다(should). 제품 범주는 어떤 측정을 쓸지도 정한다(6.5.2절).
- 서문의 "stating them exhaustively by using the quality models"는 정의 단계에 관한 말이다. ([25030 샘플 서문](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf)) 이 말이 7.4절에서 무엇을 요구하는지는 확인 못 함.
- 선정에서 빠진 요구나 특성을 어떻게 다루는지(근거 기록 등)는 7.3.2 NOTE 5 이후와 7.4절에 있을 수 있다. 발췌가 NOTE 5 중간("Not all stakeholder needs can be sel...")에서 끊긴다. 확인 못 함.
- 따라서 "어떤 특성이든 빼도 25030에 맞는다"는 결론도 이 발췌로는 나오지 않는다. 확인된 것은 선정이 절차 안에 있다는 점까지다.
- 부록 J 제목은 ICT 제품 종류마다 요구 품질 수준이 다르다는 예를 다룬다. 내용은 확인 못 함. ([25030 샘플 목차](https://cdn.standards.iteh.ai/samples/72116/9ebbfd4ff5af4fc0ac5274ae16214117/ISO-IEC-25030-2019.pdf))

### 25010:2023과 25002:2024

- 25010:2023은 모델을 "reference model"이라 부른다. ([25010:2023 샘플 1절](https://cdn.standards.iteh.ai/samples/78176/13ff8ea97048443f99318920757df124/ISO-IEC-25010-2023.pdf))
- 머리말은 이해관계자의 목표와 연결된 "necessary and desired quality characteristics"를 정의한다고 적는다. ([25010:2023 샘플 머리말](https://cdn.standards.iteh.ai/samples/78176/13ff8ea97048443f99318920757df124/ISO-IEC-25010-2023.pdf))
- 모델 활용 목록에 "validating the comprehensiveness of requirements definition"이 있다. 요구사항이 빠짐없는지 점검하는 용도다. ([25010:2023 샘플 1절](https://cdn.standards.iteh.ai/samples/78176/13ff8ea97048443f99318920757df124/ISO-IEC-25010-2023.pdf))
- 25010:2023 본문에 특성 선택이나 맞춤을 명시한 문장이 있는지 확인 못 함.
- 모델 사용법은 25002:2024로 옮겨졌다. 7.4 "Quality requirement priorities and conditions", 7.5 "Applying and extending quality models", 8.2.2 "Quality requirements definition"이 있다. ([25002 미리보기 목차](https://assets.vde-verlag.de/iec-normen/preview-pdf/info_isoiec25002%7Bed1.0%7Den.pdf)) 본문은 확인 못 함.

## 확인 못 함

- 25023:2016 8절 측정 표 원문. FCp-1-G와 PTb-1-G~PTb-5-G 외의 측정 함수와 A·B 정의 전부.
- 25023:2016 8절의 측정별 NOTE(해석 방향 예외 등).
- MMo-1-G의 정확한 이름("Coupling of components"와 "Coupling of concepts" 중 무엇인지).
- DIS 25000-23(25023 개정안)의 측정 목록과 25010:2023 정렬 여부, 최종 발행일.
- 25010:2023 원문의 신뢰성·보안성·유지보수성·유연성·안전성 정의 문장(이름은 해설 사이트로만 확인).
- 25010:2023 부록 A(2011판과의 비교)의 세부 대응표.
- 25010:2011 원문에 특성 선택을 허용하는 문장이 있는지.
- 25030:2019 7.3.2 NOTE 5 이후와 7.4절의 단계 내용, 각 단계의 입력과 출력.
- 25030:2019이 품질 요구사항 한 건에 요구하는 요소의 공식 목록(측정, 목표값, 조건, 우선순위 등).
- 25030:2019 부록 A, B, C, F, I, J의 내용.
- 25030:2019 서문의 "stating them exhaustively"가 7.4절에서 요구하는 것, 선정에서 빠진 요구·특성을 다루는 규칙.
- 25002:2024 7.4, 7.5, 8.2.2절 내용.
- ISO OBP 미리보기 전체(접속 차단).
