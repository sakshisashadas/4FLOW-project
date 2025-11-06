# 4FLOW-project
Novalure Supply Chain Optimization using Cost &amp; CO₂ Multi-Criteria Decision Model
Project Overview

Novalure currently relies on SwiftHaven Logistics but faces high logistics costs, CO₂ emissions, and inconsistent delivery performance.
Using 1042 shipment records, carrier tariff data, and CO₂ emission data, this project builds a data-driven ranking and optimization model to recommend the best carrier for every route.

🎯 Objective
To evaluate and rank alternative logistics carriers based on:
✅ Lower transportation cost
✅ Lower CO₂ emissions (g/tkm)
✅ Feasible transport mode (weight limits, FTL/LTL, E-Truck ≤ 450 km)
✅ Coverage of all Novalure routes

📊 Data Sources
Dataset / Sheet	Description
novalure_shipments	1042 shipment records including origin, destination, mode, weight, cost, distance, and SwiftHaven CO₂.
carrier_tariffs	Tariff matrix per carrier with weight bands, FTL flat rates, and origin location IDs.
co2_master_data	CO₂ intensity by transport mode (g/tkm), payload capacity, and volume capacity.

🧠 Methodology (Scoring Logic)

For each shipment and carrier:
Calculate transport cost from tariff matching (weight band or FTL rate).
Lower score = better carrier. (Weights vary by scenario: cost-first, green-first, hybrid.)

🚀 Key Outcomes

✔ Identifies the best carrier per route based on cost + CO₂ ranking
✔ Compares every result against current SwiftHaven performance
✔ Provides 3 business-ready optimization scenarios
✔ Enables visualization of logistics network using NetworkX/Plotly
