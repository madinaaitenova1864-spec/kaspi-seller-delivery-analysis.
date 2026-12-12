## 10. Public Sources and Evidence

1. **Kaspi.kz — 2025 Delivery Tariffs.** Official tariff schedule effective February 3, 2025. It shows that delivery charges depend on order value, weight, and destination.  
   https://guide.kaspi.kz/cdn/content/pay/Informatsiya-o-stoimosti-uslug-k-dogovoru-s-Kaspi-Magazinom-Kaspi-Dostavka.pdf

2. **Kaspi.kz — 2026 Delivery Tariffs.** Official tariff schedule effective January 1, 2026. It provides the tariff values used in this analysis.  
   https://guide.kaspi.kz/cdn/content/pay/product/documents/Magazin/stoimost-servisa-kaspi-dostavka-s-1-1-2026.pdf

3. **Kaspi.kz — Partner Delivery Guide.** Official explanation of delivery charges and the conditions under which sellers are charged.  
   https://guide.kaspi.kz/partner/ru/shop/delivery/shipping/q2288

4. **Kaspi.kz — Annual Report 2025 (Form 20-F).** Public company report providing business and logistics context.  
   https://www.sec.gov/Archives/edgar/data/1985487/000198548726000008/kspi-20251231.htm

## 11. Simulation and Reproducibility

The dataset was generated using Python and NumPy. It does not contain actual Kaspi transaction records.

- Random seed: 42.
- Number of simulated orders: 1,200.
- Order values: lognormal distribution, mean parameter 9.7 and sigma 0.75, clipped between 1,500 and 100,000 KZT.
- Order weights: lognormal distribution, mean parameter 1.5 and sigma 0.9, clipped between 0.2 and 40 kg.
- Gross margin rate: randomly generated between 15% and 35%.
- Seller IDs: 100 simulated sellers.
- Delivery types: City and Kazakhstan.
- Official 2025 and 2026 tariff schedules were applied to the simulated order value, weight, and delivery type.

The same hypothetical orders were evaluated under both tariff schedules. Therefore, the results represent a scenario comparison, not an actual year-over-year comparison of Kaspi seller performance.
