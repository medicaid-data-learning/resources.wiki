Race and ethnicity data in TAF are often not as high quality as we would like. The problem generally begins at the point of collection, with many data fields such as self-reported race, ethnicity, preferred language, and English proficiency labeled as optional.

# Proposed Solutions to Impute Race 

* Bayesian Improved Surname Geocoding (BISG): Generates a predicted probability for each of six racial/ethnic categories for each person. Mathematica uses the Census Bureau’s 2010 decennial census and a census-tract tabulation from the 5-year ACS to impute the BISG and has tested the method on TAF using numerous enhancements such as limiting ACS data to the Medicaid population, regression analysis, adding first names, AIAN certification indicator, and calibration. They found that first names and AIAN certification offered the greatest improvements and modified the BISG to the Bayesian Improved First Name Surname Geocoding (BIFSG) with AIAN certification and calibration.

* Index of Dissimilarity: Compare the consistency of distribution of race/ethnicity variables on a month-to-month basis. Mathematica uses this method as one of their data quality checks.

* Leverage Panel or Longitudinal Data Structures: For comparisons that span across time and/or states, it may be helpful to use race records in other years/states to impute a missing value using a bene_id.