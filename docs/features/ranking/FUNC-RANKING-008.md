# FUNC-RANKING-008 단순 평균·별점 분포 계산

| 항목 | 내용 |
| --- | --- |
| 도메인 | RANKING |
| 기능 유형 | 배치·예약 처리 |
| 실행 주체 | System |
| 기능 목적 | 가중치 없이 리뷰 별점을 그대로 평균 낸 단순 평균(`raw_avg`)과 0.5점 단위 8구간 별점 분포(`rating_dist`)를 가게마다 계산한다. 가게 상세에서 가중 평점 옆에 "단순 평균"과 분포 막대를 보여 주어 가중 평점을 비교·이해할 수 있게 한다. 가중 평점 계산([FUNC-RANKING-007](FUNC-RANKING-007.md))과 같은 배치 단계에서 같은 리뷰 묶음으로 계산한다. |

## 실행 조건
- 시작 조건: 일일 배치 4단계(가게 평점) 안에서 실행
- 업무 입력: 가게별 반영 리뷰의 `review.rating`(0.1 단위, 1.0~5.0)
- 선행 조건: [FUNC-RANKING-007](FUNC-RANKING-007.md)과 같은 실행·같은 트랜잭션
- 종료 조건: `store_score.raw_avg`, `rating_dist`가 저장된다.

## 기본 처리 흐름
1. 가게별 반영 리뷰(`VISIBLE`, 작성자 `ACTIVE`)의 원래 별점을 모은다. 보정 별점이 아니라 사용자가 준 별점을 쓴다.
2. `raw_avg = AVG(rating)`, 소수 3자리로 저장한다.
3. 별점을 8구간으로 센다: `1.0-1.4`, `1.5-1.9`, `2.0-2.4`, `2.5-2.9`, `3.0-3.4`, `3.5-3.9`, `4.0-4.4`, `4.5-5.0`(5.0은 마지막 구간). 0건인 구간도 키를 넣는다.
4. 가중 평점과 함께 `store_score`에 UPSERT한다.

## 대체 및 예외 흐름
| 상황 | 처리 | 에러 코드 |
| --- | --- | --- |
| 반영 리뷰가 없는 가게 | 행을 만들지 않는다. 조회 측이 `rawAvg=null`, 8구간 모두 0으로 응답 | 없음 |
| HIDDEN 리뷰, 탈퇴 회원 리뷰 | 세지 않는다 | 없음 |
| 처리 중 예외 | [FUNC-RANKING-007](FUNC-RANKING-007.md)과 함께 롤백된다 | 없음(배치 이력 기록) |

## 데이터 및 상태 처리
- 쓰기: `store_score.raw_avg`, `store_score.rating_dist`(JSON, 8개 키)
- 읽기: `review`(rating, status), `member`(status)
- 리뷰어 개인 분포(MY 화면)는 `reviewer_stat.rating_dist`로 같은 구간 규칙을 쓰며 [FUNC-RANKING-006](FUNC-RANKING-006.md)이 계산한다.

## 권한 및 UI 처리
- 사용자 화면 없음(배치). 결과는 가게 상세(S04) 평점 영역의 단순 평균과 분포 막대로 전체 공개된다.

## 연관 기능
- 같은 단계: [FUNC-RANKING-007](FUNC-RANKING-007.md) 가게 가중 평점 계산
- 후행: [FUNC-RANKING-009](FUNC-RANKING-009.md) 평점 조회·갱신 시각
- 결합 계약: 가게 상세 API [API-STORE-005](../../../../../../../Downloads/docs/apis/store/API-STORE-005.md) `score.rawAvg`, `score.ratingDist`(8개 키 Object)로 노출된다.
- 다른 기능의 책임:
  - 화면 막대 그리기는 프론트의 책임이다.

## 수용 기준
- AC-RANKING-008-01: 8구간 개수의 합이 `review_count`(반영 리뷰 수)와 같다.
- AC-RANKING-008-02: 별점 5.0은 `4.5-5.0` 구간, 1.4는 `1.0-1.4` 구간에 들어간다.
- AC-RANKING-008-03: `raw_avg`는 보정 전 별점의 산술 평균이다.
- AC-RANKING-008-04: 리뷰가 없는 가게는 `rawAvg=null`, 8구간 모두 0으로 조회된다.

## 제외 범위
- 실시간 갱신
- 기간별 분포

## 비고
- 구간 키 문자열은 가게(`store_score`)와 리뷰어(`reviewer_stat`)가 같은 8개를 쓴다.
- 원본 별점이 0.1 단위이므로 구간 경계에 걸치는 값이 없다(예: 1.4 다음은 1.5).
