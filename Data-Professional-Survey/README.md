# Data Professional Survey Dashboard (Power BI)

## About this project
It's a Power BI dashboard built from a survey of 630 data professionals. It looks at what they earn, where they're from, which programming languages they use, how happy they are at work, 
and how many switched into data from another career.

## What I wanted to find out
- Who works in data, and where are they from?
- What do they earn?
- How happy are they at work?
- How many people switched into data from another career?

## What I did

**Power Query**
- Removed columns that were empty or not useful
- Cleaned up job titles and other messy text answers
- Cleaned the salary ranges so I could average them
- Fixed the programming language column. At first I grouped all the
  write-in answers as "Other", but I noticed a lot of people had
  typed SQL in different ways (SQL, Sql, sql), so I redid it to
  count them together.
  
**DAX**
Averages, Counts, Pay gap %, career switchers vs non career switchers and so on.

## What I found (MOST INTRIGUING YET PERPLEXING PART "THE INSIGHTS") ⋆｡°✩
- 59% of respondents switched into data from another career.
- Most people in the survey are from the United States.
- Python is the most popular language (420 of 630 people).
- 52 people wrote in SQL as their favourite language. It was sitting
  in "Other" until I cleaned it, which made me think a lot of people
  don't see SQL as a programming language
  *(I KNOW it's not a General Purpose lang but still it's the LANG OF DATA. )* ¯\_(ツ)_/¯
  
- Female respondents earn about 3% more than male respondents (According to the data received)
  *The -3.24% pay gap confused me at first. I learned that the gap uses male pay as the baseline(industry baseline), so a negative number means women
earn more than men in this data.* ( ˶°ㅁ°) !!

- Salary is the lowest-rated part of the job (4.27 out of 10),
  compared to work/life balance (5.86).


## Tools
Power BI, Power Query, DAX, Data Modeling
