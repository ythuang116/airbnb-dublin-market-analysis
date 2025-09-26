# 🏠 Airbnb Dublin Market Analysis

This project is based on a real **take-home assignment** used in Airbnb’s data science recruitment process.  
The goal is to analyze guest demand and host supply in Dublin, identify mismatches, and provide actionable recommendations for the city manager to boost bookings.  

*Note: This project is inspired by the [Market Analysis in Dublin](https://platform.stratascratch.com/data-projects/market-analysis-dublin) take-home assignment available on StrataScratch*
---

## 📌 Problem Statement
A new city manager for Airbnb Dublin wants to understand:
1. **What guests are searching for** in Dublin (demand side).  
2. **Which inquiries hosts tend to accept** (supply side).  
3. **Where the gaps are** between demand and supply, and how to address them.  

---

## 🔍 Approach
1. **Data Cleaning & EDA**  
   - Checked missing values
   - Exploded multi-valued fields (room types).  

2. **Demand Analysis (searches.tsv)**  
   - Distribution of trip length, group size, and lead time.  
   - Search patterns by weekday check-in.  
   - Top origin countries and filter usage.  

3. **Supply Analysis (contacts.tsv)**  
   - Inquiry → reply → acceptance → booking funnel.  
   - Acceptance rates by guest count, trip length, lead time, room type, and origin.  

4. **Demand vs Supply Matching**  
   - Identified mismatches between what guests want and what hosts accept.  
   - Highlighted acceptance bottlenecks.  

---

## 📊 Overall Key Findings

### Search Behavior
- 33% search sessions lack check-in/out dates, indicating users are in the early exploratory phase 
- Price/room filters underused (55-60% missing), indicating broad browsing, and when used, min price often set to 0 
- Neighborhood filter rare (5%) is not key for demand analysis

### Matching
![Inquiry Funnel](funnel.png)
- While 92% of inquiries receive a reply, only 50% are accepted and ~60% of those convert into bookings.

---

## 🚀 Insights & Recommendations

| Key Area | Insight | Recommendation |
|----------|---------|----------------|
| **Room Type Gap** | Demand often mixes Entire home/apt (74% of filtered searches) and Private room (50%), but Shared rooms are underrepresented (7% distribution) with lowest acceptance (35.5% vs. ~42% for others), indicating undersupply for budget options. | Recruit more shared room hosts via incentives to boost acceptance. |
| **Price Sensitivity Gap** | Mid-range (€51-150) dominates demand (48%) with ~42-43% acceptance, but budget (<€50: 6%) faces lower rates (38%)| Offer onboarding perks for budget listings to align with price-sensitive searches|
| **Lead Time and Timing Gap** | Short/weekend trips (60% 1-4 nights, Fri/Sat check-ins 47%) dominate demand, but hosts prefer planned leads (15-30 days: 52% acceptance) over short ones (2-3 days: 41%)| Train hosts on instant booking flexibility. |

---

✍️ *Author: Yaoting Huang*  
🔗 *Portfolio Project — Airbnb Dublin Market Analysis*  
