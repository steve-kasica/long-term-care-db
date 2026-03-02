# Roundup Reproduction

This workflow is useful as a reproduction because it showcases workflows that require both stacking and packing tables. It includes lot of packs because the data was exported from a relational database, many of the packs are just translating internal codes to human readable values. It also contains quirk, using a left anti join to remove records that were mislabelled as unsubstantiated, which Roundup handles with ease. Enabling what would be novice database users to do exotic kinds of joins.

## Pre-roundup

_These steps follow processing done in Pandas in `mung-3-25-scrape.ipynb`._

1. Open `Oregonian Abuse records 5 years May 2016.xlsx` in Excel and remove the top three rows of metadata, leaving only the header row and data rows. Save this as `oregonian-abuse-records-2016.csv`.
2. Open `Copy of Oregonian Data Request Facility Abuse Records April 2016.xlsx` for each sheet `NF Complaints`, `ALF Complaints`, and `RCF Complaints` remove the blank second row and export as CSV with those respective names.
3. Open `52 mislabelled as unsubstantiated.xlsx` and add a header called `abuse_number`, export as `52-mislabelled-as-unsubstantiated.csv`.
4. Open `data/raw/OLRO Outcome Codes.xlsx` and remove the first three rows of metadata, leaving only the header row and data rows. Save this as `olro_outcome_codes.csv`.

## Roundup tasks

1. **Import tables**: `ns-complaints.csv`, `alf-complaints.csv`, and `rcf-complaints.csv`.
2. **Stack these tables together.** What's nice about Roundup is that you can skip the step of renaming `Abuse_CbcAbuse` to `CbcAbuse` in `nf_complaints` table.
3. **Name Stacked table**: Change the name to "ten_year_complaints".
4. Keep the following columns: `Abuse_Number`, `Facility ID`, `Incident Date`, `Fac Type`, `Investigation Results`, `FacilityInvestResultsAbuse`, `FacilityInvestResultsRule` by rearranging the columns and deleting the rest.
5. Import `52 mislabelled as unsubstantiated.csv`.
6. Create a pack operation between `52 mislabelled as unsubstantiated` and `ten_year_complaints` on `Abuse_Number`.
   1. Update the pack parameters to compute a left anti join to effectively remove the 52 records that were mislabelled as unsubstantiated.
7. Materialize the pack operation as a new table called `cleaned_complaints`.
8. Import `oregonian-abuse-records-2016.csv`.
9. Create a stack operation between `oregonian-abuse-records-2016` and `cleaned_complaints`.
10. Swap columns in `oregonian-abuse-records-2016`: Cbc Abuse Indicator and Action Notes, indices 11 and 16 (within table).
11. Delete columns in index 12-16, this includes columns `Outcome Notes`, `Severity`, `Civil Penality`, `Fine Assessed`, and `Action Notes`.
12. Add a new column in `oregonian-abuse-records-2016` called `source` and fill with "2".
13. Add a new column in `cleaned_complaints` called `source` and fill with "1".
14. Materialize the stack operation as a new table called `five_year_ready`.
15. Import `data/scraped/scraped_complaints_3_25.csv`.
16. Create a pack operation from `scraped_complaints_3_25` to `five_year_ready` on `Abuse_Number`.
    1. Update the pack parameters to compute a left outer join.
17. Rename it to `merged`.
18. Materialize `merged`.
19. Import `olro_outcome_codes.csv`.
20. Delete the `column3` column from an issue with importing the Excel file.
21. Create a pack operation from `olro_outcome_codes` to `merged`
    1. Join on `Outcome Code` and `Code` in `merged` and `olro_outcome_codes` respectively.
    2. Set params to output a LEFT OUTER JOIN
22. Rename this to `merged2`
23. Import `data/raw/APD_FacilityRecords.csv`
24. Remove columns that are not needed: `FACID`, `Facility Address`, `Other Services`, and `Owner`.
25. Create a pack operation from `MERGED2` and `APD_FacilityRecords` on `Facility ID`.
26. Output should be a LEFT OUTER JOIN.
27. Rename to `merged_com_fac`
28. Export the final file

Here's the final schema!

## Post-Roundup tasks

Aggregating and cleaning up data.

![alt text](image.png)
