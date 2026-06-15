# Top Countries Performance & Marketing Funnel Analysis (SQL)

## 📌 Project Overview
This project focuses on analyzing and unifying multi-channel B2C marketing metrics, specifically looking at user registration (account creation) and email campaign performance (messages sent, opened, and visited). 

The analysis is segmented by tracking dates, customer verification statuses, subscription preferences, and geographical locations (countries). To ensure the business can focus on its most valuable markets, the final data is automatically filtered to include only the **Top 10 countries** based on total account volume or campaign engagement.

## 🛠️ Key SQL Techniques Applied
* **Common Table Expressions (CTEs):** Used to isolate and structure modular logic for email metrics and account metrics separately before final aggregation.
* **Data Unification (`UNION ALL`):** Merged disconnected data streams into a single transactional dataset.
* **Advanced Aggregation:** Utilized conditional logic and multi-level `GROUP BY` clauses to cleanly sum metrics and eliminate null conflicts.
* **Window Functions (`DENSE_RANK`):** Implemented dynamic ranking algorithms to identify target market leaders regardless of shifting date ranges.
* **Geographical & Operational Filtering:** Filtered results dynamically based on mathematical ranks to streamline stakeholder reporting.

## 🗄️ Dataset Source & Environment
* **Platform:** Google BigQuery (Cloud SQL)
* **Environment Project ID:** `data-analytics-mate`

---

## 💻 SQL Source Code

```sql
WITH email_data AS (    
    /* — Email metrics calculation, joins, and aggregation */
    SELECT
        DATE_ADD(s.date, INTERVAL es.sent_date DAY) AS date_s,
        acc.send_interval,
        sp.country,
        acc.is_verified,
        acc.is_unsubscribed,
        COUNT(DISTINCT es.id_message) AS sent_msg,
        COUNT(DISTINCT eo.id_message) AS open_msg,
        COUNT(DISTINCT ev.id_message) AS visit_msg,
        0 AS account_cnt  
    FROM `data-analytics-mate.DA.email_sent` es
    JOIN `data-analytics-mate.DA.account_session` ac
        ON es.id_account = ac.account_id
    JOIN `data-analytics-mate.DA.session` s
        ON ac.ga_session_id = s.ga_session_id
    LEFT JOIN `data-analytics-mate.DA.email_open` eo
        ON es.id_message = eo.id_message
    LEFT JOIN `data-analytics-mate.DA.email_visit` ev
        ON es.id_message = ev.id_message
    LEFT JOIN `data-analytics-mate.DA.session_params` sp
        ON ac.ga_session_id = sp.ga_session_id
    LEFT JOIN `data-analytics-mate.DA.account` acc
        ON es.id_account = acc.id
    GROUP BY
        date_s, acc.send_interval, sp.country, acc.is_verified, acc.is_unsubscribed
),

account_data AS (    
    /* — Account metrics calculation */
    SELECT
        s.date AS date_s,
        acc.send_interval,
        sp.country,
        acc.is_verified,
        acc.is_unsubscribed,
        0 AS sent_msg,
        0 AS open_msg,
        0 AS visit_msg,
        COUNT(DISTINCT acc.id) AS account_cnt
    FROM `data-analytics-mate.DA.account` acc
    JOIN `data-analytics-mate.DA.account_session` acs
        ON acc.id = acs.account_id
    JOIN `data-analytics-mate.DA.session` s
        ON acs.ga_session_id = s.ga_session_id
    JOIN `data-analytics-mate.DA.session_params` sp
        ON acs.ga_session_id = sp.ga_session_id
    GROUP BY
        date_s, acc.send_interval, sp.country, acc.is_verified, acc.is_unsubscribed
),

/* — Unifying both datasets */
combined AS (
    SELECT * FROM email_data
    UNION ALL
    SELECT * FROM account_data
),

/* — Summary total aggregation */
combined_total AS (
    SELECT
        date_s,
        send_interval,
        country,
        is_verified,
        is_unsubscribed,
        SUM(account_cnt) AS account_cnt,
        SUM(sent_msg) AS sent_msg,
        SUM(open_msg) AS open_msg,
        SUM(visit_msg) AS visit_msg
    FROM combined
    GROUP BY
        date_s, send_interval, country, is_verified, is_unsubscribed
),

/* — Summarizing volumes per country for ranking purposes */
totals_per_country AS (
    SELECT
        country,
        SUM(account_cnt) AS total_country_account_cnt,
        SUM(sent_msg) AS total_country_sent_cnt
    FROM combined_total
    GROUP BY country
),

/* — Ranking countries utilizing DENSE_RANK() */
ranked AS (            
    SELECT
        c.*,
        t.total_country_account_cnt,
        t.total_country_sent_cnt,
        DENSE_RANK() OVER(ORDER BY t.total_country_account_cnt DESC) AS rank_total_country_account_cnt,
        DENSE_RANK() OVER(ORDER BY t.total_country_sent_cnt DESC) AS rank_total_country_sent_cnt
    FROM combined_total c
    LEFT JOIN totals_per_country t
        ON c.country = t.country
)

/* — Final filtering for Top 10 countries and sorting */
SELECT *
FROM ranked
WHERE rank_total_country_account_cnt <= 10 OR rank_total_country_sent_cnt <= 10
ORDER BY date_s, country;
