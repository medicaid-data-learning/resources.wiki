**Risks to Longitudinal Analysis**

**Data Availability:** Depending on how far back you go, data availability may vary and you may be using
three different forms of data. Depending on your time series, you might be using TAF or MAX. The first
full year of data for TMSIS was 2016. This mixing and matching of data is a major consideration. MAX-T
files have some special considerations and may require perusing the user guide.

**Changes to Beneficiary Information:** Tracking people over time is a major issue. For MAX data, the
within state process was that algorithms would look through MSIS ID and other identifying variables to
locate exact changes. If there was a match, the algorithm would link MAX to MSIS ID, but if there was no
match, the algorithm would search other variables such as Social Security, date of birth, etc. Consider
that major changes in a state system could create issues with renumeration, which will affect eligibility
group data. The process is similar for TAF data. However, some changes include fixing an assignment
issue in the T-MSIS Link Key (TLK) in 2021 (which affects data spanning from 2019-2020 in about 14
states). The causes of these false positives were state reassignment and renumeration. This fix was
implemented in 2022 and the second fix is planned for 2023.

**Program Changes:** Program changes include Medicaid expansion, the shift to managed care, PHE
enrollment, economic changes, simplification of applications, expansion of behavioral health benefits, and
others. Due to the PHE, we have seen a decline in service utilization and other changes in data.
Data Quality: To address data quality issues, MAX validation reports were released. In the federal
system, CMS aims to work with states to fix data at the point of submission versus changing it. CMS will
want to work with states to submit data as close to the truth as possible and share assessments on data 
quality. While this process is slower, CMS is optimistic that the shift from MAX to TAF data sees a large
shift from highly variable data quality to more consistent data quality.

**Content Changes:** Some content changes may present difficulties in linking across MAX and TAF data.
For example, some data elements on MAX do not have a perfect TAF analog. Eligibility group is one
example. TMSIS contains over 1,000 additional data elements. A crosswalk and other resources are
available.

**Other Issues:** Given that the nature of conducting longitudinal research is more complex, it can be
expensive when it takes a long time to get data. Longitudinal research also sees attrition issues.
The Key to Using MAX and TAF in Longitudinal Studies: Communicate uncertainty as clearly as
possible. Researchers should show their research process and describe any uncertainty as transparently
as possible. To grapple with policy, researchers must realistically discuss what readers can do with the
results and how actionable they might be.

**Resource Highlight:** [: Making Medicaid Data More Accessible Through Common Data Models and FHIR APIs – ASPE](https://aspe.hhs.gov/making-medicaid-data-more-accessible-through-common-data-models-fhir-apis)