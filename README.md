# BigQuery 앱 로그 분석: SQL 쿼리 모음

가상 음식 배달 앱 'Foodie Express'의 이벤트 로그를 BigQuery로 분석하면서 작성한 쿼리입니다.

- 데이터: `advanced.app_logs` (731,873행, 2022.08.01 – 2023.01.20, `event_date` 기준 일 단위 파티션)
- 강의에서 제공한 교육용 가상 데이터로, 실제 서비스 성과와는 무관합니다.
- 분석 과정과 결과는 포트폴리오 PDF에 정리했습니다.

## 목차

**0. 데이터 확인**

- [Q01. Event List](#q01-event-list)
- [Q02. Screen List](#q02-screen-list)
- [Q03. Event Date Timezone Check](#q03-event-date-timezone-check)
- [Q04. Session ID Uniqueness Check](#q04-session-id-uniqueness-check)

**1. 서비스 현황**

- [Q05. MAU](#q05-mau)
- [Q06. WAU](#q06-wau)
- [Q07. DAU](#q07-dau)
- [Q08. DAU by Weekday](#q08-dau-by-weekday)
- [Q09. Stickiness](#q09-stickiness)

**2. 퍼널**

- [Q10. Overall Funnel](#q10-overall-funnel)
- [Q11. Funnel by Category Path](#q11-funnel-by-category-path)
- [Q12. Funnel by Search Path](#q12-funnel-by-search-path)

**3. 리텐션**

- [Q13. Weekly Retention](#q13-weekly-retention)
- [Q14. Monthly Retention](#q14-monthly-retention)
- [Q15. Active Days per Month](#q15-active-days-per-month)
- [Q16. Retain User Classification](#q16-retain-user-classification)
- [Q17. Cohort Retention](#q17-cohort-retention)
- [Q18. Weekly Payment Retention](#q18-weekly-payment-retention)
- [Q19. Monthly Payment Retention](#q19-monthly-payment-retention)

**4. 체류 시간**

- [Q20. Average Session Duration](#q20-average-session-duration)
- [Q21. Session Duration by Payment](#q21-session-duration-by-payment)
- [Q22. Duration by Screen](#q22-duration-by-screen)

**5. 가설 검증**

- [Q23. Hypothesis 1-2 Weekday Payment](#q23-hypothesis-1-2-weekday-payment)
- [Q24. Hypothesis 8 Dormant Rate](#q24-hypothesis-8-dormant-rate)
- [Q25. Hypothesis 14 Recommend Click](#q25-hypothesis-14-recommend-click)
- [Q26. Hypothesis 5 Search Keyword](#q26-hypothesis-5-search-keyword)
- [Q27. Hypothesis 12 Food Detail Duration](#q27-hypothesis-12-food-detail-duration)
- [Q28. Hypothesis 15 Banner Click](#q28-hypothesis-15-banner-click)

---

## 0. 데이터 확인

### Q01. Event List

이벤트 종류와 발생 횟수 확인 (14종)

```sql
SELECT
  event_name,
  COUNT(*) AS cnt
FROM advanced.app_logs
GROUP BY event_name
ORDER BY cnt DESC
```

[↑ 목차](#목차)

### Q02. Screen List

`screen_view`의 `firebase_screen` 값으로 화면 종류 확인 (8종)

```sql
WITH base AS (
  SELECT
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'firebase_screen') AS firebase_screen
  FROM advanced.app_logs
  WHERE event_name = 'screen_view'
)

SELECT DISTINCT
  firebase_screen
FROM base
WHERE firebase_screen IS NOT NULL
```

[↑ 목차](#목차)

### Q03. Event Date Timezone Check

`event_date`가 한국 시간 기준 날짜인지 확인 → 731,873행 모두 일치하여 이후 분석은 `event_date`를 그대로 사용

```sql
SELECT
  COUNT(*) AS total_rows,
  COUNTIF(event_date = DATE(TIMESTAMP_MICROS(event_timestamp), 'Asia/Seoul')) AS match_kst,
  COUNTIF(event_date = DATE(TIMESTAMP_MICROS(event_timestamp))) AS match_utc
FROM advanced.app_logs
```

[↑ 목차](#목차)

### Q04. Session ID Uniqueness Check

하나의 `session_id`를 여러 사용자가 공유하는지 확인 → 0개여서 이후 세션 분석은 `session_id`만으로 구분

```sql
WITH base AS (
  SELECT
    user_pseudo_id,
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'session_id') AS session_id
  FROM advanced.app_logs
), session_users AS (
  SELECT
    session_id,
    COUNT(DISTINCT user_pseudo_id) AS user_cnt
  FROM base
  WHERE session_id IS NOT NULL
  GROUP BY session_id
)

SELECT
  COUNT(DISTINCT session_id) AS total_sessions,
  COUNTIF(user_cnt > 1) AS shared_sessions
FROM session_users
```

[↑ 목차](#목차)

---

## 1. 서비스 현황

### Q05. MAU

월별 활성 사용자 수 (`user_pseudo_id` 기준)

```sql
SELECT
  FORMAT_DATE('%Y-%m', event_date) AS event_month,
  COUNT(DISTINCT user_pseudo_id) AS MAU
FROM advanced.app_logs
GROUP BY event_month
ORDER BY event_month
```

[↑ 목차](#목차)

### Q06. WAU

주별 활성 사용자 수 (월요일 시작)

```sql
SELECT
  DATE_TRUNC(event_date, WEEK(MONDAY)) AS event_week,
  COUNT(DISTINCT user_pseudo_id) AS WAU
FROM advanced.app_logs
GROUP BY event_week
ORDER BY event_week
```

[↑ 목차](#목차)

### Q07. DAU

일별 활성 사용자 수

```sql
SELECT
  event_date,
  COUNT(DISTINCT user_pseudo_id) AS DAU
FROM advanced.app_logs
GROUP BY event_date
ORDER BY event_date
```

[↑ 목차](#목차)

### Q08. DAU by Weekday

요일별 평균 DAU

```sql
WITH daily_dau AS (
  SELECT
    event_date,
    CAST(FORMAT_DATE('%w', event_date) AS INT64) AS day_num,
    COUNT(DISTINCT user_pseudo_id) AS DAU
  FROM advanced.app_logs
  GROUP BY event_date, day_num
)

SELECT
  CASE day_num
    WHEN 0 THEN '일'
    WHEN 1 THEN '월'
    WHEN 2 THEN '화'
    WHEN 3 THEN '수'
    WHEN 4 THEN '목'
    WHEN 5 THEN '금'
    WHEN 6 THEN '토'
  END AS day_of_week,
  ROUND(AVG(DAU), 1) AS avg_dau
FROM daily_dau
GROUP BY day_num
ORDER BY day_num
```

[↑ 목차](#목차)

### Q09. Stickiness

월별 DAU/MAU

```sql
WITH mau_table AS (
  SELECT
    FORMAT_DATE('%Y-%m', event_date) AS event_month,
    COUNT(DISTINCT user_pseudo_id) AS MAU
  FROM advanced.app_logs
  GROUP BY event_month
), daily_dau AS (
  SELECT
    event_date,
    FORMAT_DATE('%Y-%m', event_date) AS event_month,
    COUNT(DISTINCT user_pseudo_id) AS DAU
  FROM advanced.app_logs
  GROUP BY event_date, event_month
), dau_table AS (
  SELECT
    event_month,
    AVG(DAU) AS avg_dau
  FROM daily_dau
  GROUP BY event_month
)

SELECT
  mt.event_month,
  ROUND(dt.avg_dau / mt.MAU, 3) AS stickiness
FROM mau_table AS mt
LEFT JOIN dau_table AS dt
  ON mt.event_month = dt.event_month
ORDER BY mt.event_month
```

[↑ 목차](#목차)

---

## 2. 퍼널

### Q10. Overall Funnel

welcome → home → restaurant → food_detail → cart → 결제까지 단계별 사용자 수와 전환율 (Open 퍼널)

```sql
WITH base AS (
  SELECT
    user_pseudo_id,
    event_name,
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'firebase_screen') AS firebase_screen
  FROM advanced.app_logs
  WHERE event_name IN ('screen_view', 'click_payment')
), event_with_screen AS (
  SELECT
    user_pseudo_id,
    CONCAT(event_name, '-', firebase_screen) AS event_name_with_screen
  FROM base
), step_counts AS (
  SELECT
    event_name_with_screen,
    CASE event_name_with_screen
      WHEN 'screen_view-welcome' THEN 1
      WHEN 'screen_view-home' THEN 2
      WHEN 'screen_view-restaurant' THEN 3
      WHEN 'screen_view-food_detail' THEN 4
      WHEN 'screen_view-cart' THEN 5
      WHEN 'click_payment-cart' THEN 6
    END AS step_number,
    COUNT(DISTINCT user_pseudo_id) AS cnt
  FROM event_with_screen
  GROUP BY event_name_with_screen, step_number
  HAVING step_number IS NOT NULL
)

SELECT
  event_name_with_screen,
  step_number,
  cnt,
  ROUND(cnt / LAG(cnt) OVER(ORDER BY step_number), 2) AS step_conversion_rate,
  ROUND(cnt / FIRST_VALUE(cnt) OVER(ORDER BY step_number), 2) AS total_conversion_rate
FROM step_counts
ORDER BY step_number
```

[↑ 목차](#목차)

### Q11. Funnel by Category Path

카테고리 탐색 경로 사용자의 단계별 전환율 (두 경로를 모두 거친 사용자는 제외)

```sql
WITH base AS (
  SELECT
    user_pseudo_id,
    event_name,
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'firebase_screen') AS firebase_screen
  FROM advanced.app_logs
  WHERE event_name IN ('screen_view', 'click_payment')
), event_with_screen AS (
  SELECT
    user_pseudo_id,
    CONCAT(event_name, '-', firebase_screen) AS event_name_with_screen
  FROM base
), user_path AS (
  SELECT
    user_pseudo_id,
    CASE
      # 두 경로를 모두 거친 사용자는 순수한 경로 비교를 위해 제외
      WHEN COUNTIF(event_name_with_screen = 'screen_view-food_category') > 0
        AND COUNTIF(event_name_with_screen = 'screen_view-search_result') > 0 THEN NULL
      WHEN COUNTIF(event_name_with_screen = 'screen_view-food_category') > 0 THEN 'category'
      WHEN COUNTIF(event_name_with_screen = 'screen_view-search_result') > 0 THEN 'search'
    END AS path_type
  FROM event_with_screen
  GROUP BY user_pseudo_id
), step_counts AS (
  SELECT
    e.event_name_with_screen,
    CASE e.event_name_with_screen
      WHEN 'screen_view-welcome' THEN 1
      WHEN 'screen_view-home' THEN 2
      WHEN 'screen_view-food_category' THEN 3
      WHEN 'screen_view-restaurant' THEN 4
      WHEN 'screen_view-food_detail' THEN 5
      WHEN 'screen_view-cart' THEN 6
      WHEN 'click_payment-cart' THEN 7
    END AS step_number,
    COUNT(DISTINCT e.user_pseudo_id) AS cnt
  FROM event_with_screen AS e
  JOIN user_path AS u
    ON e.user_pseudo_id = u.user_pseudo_id
  WHERE u.path_type = 'category'
  GROUP BY e.event_name_with_screen, step_number
  HAVING step_number IS NOT NULL
)

SELECT
  event_name_with_screen,
  step_number,
  cnt,
  ROUND(cnt / LAG(cnt) OVER(ORDER BY step_number), 2) AS step_conversion_rate,
  ROUND(cnt / FIRST_VALUE(cnt) OVER(ORDER BY step_number), 2) AS total_conversion_rate
FROM step_counts
ORDER BY step_number
```

[↑ 목차](#목차)

### Q12. Funnel by Search Path

검색 탐색 경로 사용자의 단계별 전환율

```sql
WITH base AS (
  SELECT
    user_pseudo_id,
    event_name,
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'firebase_screen') AS firebase_screen
  FROM advanced.app_logs
  WHERE event_name IN ('screen_view', 'click_payment')
), event_with_screen AS (
  SELECT
    user_pseudo_id,
    CONCAT(event_name, '-', firebase_screen) AS event_name_with_screen
  FROM base
), user_path AS (
  SELECT
    user_pseudo_id,
    CASE
      # 두 경로를 모두 거친 사용자는 순수한 경로 비교를 위해 제외
      WHEN COUNTIF(event_name_with_screen = 'screen_view-food_category') > 0
        AND COUNTIF(event_name_with_screen = 'screen_view-search_result') > 0 THEN NULL
      WHEN COUNTIF(event_name_with_screen = 'screen_view-food_category') > 0 THEN 'category'
      WHEN COUNTIF(event_name_with_screen = 'screen_view-search_result') > 0 THEN 'search'
    END AS path_type
  FROM event_with_screen
  GROUP BY user_pseudo_id
), step_counts AS (
  SELECT
    e.event_name_with_screen,
    CASE e.event_name_with_screen
      WHEN 'screen_view-welcome' THEN 1
      WHEN 'screen_view-home' THEN 2
      WHEN 'screen_view-search_result' THEN 3
      WHEN 'screen_view-restaurant' THEN 4
      WHEN 'screen_view-food_detail' THEN 5
      WHEN 'screen_view-cart' THEN 6
      WHEN 'click_payment-cart' THEN 7
    END AS step_number,
    COUNT(DISTINCT e.user_pseudo_id) AS cnt
  FROM event_with_screen AS e
  JOIN user_path AS u
    ON e.user_pseudo_id = u.user_pseudo_id
  WHERE u.path_type = 'search'
  GROUP BY e.event_name_with_screen, step_number
  HAVING step_number IS NOT NULL
)

SELECT
  event_name_with_screen,
  step_number,
  cnt,
  ROUND(cnt / LAG(cnt) OVER(ORDER BY step_number), 2) AS step_conversion_rate,
  ROUND(cnt / FIRST_VALUE(cnt) OVER(ORDER BY step_number), 2) AS total_conversion_rate
FROM step_counts
ORDER BY step_number
```

[↑ 목차](#목차)

---

## 3. 리텐션

### Q13. Weekly Retention

첫 방문 주 기준 주차별 재방문율

```sql
WITH base AS (
  SELECT DISTINCT
    user_pseudo_id,
    event_date
  FROM advanced.app_logs
), user_periods AS (
  SELECT DISTINCT
    user_pseudo_id,
    DATE_TRUNC(MIN(event_date) OVER(PARTITION BY user_pseudo_id), WEEK(MONDAY)) AS first_week,
    DATE_TRUNC(event_date, WEEK(MONDAY)) AS event_week
  FROM base
), user_counts AS (
  SELECT
    DATE_DIFF(event_week, first_week, WEEK) AS diff_of_week,
    COUNT(DISTINCT user_pseudo_id) AS user_cnt
  FROM user_periods
  GROUP BY diff_of_week
), user_counts_with_first AS (
  SELECT
    diff_of_week,
    user_cnt,
    FIRST_VALUE(user_cnt) OVER(ORDER BY diff_of_week) AS first_week_user_cnt
  FROM user_counts
)

SELECT
  diff_of_week,
  user_cnt,
  first_week_user_cnt,
  ROUND(SAFE_DIVIDE(user_cnt, first_week_user_cnt), 2) AS retention_rate
FROM user_counts_with_first
ORDER BY diff_of_week
```

[↑ 목차](#목차)

### Q14. Monthly Retention

첫 방문 월 기준 월차별 재방문율

```sql
WITH base AS (
  SELECT DISTINCT
    user_pseudo_id,
    event_date
  FROM advanced.app_logs
), user_periods AS (
  SELECT DISTINCT
    user_pseudo_id,
    DATE_TRUNC(MIN(event_date) OVER(PARTITION BY user_pseudo_id), MONTH) AS first_month,
    DATE_TRUNC(event_date, MONTH) AS event_month
  FROM base
), user_counts AS (
  SELECT
    DATE_DIFF(event_month, first_month, MONTH) AS diff_of_month,
    COUNT(DISTINCT user_pseudo_id) AS user_cnt
  FROM user_periods
  GROUP BY diff_of_month
), user_counts_with_first AS (
  SELECT
    diff_of_month,
    user_cnt,
    FIRST_VALUE(user_cnt) OVER(ORDER BY diff_of_month) AS first_month_user_cnt
  FROM user_counts
)

SELECT
  diff_of_month,
  user_cnt,
  first_month_user_cnt,
  ROUND(SAFE_DIVIDE(user_cnt, first_month_user_cnt), 2) AS retention_rate
FROM user_counts_with_first
ORDER BY diff_of_month
```

[↑ 목차](#목차)

### Q15. Active Days per Month

사용자당 월평균 접속일 → 사용자 상태 분류를 월 단위로 정한 근거

```sql
WITH user_month_days AS (
  SELECT
    user_pseudo_id,
    DATE_TRUNC(event_date, MONTH) AS event_month,
    COUNT(DISTINCT event_date) AS active_days
  FROM advanced.app_logs
  GROUP BY user_pseudo_id, event_month
)

SELECT
  event_month,
  ROUND(AVG(active_days), 2) AS avg_days_per_user
FROM user_month_days
GROUP BY event_month
ORDER BY event_month
```

[↑ 목차](#목차)

### Q16. Retain User Classification

월별 New · Current · Resurrected · Dormant 분류. 로그에 없는 Dormant는 LEAD로 다음 접속 월을 확인해 직접 생성

```sql
WITH base AS (
  SELECT DISTINCT
    user_pseudo_id,
    DATE_TRUNC(event_date, MONTH) AS event_month
  FROM advanced.app_logs
), first_lag_lead_month AS (
  SELECT
    user_pseudo_id,
    event_month,
    LAG(event_month) OVER(PARTITION BY user_pseudo_id ORDER BY event_month) AS lag_month,
    LEAD(event_month) OVER(PARTITION BY user_pseudo_id ORDER BY event_month) AS lead_month
  FROM base
), new_current_resurrected AS (
  SELECT
    user_pseudo_id,
    event_month,
    CASE
      WHEN lag_month IS NULL THEN 'new'
      WHEN DATE_DIFF(event_month, lag_month, MONTH) = 1 THEN 'current'
      ELSE 'resurrected'
    END AS retain_user
  FROM first_lag_lead_month
), dormants AS (
  # Dormant는 이번 달 로그에 존재하지 않으므로, LEAD로 다음 접속 월을 확인해 다음 달에 접속하지 않은 경우 Dormant로 분류
  # Dormant가 실제로 발생한 달은 다음 달이므로 DATE_ADD로 1달을 더해 보정
  SELECT
    user_pseudo_id,
    DATE_ADD(event_month, INTERVAL 1 MONTH) AS event_month,
    'dormant' AS retain_user
  FROM first_lag_lead_month
  WHERE DATE_DIFF(lead_month, event_month, MONTH) != 1
    OR lead_month IS NULL
), retain_users AS (
  SELECT
    user_pseudo_id,
    event_month,
    retain_user
  FROM new_current_resurrected
  # 두 결과에 겹치는 행이 없어 중복 제거가 필요 없으므로 UNION ALL 사용
  UNION ALL
  SELECT
    user_pseudo_id,
    event_month,
    retain_user
  FROM dormants
  # 2023년 2월은 데이터에 없는 달이므로 제외
  WHERE event_month < DATE '2023-02-01'
)

SELECT
  event_month,
  # new, current는 BigQuery 예약어라 백틱(`)으로 감싸서 컬럼명으로 사용
  COUNTIF(retain_user = 'new') AS `new`,
  COUNTIF(retain_user = 'current') AS `current`,
  COUNTIF(retain_user = 'resurrected') AS resurrected,
  COUNTIF(retain_user = 'dormant') AS dormant
FROM retain_users
GROUP BY event_month
ORDER BY event_month
```

[↑ 목차](#목차)

### Q17. Cohort Retention

첫 방문 주차별 코호트 리텐션

```sql
WITH base AS (
  SELECT DISTINCT
    user_pseudo_id,
    event_date
  FROM advanced.app_logs
), user_weeks AS (
  SELECT DISTINCT
    user_pseudo_id,
    DATE_TRUNC(MIN(event_date) OVER(PARTITION BY user_pseudo_id), WEEK(MONDAY)) AS first_week,
    DATE_TRUNC(event_date, WEEK(MONDAY)) AS event_week
  FROM base
), user_counts AS (
  SELECT
    first_week,
    DATE_DIFF(event_week, first_week, WEEK) AS weeks_after_first_week,
    COUNT(DISTINCT user_pseudo_id) AS active_users
  FROM user_weeks
  GROUP BY first_week, weeks_after_first_week
), user_counts_with_cohort AS (
  SELECT
    first_week,
    weeks_after_first_week,
    active_users,
    FIRST_VALUE(active_users) OVER(PARTITION BY first_week ORDER BY weeks_after_first_week) AS cohort_users
  FROM user_counts
)

SELECT
  first_week,
  weeks_after_first_week,
  active_users,
  cohort_users,
  ROUND(SAFE_DIVIDE(active_users, cohort_users), 2) AS retention_rate
FROM user_counts_with_cohort
ORDER BY first_week, weeks_after_first_week
```

[↑ 목차](#목차)

### Q18. Weekly Payment Retention

첫 결제 주 기준 주차별 재결제율 (`click_payment`)

```sql
WITH base AS (
  SELECT DISTINCT
    user_pseudo_id,
    event_date
  FROM advanced.app_logs
  WHERE event_name = 'click_payment'
), user_periods AS (
  SELECT DISTINCT
    user_pseudo_id,
    DATE_TRUNC(MIN(event_date) OVER(PARTITION BY user_pseudo_id), WEEK(MONDAY)) AS first_week,
    DATE_TRUNC(event_date, WEEK(MONDAY)) AS event_week
  FROM base
), user_counts AS (
  SELECT
    DATE_DIFF(event_week, first_week, WEEK) AS diff_of_week,
    COUNT(DISTINCT user_pseudo_id) AS user_cnt
  FROM user_periods
  GROUP BY diff_of_week
), user_counts_with_first AS (
  SELECT
    diff_of_week,
    user_cnt,
    FIRST_VALUE(user_cnt) OVER(ORDER BY diff_of_week) AS first_week_user_cnt
  FROM user_counts
)

SELECT
  diff_of_week,
  user_cnt,
  first_week_user_cnt,
  ROUND(SAFE_DIVIDE(user_cnt, first_week_user_cnt), 2) AS retention_rate
FROM user_counts_with_first
ORDER BY diff_of_week
```

[↑ 목차](#목차)

### Q19. Monthly Payment Retention

첫 결제 월 기준 월차별 재결제율

```sql
WITH base AS (
  SELECT DISTINCT
    user_pseudo_id,
    event_date
  FROM advanced.app_logs
  WHERE event_name = 'click_payment'
), user_periods AS (
  SELECT DISTINCT
    user_pseudo_id,
    DATE_TRUNC(MIN(event_date) OVER(PARTITION BY user_pseudo_id), MONTH) AS first_month,
    DATE_TRUNC(event_date, MONTH) AS event_month
  FROM base
), user_counts AS (
  SELECT
    DATE_DIFF(event_month, first_month, MONTH) AS diff_of_month,
    COUNT(DISTINCT user_pseudo_id) AS user_cnt
  FROM user_periods
  GROUP BY diff_of_month
), user_counts_with_first AS (
  SELECT
    diff_of_month,
    user_cnt,
    FIRST_VALUE(user_cnt) OVER(ORDER BY diff_of_month) AS first_month_user_cnt
  FROM user_counts
)

SELECT
  diff_of_month,
  user_cnt,
  first_month_user_cnt,
  ROUND(SAFE_DIVIDE(user_cnt, first_month_user_cnt), 2) AS retention_rate
FROM user_counts_with_first
ORDER BY diff_of_month
```

[↑ 목차](#목차)

---

## 4. 체류 시간

### Q20. Average Session Duration

세션 내 첫 이벤트와 마지막 이벤트의 차이 (이벤트 1건뿐인 세션 제외)

```sql
WITH base AS (
  SELECT
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'session_id') AS session_id,
    TIMESTAMP_MICROS(event_timestamp) AS event_time
  FROM advanced.app_logs
), session_duration AS (
  SELECT
    session_id,
    TIMESTAMP_DIFF(MAX(event_time), MIN(event_time), SECOND) AS duration_seconds
  FROM base
  WHERE session_id IS NOT NULL
  GROUP BY session_id
  # 이벤트가 1건뿐인 세션(체류 시간 0초)은 제외
  HAVING duration_seconds > 0
)

SELECT
  ROUND(AVG(duration_seconds), 1) AS avg_duration_seconds
FROM session_duration
```

[↑ 목차](#목차)

### Q21. Session Duration by Payment

결제 세션과 비결제 세션의 평균 체류 시간 비교

```sql
WITH base AS (
  SELECT
    event_name,
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'session_id') AS session_id,
    TIMESTAMP_MICROS(event_timestamp) AS event_time
  FROM advanced.app_logs
), session_stats AS (
  SELECT
    session_id,
    TIMESTAMP_DIFF(MAX(event_time), MIN(event_time), SECOND) AS duration_seconds,
    MAX(IF(event_name = 'click_payment', 1, 0)) AS has_payment
  FROM base
  WHERE session_id IS NOT NULL
  GROUP BY session_id
  HAVING duration_seconds > 0
)

SELECT
  IF(has_payment = 1, 'payment', 'no_payment') AS payment_yn,
  ROUND(AVG(duration_seconds), 1) AS avg_duration_seconds
FROM session_stats
GROUP BY has_payment
ORDER BY has_payment DESC
```

[↑ 목차](#목차)

### Q22. Duration by Screen

화면별 평균 체류 시간 (다음 화면 이벤트까지의 시간)

```sql
WITH base AS (
  SELECT
    event_name,
    TIMESTAMP_MICROS(event_timestamp) AS event_time,
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'session_id') AS session_id,
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'firebase_screen') AS firebase_screen
  FROM advanced.app_logs
), screen_duration AS (
  SELECT
    firebase_screen,
    # 다음 화면 이벤트까지의 시간을 해당 화면의 체류 시간으로 정의
    TIMESTAMP_DIFF(LEAD(event_time) OVER(PARTITION BY session_id ORDER BY event_time), event_time, SECOND) AS duration_seconds
  FROM base
  WHERE event_name = 'screen_view'
    AND firebase_screen IS NOT NULL
    AND session_id IS NOT NULL
)

SELECT
  firebase_screen,
  ROUND(AVG(duration_seconds), 1) AS avg_duration_seconds
FROM screen_duration
WHERE duration_seconds > 0
GROUP BY firebase_screen
ORDER BY avg_duration_seconds DESC
```

[↑ 목차](#목차)

---

## 5. 가설 검증

### Q23. Hypothesis 1-2 Weekday Payment

가설 1·2: 요일별 평균 DAU와 평균 결제 수

```sql
WITH daily_summary AS (
  SELECT
    event_date,
    CAST(FORMAT_DATE('%u', event_date) AS INT64) AS dow_num,
    COUNT(DISTINCT user_pseudo_id) AS dau,
    COUNTIF(event_name = 'click_payment') AS payment_cnt
  FROM advanced.app_logs
  GROUP BY event_date, dow_num
)

SELECT
  CASE dow_num
    WHEN 1 THEN '월'
    WHEN 2 THEN '화'
    WHEN 3 THEN '수'
    WHEN 4 THEN '목'
    WHEN 5 THEN '금'
    WHEN 6 THEN '토'
    WHEN 7 THEN '일'
  END AS day_of_week,
  ROUND(AVG(dau), 1) AS avg_dau,
  ROUND(AVG(payment_cnt), 1) AS avg_daily_payment
FROM daily_summary
GROUP BY dow_num
ORDER BY dow_num
```

[↑ 목차](#목차)

### Q24. Hypothesis 8 Dormant Rate

가설 8: 상태별 다음 달 휴면 전환율. 다음 달 데이터가 불완전한 12월·1월은 제외하고 8~11월 기준으로 계산

```sql
WITH base AS (
  SELECT DISTINCT
    user_pseudo_id,
    DATE_TRUNC(event_date, MONTH) AS event_month
  FROM advanced.app_logs
), first_lag_lead_month AS (
  SELECT
    user_pseudo_id,
    event_month,
    LAG(event_month) OVER(PARTITION BY user_pseudo_id ORDER BY event_month) AS lag_month,
    LEAD(event_month) OVER(PARTITION BY user_pseudo_id ORDER BY event_month) AS lead_month
  FROM base
), new_current_resurrected AS (
  SELECT
    user_pseudo_id,
    event_month,
    lead_month,
    CASE
      WHEN lag_month IS NULL THEN 'new'
      WHEN DATE_DIFF(event_month, lag_month, MONTH) = 1 THEN 'current'
      ELSE 'resurrected'
    END AS retain_user
  FROM first_lag_lead_month
), dormant_rate AS (
  SELECT
    retain_user,
    COUNT(*) AS total_cnt,
    COUNTIF(DATE_DIFF(lead_month, event_month, MONTH) != 1 OR lead_month IS NULL) AS dormant_next_month_cnt
  FROM new_current_resurrected
  # 다음 달 데이터가 온전한 8~11월만 계산
  # (2023년 1월은 다음 달 데이터가 없고, 2022년 12월은 다음 달인 1월이 20일까지만 있음)
  WHERE event_month < DATE '2022-12-01'
  GROUP BY retain_user
)

SELECT
  retain_user,
  total_cnt,
  dormant_next_month_cnt,
  ROUND(dormant_next_month_cnt / total_cnt, 2) AS dormant_rate,
  # 상태별 사용자 비중과 휴면 전환 중 비중
  ROUND(total_cnt / SUM(total_cnt) OVER(), 2) AS user_share,
  ROUND(dormant_next_month_cnt / SUM(dormant_next_month_cnt) OVER(), 2) AS dormant_share
FROM dormant_rate
ORDER BY dormant_rate DESC
```

[↑ 목차](#목차)

### Q25. Hypothesis 14 Recommend Click

가설 14: 추천 음식 클릭 여부에 따른 세션 결제 전환율

```sql
WITH base AS (
  SELECT
    event_name,
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'session_id') AS session_id
  FROM advanced.app_logs
), all_sessions AS (
  SELECT DISTINCT
    session_id
  FROM base
  WHERE session_id IS NOT NULL
), session_summary AS (
  SELECT
    s.session_id,
    MAX(CASE WHEN b.event_name = 'click_recommend_food' THEN 1 ELSE 0 END) AS has_recommend_click,
    MAX(CASE WHEN b.event_name = 'click_payment' THEN 1 ELSE 0 END) AS has_payment
  FROM all_sessions AS s
  LEFT JOIN base AS b
    ON s.session_id = b.session_id
  GROUP BY s.session_id
)

SELECT
  has_recommend_click,
  COUNT(*) AS session_cnt,
  SUM(has_payment) AS payment_cnt,
  ROUND(SUM(has_payment) / COUNT(*), 2) AS conversion_rate
FROM session_summary
GROUP BY has_recommend_click
ORDER BY has_recommend_click
```

[↑ 목차](#목차)

### Q26. Hypothesis 5 Search Keyword

가설 5: 검색어별 음식점 화면 전환율 (세션 기준)

```sql
WITH base AS (
  SELECT
    event_name,
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'session_id') AS session_id,
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'search_keyword') AS search_keyword,
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'firebase_screen') AS firebase_screen
  FROM advanced.app_logs
  WHERE event_name IN ('request_search', 'screen_view')
), session_summary AS (
  SELECT
    session_id,
    MAX(IF(event_name = 'request_search', search_keyword, NULL)) AS search_keyword,
    MAX(IF(event_name = 'screen_view' AND firebase_screen = 'restaurant', 1, 0)) AS has_restaurant
  FROM base
  WHERE session_id IS NOT NULL
  GROUP BY session_id
  HAVING search_keyword IS NOT NULL
)

SELECT
  search_keyword,
  COUNT(*) AS search_cnt,
  SUM(has_restaurant) AS converted_cnt,
  ROUND(SUM(has_restaurant) / COUNT(*), 2) AS conversion_rate
FROM session_summary
GROUP BY search_keyword
ORDER BY search_cnt DESC
```

[↑ 목차](#목차)

### Q27. Hypothesis 12 Food Detail Duration

가설 12: 음식 상세 화면 체류 시간 구간별 결제 전환율

```sql
WITH base AS (
  SELECT
    event_timestamp,
    event_name,
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'session_id') AS session_id,
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'firebase_screen') AS firebase_screen
  FROM advanced.app_logs
  WHERE event_name IN ('screen_view', 'click_payment')
), with_lead AS (
  SELECT
    session_id,
    event_timestamp,
    firebase_screen,
    LEAD(event_timestamp) OVER(PARTITION BY session_id ORDER BY event_timestamp) AS next_event_ts
  FROM base
), food_detail_views AS (
  SELECT
    session_id,
    event_timestamp AS food_detail_ts,
    next_event_ts
  FROM with_lead
  WHERE firebase_screen = 'food_detail'
    AND next_event_ts IS NOT NULL
), view_summary AS (
  SELECT
    f.session_id,
    # 음식 상세 화면 진입 후 다음 이벤트까지의 시간을 체류 시간으로 정의
    TIMESTAMP_DIFF(TIMESTAMP_MICROS(f.next_event_ts), TIMESTAMP_MICROS(f.food_detail_ts), SECOND) AS food_detail_seconds,
    MAX(IF(b.event_name = 'click_payment', 1, 0)) AS has_payment
  FROM food_detail_views AS f
  LEFT JOIN base AS b
    ON f.session_id = b.session_id
    AND b.event_name = 'click_payment'
  GROUP BY f.session_id, food_detail_seconds
), time_segment AS (
  SELECT
    CASE
      WHEN food_detail_seconds < 10 THEN '0~10초'
      WHEN food_detail_seconds < 30 THEN '10~30초'
      WHEN food_detail_seconds < 60 THEN '30~60초'
      WHEN food_detail_seconds < 120 THEN '1~2분'
      ELSE '2분 이상'
    END AS time_segment,
    CASE
      WHEN food_detail_seconds < 10 THEN 1
      WHEN food_detail_seconds < 30 THEN 2
      WHEN food_detail_seconds < 60 THEN 3
      WHEN food_detail_seconds < 120 THEN 4
      ELSE 5
    END AS segment_order,
    has_payment
  FROM view_summary
)

SELECT
  time_segment,
  COUNT(*) AS total_cnt,
  SUM(has_payment) AS payment_cnt,
  ROUND(SUM(has_payment) / COUNT(*), 2) AS conversion_rate
FROM time_segment
GROUP BY time_segment, segment_order
ORDER BY segment_order
```

[↑ 목차](#목차)

### Q28. Hypothesis 15 Banner Click

가설 15: 배너 클릭 여부에 따른 세션 결제 전환율

```sql
WITH base AS (
  SELECT
    event_name,
    (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'session_id') AS session_id
  FROM advanced.app_logs
), all_sessions AS (
  SELECT DISTINCT
    session_id
  FROM base
  WHERE session_id IS NOT NULL
), session_summary AS (
  SELECT
    s.session_id,
    MAX(CASE WHEN b.event_name = 'click_banner' THEN 1 ELSE 0 END) AS has_banner_click,
    MAX(CASE WHEN b.event_name = 'click_payment' THEN 1 ELSE 0 END) AS has_payment
  FROM all_sessions AS s
  LEFT JOIN base AS b
    ON s.session_id = b.session_id
  GROUP BY s.session_id
)

SELECT
  has_banner_click,
  COUNT(*) AS session_cnt,
  SUM(has_payment) AS payment_cnt,
  ROUND(SUM(has_payment) / COUNT(*), 2) AS conversion_rate
FROM session_summary
GROUP BY has_banner_click
ORDER BY has_banner_click
```

[↑ 목차](#목차)
