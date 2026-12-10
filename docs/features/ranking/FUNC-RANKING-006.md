# FUNC-RANKING-006 리뷰어 가중치 산정

| 항목 | 내용 |
| --- | --- |
| 도메인 | RANKING |
| 기능 유형 | 배치·예약 처리 |
| 실행 주체 | System |
| 기능 목적 | 하루 한 번 리뷰어마다 별점 성향(후하게·짜게 주는 정도), 팔로워 보정, 분야(기본 카테고리)별 전문도를 계산해 저장하고, 이를 리뷰 한 건 한 건의 보정 별점과 반영 가중치(`review_weight`)로 바꾼다. 같은 단계에서 MY 화면 통계(내 평균·별점 분포)도 함께 계산한다. 결과는 가게 가중 평점([FUNC-RANKING-007](FUNC-RANKING-007.md))의 입력이다. |

## 실행 조건
- 시작 조건: 일일 배치 2단계(리뷰어 가중치·MY 통계)와 3단계(리뷰 반영도). 가게 동기화(1단계) 뒤에 실행한다. 관리자 수동 실행([FUNC-ADMIN-004](../admin/FUNC-ADMIN-004.md), job_name=REVIEWER_WEIGHT)도 같다.
- 업무 입력: 반영 리뷰(`review.status=VISIBLE`, 작성자 `member.status=ACTIVE`), `store.category_id`, `member_follow`, 설정 계수 `k`(리뷰 수 보정 강도), 팔로워 보정 계수, 전문도 구간표, 가중치 상한 4.0
- 선행 조건: 같은 작업이 RUNNING이 아니다.
- 종료 조건: `reviewer_stat`, `reviewer_expertise`, `review_weight`가 오늘 `calculated_at`으로 갱신되고 오래된 행이 정리된다.

## 기본 처리 흐름
**3-1. 전체 평균**
1. 모든 반영 리뷰의 별점 평균 `μg`를 구한다.

**3-2. 리뷰어 통계(reviewer_stat)**
1. 반영 리뷰가 1건 이상인 회원마다 리뷰 수 `n`, 평균 `avg`를 구한다.
2. 리뷰 수 보정 평균 `shrunk_avg = (n × avg + k × μg) / (n + k)`. 리뷰가 적을수록 전체 평균 쪽으로 당겨진다.
3. 성향 보정값 `bias_offset = shrunk_avg − μg` (후하면 +, 짜면 −).
4. 팔로워 수 = `member_follow`에서 `following_id`가 이 회원이고 팔로워가 ACTIVE인 행 수. `follower_factor`는 팔로워 수에 따라 1.0~1.5(상한 1.5)로 정한다.
5. MY 통계: 별점 분포 `rating_dist`(0.5점 단위 8구간 `1.0-1.4`~`4.5-5.0`, 5.0은 마지막 구간), 평균 `avg_rating`, `review_count`.
6. `reviewer_stat`에 UPSERT한다(`calculated_at` = 이번 실행 시각).

**3-3. 분야 전문도(reviewer_expertise)**
1. 회원 × 기본 카테고리(`store.category_id`)별 반영 리뷰 수를 센다.
2. 설정된 구간표로 `weight`(0.5~3.0)를 정한다. 리뷰 수가 많을수록 크다.
3. `reviewer_expertise`에 UPSERT한다.

**3-4. 리뷰 반영도(review_weight)**
1. 반영 리뷰마다 `adjusted_rating = rating − bias_offset`을 계산하고 1.0~5.0으로 자른다(소수 3자리 보존).
2. `weight = min(4.0, 해당 가게 기본 카테고리의 전문도 weight × follower_factor)`.
3. `review_weight`에 UPSERT한다.

**3-5. 정리**
1. 이번 실행에서 갱신되지 않은 행(`calculated_at`이 이번 실행보다 이전)을 세 테이블에서 지운다. 리뷰가 모두 없어진 회원, 숨김 처리된 리뷰 등이 여기서 빠진다.
2. MY 화면의 BITE 평균(전체 반영 리뷰 평균 = `μg`)을 캐시에 갱신한다(다음 배치까지 유지).
3. 배치 이력을 SUCCESS로 바꾼다.

## 대체 및 예외 흐름
| 상황 | 처리 | 에러 코드 |
| --- | --- | --- |
| 반영 리뷰가 0건(서비스 초기) | `μg`를 계산하지 않고 세 테이블을 비운 뒤 성공 처리. BITE 평균 캐시는 `null` | 없음 |
| 탈퇴 회원 | 그 회원의 리뷰는 반영 리뷰가 아니므로 통계·가중치에서 빠지고 3-5에서 행이 지워진다 | 없음 |
| 탈퇴 회원의 팔로우 | 팔로워 수에서 뺀다 | 없음 |
| HIDDEN 리뷰 | 반영하지 않는다(MVP에는 숨김 경로가 없지만 규칙은 둔다) | 없음 |
| 이미 RUNNING | 시작하지 않는다 | `BATCH_RUNNING`(관리자 API에서만) |
| 처리 중 예외 | 트랜잭션 단위로 롤백하고 FAILED 기록. 이전 계산 결과가 그대로 남아 화면은 어제 값을 보여 준다. 이후 단계(가게 평점·랭킹)는 실행하지 않는다 | 없음(배치 이력 기록) |

## 데이터 및 상태 처리
- 쓰기: `reviewer_stat`(PK member_id), `reviewer_expertise`(PK member_id, category_id), `review_weight`(PK review_id), `batch_job_history`
- 읽기: `review`, `member`, `store`(category_id), `member_follow`
- 원본 리뷰는 바꾸지 않는다. 리뷰를 사용자가 지우면 `review_weight`는 FK CASCADE로 함께 지워진다.
- 계산값은 소수 3자리(DECIMAL(4,3))로 저장한다.

## 권한 및 UI 처리
- 사용자 화면 없음.
- 결과 노출: 리뷰 목록의 `weight`(반영도), reviewCard `reviewer.expertCategories`(전문도 높은 분야), MY 통계([FUNC-MYP-011](../myp/FUNC-MYP-011.md)).

## 연관 기능
- 후행: [FUNC-RANKING-007](FUNC-RANKING-007.md) 가게 가중 평점 계산, [FUNC-MYP-011](../myp/FUNC-MYP-011.md)
- 연계: [FUNC-FOLLOW-001](../follow/FUNC-FOLLOW-001.md) (팔로워 수 입력)
- 수동 실행: [FUNC-ADMIN-004](../admin/FUNC-ADMIN-004.md)
- 결합 계약:
  - 가게 평점 계산은 `review_weight.adjusted_rating`과 `weight`, 그리고 이번 실행의 `μg`를 쓴다.
  - MY 통계 API는 `reviewer_stat.avg_rating`(소수 둘째 자리로 응답), `rating_dist`, `calculated_at`을 쓴다.
- 다른 기능의 책임:
  - 팔로우 관계 생성·삭제는 FOLLOW 도메인의 책임이다.
  - 리뷰 숨김 처리는 ADMIN 도메인(확장)의 책임이다.

## 수용 기준
- AC-RANKING-006-01: 리뷰 1건뿐인 회원의 `shrunk_avg`는 그 별점보다 전체 평균 쪽에 가깝다.
- AC-RANKING-006-02: `follower_factor`는 1.0 이상 1.5 이하, 전문도 `weight`는 0.5 이상 3.0 이하다.
- AC-RANKING-006-03: 모든 `review_weight.weight`는 4.0 이하이고 `adjusted_rating`은 1.0~5.0이다.
- AC-RANKING-006-04: 탈퇴 회원의 리뷰·팔로우는 다음 배치 후 계산에서 빠진다.
- AC-RANKING-006-05: `rating_dist` 8구간 합이 `review_count`와 같다.
- AC-RANKING-006-06: 처리 중 실패하면 이전 계산 결과가 유지되고 가게 평점·랭킹 단계는 실행되지 않는다.

## 제외 범위
- 리뷰 작성 즉시 가중치 갱신
- 특화 카테고리 단위 전문도
- 리뷰 공감 수 반영(공감은 확장)

## 비고
- 전문도는 기본 카테고리 단위로 계산한다(특화 카테고리 전문도는 확장).
- 계수(`k`, 팔로워 보정 계수, 전문도 구간표, 상한)는 DB가 아니라 설정 파일에 둔다.
- 반영 가중치 상한 4.0, 팔로워 보정 1.0~1.5, 전문도 0.5~3.0.
- 보정 별점은 1.0~5.0 범위를 벗어나지 않게 자른다.
- MY 통계를 같은 단계에서 계산해 하루 한 번 갱신한다(방금 쓴 리뷰는 다음 배치 후 반영).
- `k`, 팔로워 보정 곡선, 전문도 구간표의 실제 값은 팀 확정 필요(시드 데이터로 분포를 보고 조정).
