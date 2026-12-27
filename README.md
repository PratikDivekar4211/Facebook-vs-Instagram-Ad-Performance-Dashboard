# 📊 Meta Ad Performance Dashboard (Power BI)

An interactive, multi-page **Power BI dashboard** that analyzes **Facebook and Instagram** ad campaign performance in one place, covering reach, engagement, conversions, audience, geography, and time trends.

![Instagram Dashboard](images/instagram_dashboard.png)
![Facebook Dashboard](images/facebook_dashboard.png)

---

## 🎯 Business Problem

Marketing teams often review Facebook and Instagram in separate reports, which makes it hard to answer:

- Which platform is better for **reach**, and which is better for **conversions**?
- Which **ad formats** (Carousel, Image, Stories, Video) deserve more budget?
- Which **audiences, countries, and time windows** drive the most engagement?

This dashboard answers those questions through a single, filterable view.

---

## ✨ Key Features

- **Page navigation buttons** to switch between Facebook, Instagram, and a Calendar tooltip page
- **Dynamic measure selector** (DAX + `NAMEOF`): one set of visuals switches between Impressions, Clicks, Shares, Comments, Purchases, and Engagements
- **Slicers** for Campaign Name and Target Interests
- **12 KPI cards**: Impressions, Clicks, Shares, Comments, Purchases, Engagements, CTR, Engagement Rate, Conversion Rate, Purchase Rate, Total Budget, Avg. Budget per Campaign
- **Audience analysis**: by gender and age
- **Geographic analysis**: by country (map)
- **Time analysis**: weekly trend (stacked by ad type), hourly trend, and a calendar-based monthly view
- **Ad-type performance matrix** with conditional formatting (IMPR, CLKS, CTR, ER, PR, CR)

---

## 📈 Key Results

| Metric | Instagram | Facebook |
|---|---|---|
| Impressions | 123.8K | 216.0K |
| Clicks | 14.7K | 25.4K |
| Engagements | 16.8K | 29.3K |
| Comments | 1.5K | 2.6K |
| Shares | 682 | 1.3K |
| Purchases | 708 | 1.3K |
| CTR | 11.86% | 11.76% |
| Engagement Rate | 13.60% | 13.56% |
| Conversion Rate | 4.82% | 5.21% |
| Purchase Rate | 0.57% | 0.61% |
| Total Budget | $2.54M | $2.54M |
| Avg. Budget / Campaign | $50.7K | $50.7K |

---

## 💡 Insights

- **Instagram** has a slightly higher CTR and engagement rate, while **Facebook** converts better after the click (5.21% vs 4.82%) and has a higher purchase rate.
- **Purchase rate is low on both platforms (~0.6%)** compared with engagement (~13.5%), which suggests the drop-off happens between interest and purchase (offer or landing page), not at the ad level.
- **Ad formats:** Video and Stories lead on engagement/conversion rates on Facebook; Image and Carousel lead on CTR on Instagram. Format performance differs by platform, so creative strategy should be platform-specific.
- **Audience:** Activity is concentrated in the **18-30** age group and tapers with age. Female users contribute the largest share of engagement and clicks.
- **Timing:** Weekly and hourly trends show clear peak windows that can be used to schedule ads.

---

## 🗂️ Data Model

Star-schema style model with a custom Calendar dimension.

| Table | Description |
|---|---|
| `campaigns` | campaign_id, name, start_date, end_date, duration_days, total_budget |
| `ads` | ad_id, ad_platform, ad_type, campaign_id, target_age_group, target_gender, target_interests |
| `users` | user_id, user_age, user_gender, age_group, country, location, interests |
| `ad_events` | event_id, ad_id, user_id, timestamp, day_of_week, time_of_day, event_type (Impression, Click, Like, Share, Comment, Purchase) |
| `Calendar Table` | Date, Day Name, Day Number, Month, Week Day, Week Number |
| `Select Dynamic Measures` | Helper table (disconnected) powering the dynamic metric switch |

**Relationships:** `campaigns (1) → ads (*)`, `ads (1) → ad_events (*)`, `users (1) → ad_events (*)`, `Calendar Table (1) → ad_events (*)`

---

## 🧮 DAX Highlights

**Calendar table**
```DAX
Calendar Table = CALENDAR(MIN(ad_events[Event Date]), MAX(ad_events[Event Date]))
```

**Dynamic measure selector**
```DAX
Select Dynamic Measures = {
    ("Impressions", NAMEOF('ad_events'[Impressions]), 0),
    ("Clicks",      NAMEOF('ad_events'[Clicks]),      1),
    ("Shares",      NAMEOF('ad_events'[Shares]),      2),
    ("Comments",    NAMEOF('ad_events'[Comments]),    3),
    ("Purchases",   NAMEOF('ad_events'[Purchases]),   4),
    ("Engagements", NAMEOF('ad_events'[Engagements]), 5)
}
```

The selected value drives the visuals and titles through a field parameter, so no duplicate pages are needed for each metric.

---

## 🛠️ Tech Stack

- **Power BI Desktop**: data modeling, visuals, navigation
- **DAX**: measures, calculated tables, dynamic measure switching
- **Power Query**: data cleaning and transformation
- **CSV** source files: `ads.csv`, `campaigns.csv`, `users.csv`, `ad_events.csv`

---

## 📁 Repository Structure

```
├── Meta_Ad_Performance_Dashboard.pbix
├── data/
│   ├── ads.csv
│   ├── campaigns.csv
│   ├── users.csv
│   └── ad_events.csv
├── images/
│   ├── instagram_dashboard.png
│   └── facebook_dashboard.png
└── README.md
```

---

## ▶️ How to Use

1. Clone or download this repository.
2. Open `Meta_Ad_Performance_Dashboard.pbix` in **Power BI Desktop**.
3. If prompted, update the data source paths to the `data/` folder.
4. Use the navigation buttons to switch between Facebook and Instagram, and the slicers to filter by campaign and interest.

---

## 🚀 Future Improvements

- Add ROAS / CPC / CPA metrics with cost data per event
- Add period-over-period comparisons (week-on-week, month-on-month)
- Add a funnel visual (Impression → Click → Purchase)
- Publish to Power BI Service with scheduled refresh

---

## 👤 Author

**Pratik Divekar**
📍 Pune, India
🔗[GitHub](https://github.com/PratikDivekar4211)

⭐ If you found this project useful, consider giving it a star!
