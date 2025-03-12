Oregon Health & Science University (OHSU) has developed an [open-source GitHub repository](https://github.com/chse-ohsu/taf.functions) for TAF data code sharing that can benefit a wide range of users by lowering barriers to entry and saving researchers time when completing common TAF research tasks. 

# Using Medicare Claims and Assessment + Medicaid TAF Data to Study Dual Eligibles  

**What Medicare data adds to use of Medicaid TAF data:​**
* Federal program, federal data – consistency/reliability across states​
* Medicare as primary payer means utilization captured​
* Continuous enrollment​
* Reliable measures of death as well as utilization outcomes

**Example 1: Outcomes of Medicaid Managed Care and Managed Long-Term Services and Supports (MLTSS)**
* Problem: Nonexistent/missing/unreliable utilization data in TAF for beneficiaries in MLTSS and to some extent in Comprehensive Managed Care​
* Solution: Measure hospital admission rates using Medicare claims for duals, even those in MLTSS

**Example 2: Transitions from Medicaid to Medicare at Age 65**
Approach: Link Medicaid-only beneficiaries just prior to age 65 with their Medicare + Medicaid data after age 65 to examine utilization trajectories using regression discontinuities

* Problem: Under Medicaid expansions, the marginal benefit of a transition to Medicare is unclear​
* Solution: Link Medicaid-only beneficiaries just prior to age 65 with their Medicare + Medicaid data after age 65 to examine utilization trajectories

**Example 3: Compare Spending for Duals Primarily Using Health Centers versus Other**
* Problem: Health Centers are thought to provide high-value care for low-income people generally, but it is unclear whether they do so for duals​
* Solution: Link Medicare and Medicaid data to compare utilization and spending for duals who use health centers versus going elsewhere for primary care.

**Example 4: Examining the Intersection of Medicare and Medicaid for Post-Acute Care​**
* Problem: Medicaid funds HCBS, but Medicare also funds home care. Does use of Medicaid HCBS affect use of Medicare post-acute care?​
* Solution: Link Medicare and Medicaid data to compare choices of Medicare-funded post-acute care (home-based versus SNF) by whether or not Medicaid HCBS is used.


# Identification of LTSS in TAF 

Ten percent of Medicaid enrollees use LTSS, and these services account for 34% of Medicaid spending. LTSS includes long-term nursing facility stays and home and community-based services (home-based services, case management services, adult daycare services, and home-delivered meal services). All state Medicaid agencies are required to cover and pay for eligible patients’ long-term nursing facility stays. However, home and community-based services are considered optional, leading to a large amount of state-level variation in providing this type of care. There are numerous ways to fund these services, either through 1915(c) or 1115 waivers, state plans, or a demonstration (through which the money follows the person). The number of funding mechanisms also creates state-level variation. Because of this variation, it can be difficult to identify LTSS claims in the TAF data.  

There are multiple approaches to identifying home- and community-based services in the TAF data. 
1. Use the procedure codes provided by CMS
2. Use the type of service codes or benefit-type codes
3. Use federally assigned service category codes