1. What is the problem you are solving?
Ride-hailing platforms and fleet operators lose both profit margin and active driver supply when upfront trip pricing relies on straight-line(Haversine) distance rather than actual road networks and traffic bottlenecks.

The Operational Pain Point: When a trip crosses a bridge,tunnel, one-way grid, or chronic congestion zone, the actual driviing distance and time far exceed straight-line estimates. Because upfrony fares fail to price in this "detour penalty" drivers earn drastically less per minute on conjested routes leading to high trip rejection rates, long rider wait times and lost platform commissions.

Core Business Question: Which high-volume pickup-to-dropoff corridors are chronically underpriced relative to actual driving time and road distance and how should pricing models be adjusted to protect driver earning and marketplace liquidity?

2. What tools did you use?
Google Colab and Python(pandas, numpy, requests, google.colab.userdata):
Mounted Google Drive in Google Colab to ingest ~200,000 raw historical trip records from the Kaggle Uber Fares dataset and filtered out corrupted records (negative fares, zero-passenger logs, and invalid GPS coordinates outside city bounds).

Engineered spatial grid clusters (round(2) latitude/longitude) to aggregate trips into the top 300 recurring origin-destination corridors, optimizing API call volume and staying within rate limits.

Secured API credentials using Google Colab Secrets (userdata.get('ORS_API_KEY')) - Keeping keys completely hidden from the notebook code and queried the authenticates OpenRouteServiceDirections API to enrich each corridor with true road driving distance(km) and baseline driving duration(minutes).

Exported the cleaned trip logs and API route summaries directly from Colab to CSV for downstream auditing.

• Microsoft Excel (XLOOKUP, Composite Keys, Audit Formulas):
	• Constructed unique composite route_id primary keys to establish relational integrity between trip logs and API route summaries.
	• Calculated a Detour Index (Actual Road Distance / Straight-Line Distance) to flag physical infrastructure bottlenecks (bridges, tunnels, one-way grids).
	• Built a zone-mapping lookup table using XLOOKUP to translate raw GPS clusters into recognizable commercial districts (e.g., Midtown Manhattan, JFK Airport, Lower Manhattan, Downtown Brooklyn).

  • SQL & Google BigQuery (Cloud Data Warehouse — Star Schema, CTEs, Window Functions, Views):
	• Built a cloud data warehouse (ride_hailing_dw) in Google BigQuery structured as a Star Schema, separating high-volume transactional trip logs (fact_trips) from spatial route attributes (dim_routes).
	• Wrote production-grade SQL queries utilizing Common Table Expressions (CTEs), multi-table INNER JOINs, SAFE_DIVIDE, CASE segmentation, and window functions (RANK() OVER (...)) to compute Revenue per Driving Minute, Revenue per Road Kilometer, Bottleneck Rankings, and Pricing Health Tiers (Underpriced Bottleneck, Balanced, High-Margin Corridor).
	• Materialized the final SQL logic into reusable SQL Views (vw_route_pricing_audit and vw_hourly_zone_margins) to serve clean, pre-aggregated metrics directly to Tableau.

• Tableau (4-Chart Executive Decision Dashboard):
	• Connected Tableau to the BigQuery analytical views to build a four-chart operations dashboard:
		1. Origin-Destination Corridor Map: Plots pickup-to-dropoff corridors colored by pricing_health (Red = Underpriced Bottleneck, Green = High-Margin) to pinpoint geographic chokepoints.
		2. Fare vs. Driving Duration Scatter Plot: Compares est_duration_mins against avg_fare_charged with a regression trendline—exposing routes sitting far below the line where drivers lose money in traffic.
		3. Detour Index by Zone Bar Chart: Ranks commercial zones by their average detour_index (Road Distance / Straight-Line Distance), visually proving how bridges, tunnels, and one-way grids inflate actual driving miles.  
  
