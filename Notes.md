# Project Notes

01 Data understanding
The dataset is the UCI Student Performance data: 649 students from two Portuguese schools, with 33 columns covering parents' education levels, sex, age, address, health, absences and three grades (G1, G2, G3). G3 is the final grade out of 20 and is what I want to explain. I noticed some students had a G3 of 0 and wanted to understand why.

02 Cleaning
I removed the 15 students with G3 = 0. They all had zero absences and some had real G1 and G2 marks, so the zero likely means they missed the final exam rather than scored nothing. This took the data from 649 to 634 rows.

03 EDA
Using pandas, matplotlib and seaborn, I explored what separates higher and lower grades.
• Histogram: most final grades sit around 10-12 out of 20, and 15+ is rare.
• Boxplot: students who study more each week score higher on average.
• Past failures: students with more failures score clearly lower. This was the strongest pattern.
• Absences: a weak negative link with G3 (r ≈ -0.20).

04 Hypothesis testing
Charts show patterns, but tests check whether they are real or just chance. I used p < 0.05 as the cut-off.
• Question: 1 - is studytime associated with final grades  Test: ANOVA and Kruskal-wallis  Result: p =  1.09e-09 and 6.98e-10 Meaning: p is far below 0.05 in both tests → **reject H0**. Study time is significantly associated with final grade.
η² ≈ 0.07 is a **medium** effect: study time lines up with about 7% of the differences in grades. So it matters, but most of the variation comes from other things.

• Question: 2 - is absences associated with final grades Test: Pearson and Spearman Result: p = 6.54e-07  Meaning: p is far below 0.05 in both tests → **reject H0**. More absences go with lower grades.
But r ≈ -0.20 is a **small** effect. Squaring it (r² ≈ 0.04) shows absences line up with only about 4% of the differences in grades.
This is a good example of **significant ≠ important**: we are confident the link is real, but it is weak.

• Question: 3 - are previous failures associated with final grades Test: ANOVA and kruskal-wallis  Result: p =  1.98e-26 and 2.29e-25   Meaning:  reject H0
A significant result shows an association, not that one thing causes the other.
Students with more past failures score much lower, and this is the strongest result of the three.



05 SQL analysis
I repeated the cleaning and key EDA questions in SQL, using CTEs, window functions and JOINs.
• Best query:  is the CASE, how it works is that CASE` can also make groups out of a number. Here absences are split into bands, which makes the weak absences pattern easier to see than a scatter plot.
`MIN(absences)` is used in `ORDER BY` so the bands come out in order (otherwise they would be sorted alphabetical). Students with 0 absences averaged around 12.83 whereas more than 5 absences average around 11.85 and more than 11 average around 10+

Errors
All five notebooks ran without errors on Python 3.14.