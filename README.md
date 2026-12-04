# Analysing-Unicorn-Companies
Link to Workbook: https://www.datacamp.com/datalab/w/3e89e38a-77b9-42b3-9050-e3de7867d2d3/edit
# Using SQL to find out how many companies reached a valuation of over $1 billion across different industries between 2019 and 2021

![Hand with calculator](calculator.jpg)

Did you know that the average return from investing in stocks is [10% per year](https://www.nerdwallet.com/article/investing/average-stock-market-return) (not accounting for inflation)? But who wants to be average?! 

You have been asked to support an investment firm by analyzing trends in high-growth companies. They are interested in understanding which industries are producing the highest valuations and the rate at which new high-value companies are emerging. Providing them with this information gives them a competitive insight as to industry trends and how they should structure their portfolio looking forward.

You have been given access to their `unicorns` database, which contains the following tables:

## dates
| Column       | Description                                  |
|------------- |--------------------------------------------- |
| `company_id`   | A unique ID for the company.                 |
| `date_joined` | The date that the company became a unicorn.  |
| `year_founded` | The year that the company was founded.       |

## funding
| Column           | Description                                  |
|----------------- |--------------------------------------------- |
| `company_id`       | A unique ID for the company.                 |
| `valuation`        | Company value in US dollars.                 |
| `funding`          | The amount of funding raised in US dollars.  |
| `select_investors` | A list of key investors in the company.      |

## industries
| Column       | Description                                  |
|------------- |--------------------------------------------- |
| `company_id`   | A unique ID for the company.                 |
| `industry`     | The industry that the company operates in.   |

## companies
| Column       | Description                                       |
|------------- |-------------------------------------------------- |
| `company_id`   | A unique ID for the company.                      |
| `company`      | The name of the company.                          |
| `city`         | The city where the company is headquartered.      |
| `country`      | The country where the company is headquartered.   |
| `continent`    | The continent where the company is headquartered. |

Your task is to first identify the three best-performing industries based on the number of new unicorns created in 2019, 2020, and 2021 combined.

From those industries (1), you will need to find the number of unicorns within these industries (2), the year that they became a unicorn (3), and their average valuation, converted to billions of dollars and rounded to two decimal places (4).

With the above information you can then finish your query to return a table containing industry, year, num_unicorns, and average_valuation_billions. For readability, the firm have asked you to sort your results by year and number of unicorns, both in descending order.

Note: If you use multiple SQL cells then please ensure your final query containing the desired output is stored as a pandas DataFrame called df at the top of the cell so that your answer can be validated:
```
ITH top_industries AS
(
    SELECT i.industry, 
        COUNT(i.*)
    FROM industries i
    INNER JOIN dates d
        ON i.company_id = d.company_id
    WHERE EXTRACT(year FROM d.date_joined) in ('2019', '2020', '2021')
    GROUP BY industry
    ORDER BY count DESC
    LIMIT 3
),

yearly_rankings AS 
(
    SELECT COUNT(i.*) AS num_unicorns,
        i.industry,
        EXTRACT(year FROM d.date_joined) AS year,
        AVG(f.valuation) AS average_valuation
    FROM industries i
    INNER JOIN dates d
        ON i.company_id = d.company_id
    INNER JOIN funding f
        ON d.company_id = f.company_id
    GROUP BY industry, year
)

SELECT industry,
    year,
    num_unicorns,
    ROUND(AVG(average_valuation / 1000000000), 2) AS average_valuation_billions
FROM yearly_rankings
WHERE year IN ('2019', '2020', '2021')
    AND industry IN (SELECT industry
                    FROM top_industries)
GROUP BY industry, num_unicorns, year
ORDER BY year DESC, num_unicorns DESC
```
|industry|year|num_unicorns|average_valuation_billions|
|-|-|-|-|
0|Fintech|2021|138|2.75|
1|Internet software & services|2021|119|2.15|
2|E-commerce & direct-to-consumer|2021|47|2.47|
3|Internet software & services|2020|20|4.35|
4|E-commerce & direct-to-consumer|2020|16|4.00|
5|Fintech|2020|15|4.33|
6|Fintech|2019|20|6.80|
7|Internet software & services|2019|13|4.23|
8|E-commerce & direct-to-consumer|2019|12|2.58|
