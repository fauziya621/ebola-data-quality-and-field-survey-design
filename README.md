> **Ebola data quality and field data collection: an analysis and a design study**

This project has two parts. First, I analysed public 2014-2016 West African Ebola outbreak data to see how counting rules change a headline statistic. Second, I designed and tested a mobile field-survey form based on problems I observed as a field data collector in Nigeria. All data in the design study is fictional. Replace every [bracket] before publishing.

##Part 1: Data analysis
Notebook: (https://colab.research.google.com/drive/1PC8Auj0kIaT5AeUV_mvi_0T1yM6oMbQS?usp=sharing)
Question. What share of reported Ebola cases ended in death in each country, and how reliable is that comparison?
Data. Weekly case counts for 2014-2016 from the Humanitarian Data Exchange: 17,585 rows with the columns Indicator, Country, Date and value. Each row is one indicator for one country on one date, and the values are cumulative totals.
Method. I filtered the indicators I needed, converted dates, took the final cumulative total per country, calculated deaths per 100 cases, left out countries with fewer than 10 cases, and plotted the results.
Results. My first attempt divided confirmed deaths by confirmed cases only. It gave Liberia 122.4 deaths per 100 cases, which is impossible, because the death count included deaths from cases that were not lab-confirmed. Using matching definitions (confirmed, probable and suspected) for both cases and deaths fixed it:
Country
Cases
Deaths
Deaths per 100 cases
Sierra Leone
14,122
3,955
28.0
Liberia
10,666
4,806
45.1
Guinea
3,810
2,536
66.6
Nigeria
22
8
36.4
Limitations. These are reported deaths among reported cases, not true fatality rates. Counting rules differ by country and category, reporting is delayed, and Nigeria's rate rests on only 22 cases. A series labelled "Liberia 2" (40 cases) is unexplained, so I left it out of the comparison.
Part 2: Design study
##Prototype: [Figma link]. Details: https://docs.google.com/spreadsheets/d/16gn7pk8rhBLCF2ROM9_0woaPNqD5EwicxrALZV8Riyc/edit?usp=sharing
Problem observed (anonymous). While working as a field data collector on an Ebola community knowledge survey in Nigeria in [month, year], I observed three things. Collectors retyped their own details before every interview while respondents waited. The interface did not distinguish live interviews from pre-filled drafts, so forms could be completed away from the interview site before the location was recorded (a pattern a supervisor confirmed). And local autosave worked well. These are design problems, not individual failings.
Versions.
• Version A (baseline) recreates those friction points in a generic form with fictional fields.
• Version B (redesign) adds a saved collector profile, a consent-first flow, automatic start time and location capture, a live-session indicator, and flags for unusual entries. It keeps the autosave.
Screenshots: after you upload the images to the images folder on GitHub, paste these two lines into the README as normal text (outside any code block) so they display as pictures:
![Version A flow](images/version_a.png)
![Version B flow](images/version_b.png)
Design decisions.
• Because collectors retyped their details on every entry, I saved the profile once.
• Because drafts could be completed away from the interview site, I record time and location when the interview starts.
• Because autosave worked well in the field, I kept it and made it visible.
Test method. A pilot test with 5 participants. Each completed three entries on both versions using the same fictional task card. The order was alternated (3 started with A, 2 with B). I timed each entry in seconds and recorded participants by ID only.
Results.

Mean per entry
Entry 1
Entry 3
Version A
134 s
146 s
127 s
Version B
98 s
105 s
93 s
Version B was about 27% faster per entry. All five participants were faster on B, including both who used it first. One participant could not see the age field clearly in B, so I plan to enlarge it. One described B as feeling more modern. Raw data: data/usability_results.csv.
Limitations. Small sample and one task card. B's times assume a collector profile that was already saved (the one-time setup was not timed), while A required collector details on every entry, so part of the difference comes from removing repeated typing by design. B changes several features at once, so the effect cannot be attributed to one of them. The test measured speed only, not the integrity checks. Difficulty ratings are not reported because the rating scale was not applied consistently.
How the parts connect
Field experience, then data quality, then design. The counting problem in Part 1 shows how easily a quiet choice changes a conclusion, and Part 2 asks how better tools could prevent such problems at the point where data is collected.
What I learned and next steps
• Numerators and denominators must cover the same group, and checking whether a number is possible is a basic quality test.
• A prototype test can show speed differences but cannot show whether the integrity checks improve data validity.
• Next: enlarge the age field, run a larger test with data collectors, test the supervisor flags, and rebuild Version B as a working HTML/CSS prototype.
Files and links
• Notebook: (https://colab.research.google.com/drive/1PC8Auj0kIaT5AeUV_mvi_0T1yM6oMbQS?usp=sharing)
• Design study: https://docs.google.com/spreadsheets/d/16gn7pk8rhBLCF2ROM9_0woaPNqD5EwicxrALZV8Riyc/edit?usp=sharing
• Figma prototype: [link]
• Data: data/usability_results.csv
• Images: images/
Ethics note
The analysis uses public data only. The design study uses fictional data only, and testers are recorded by ID. Observations from the field are anonymized, and no organization, respondent or location is named.
