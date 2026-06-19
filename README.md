# E-Commerce PPC Ad Spend Optimization (ROAS & ACoS Framework)

## 📌 Project Overview
This project applies advanced SQL window logic and conditional processing to audit multi-channel Pay-Per-Click (PPC) advertising campaigns. It dynamically calculates critical performance marketing metrics—**Return on Ad Spend (ROAS)** and **Advertising Cost of Sales (ACoS)**—and categorizes marketing spend efficiency to protect seller margins.

## 🛠️ The Business Challenge (The Ad Spend Bleed)
E-commerce brands frequently lose thousands of dollars monthly by scaling keywords and automated targeting systems that generate high top-line clicks but zero bottom-line conversions. 

The client was struggling to pinpoint exactly which dynamic search campaigns were profitable versus which ones were actively "bleeding cash." Because their raw ad-networks reports lacked automated efficiency classification, auditing campaigns across hundreds of individual ASINs and SKUs required grueling manual extraction.

## 💡 The Technical Solution (Automated Ad Performance Evaluation)
I engineered an analytical query layer that takes daily advertising performance indicators (impressions, clicks, spend, and attributed 7-day sales units) and derives dynamic action tiers using conditional algorithms.

### The SQL Optimization Query:
```sql
SELECT 
    campaign_name,
    target_sku,
    clicks,
    ad_spend,
    attributed_sales,
    -- 1. Calculate Return on Ad Spend (ROAS)
    ROUND(attributed_sales / NULLIF(ad_spend, 0), 2) AS roas,
    -- 2. Calculate Advertising Cost of Sales (ACoS)
    ROUND((ad_spend / NULLIF(attributed_sales, 0)) * 100, 2) AS acos_percentage,
    -- 3. Dynamic Optimization Action Tiers
    CASE 
        WHEN ad_spend > 0 AND attributed_sales = 0 THEN '🔴 ALERT: Bleeding Cash (Pause Instantly)'
        WHEN (ad_spend / NULLIF(attributed_sales, 0)) * 100 > 45 THEN '🟡 WARNING: High ACoS (Optimize Bids)'
        WHEN ROUND(attributed_sales / NULLIF(ad_spend, 0), 2) >= 4.0 THEN '🟢 SCALE: Highly Profitable (Increase Budget)'
        ELSE '🔵 HOLD: Maintenance Baseline'
    END AS optimization_action
FROM raw_ppc_campaign_performance
WHERE clicks > 10 -- Filtering out non-statistical anomalies
ORDER BY ad_spend DESC;# ecommerce-ppc-ad-spend-optimization
Advanced SQL marketing analytics pipeline evaluating PPC campaign performance, computing ROAS/ACoS, and flagging unprofitable ad spend channels.
