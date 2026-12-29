# Airbnb India Market Analysis (Power BI)

An end-to-end analytics project on Airbnb-style bookings across 10 Indian cities: price trends, profitable locations and booking patterns.

## Dataset
- Synthetic booking-level dataset: ~200,000 rows, 25 columns, 12,000 listings, 10 cities, Jan 2024 - Dec 2025
- Generated with Python (see notebooks/generate_dataset.ipynb); seasonality, weekend pricing, superhost effect and cancellations are built in
- Dirty data was injected on purpose (duplicates, nulls, casing/space issues, price outliers) to practise cleaning

## Data Cleaning (Power Query)
- Removed 500 duplicate booking IDs
- Trimmed and cleaned text, standardised city names
- Replaced missing bathrooms and amenities with median values
- Kept review_score nulls (cancelled bookings have no review)
- Removed 40 invalid rows where price_per_night x nights + cleaning_fee did not match total_price

## Data Model
Star schema: Fact_Bookings, Dim_Listing, Dim_Date (DAX calendar). Active relationship on check-in date, inactive on booking date (USERELATIONSHIP).

## DAX Highlights
Revenue, ADR, Occupancy %, Cancellation Rate %, Revenue per Listing, Revenue YoY %, Superhost Price Premium %, Weekend Booking Share %, Profitability Score, Bookings by Booking Date

## Dashboard Pages
1. Market Overview
2. Price Trends
3. Profitable Locations
4. Booking Patterns
![Market Overview](screenshots/page1_market_overview.png)
![Price Trends](screenshots/page2_price_trends.png)
![Profitable Locations](screenshots/page3_profitable_locations.png)
![Booking Patterns](screenshots/page4_booking_patterns.png)


## Key Insights
- Revenue (completed bookings): Rs 2.03bn; Goa (Rs 407M) and Mumbai (Rs 391M) lead, followed by Bengaluru and Delhi
- Apartments bring 34% of revenue, villas 20%
- Panjim, Anjuna and Baga (Goa) earn the most per listing (about Rs 253K-261K)
- ADR peaks in December and May and is lowest in July
- Fri-Sun stays cost about 10% more (Rs 4,068 vs Rs 3,688 ADR)
- Price rises with size: 1 bedroom Rs 2.8K vs 5 bedrooms Rs 6.8K
- Superhosts charge about 6.9% more
- 46% of guests book 8-30 days ahead; average lead time is 25 days
- Fri, Sat and Sun get about 32% more check-ins than Mon-Thu
- Cancellation rate: Flexible policy 22% vs Strict 6.9% (overall 15%)

## Limitation
The dataset has about 12,000 listings for 200K bookings, so occupancy comes out low (5.6%) compared with real Airbnb markets. Rankings and patterns are still valid; absolute occupancy should not be compared with real-world figures.

## Tools
Python (pandas, numpy), Power BI (Power Query, DAX, data modelling), GitHub

## Author
Abinayaa J | LinkedIn: linkedin.com/in/abinaya-j-69549227b | GitHub: Abinaya12042005
