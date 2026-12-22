# DAX Measures

The main measures behind the report, each with a short explanation.

## High Life Satisfaction (%)

Home page KPI: share of Canadians reporting high life satisfaction (8–10 out of 10) in the latest available quarter.

```dax
High Life Satisfaction (%) =
VAR LatestDate =
    CALCULATE(
        MAX(Dim_Date[Reference Date]),
        REMOVEFILTERS(Dim_Date)
    )
RETURN
    CALCULATE(
        MAX(LifeSatisfaction_High[Value]) / 100,
        Dim_Geography[Geography] = "Canada (excluding territories)",
        Dim_Date[Reference Date] = LatestDate
    )
```

Finds the latest reporting date while ignoring any date filters, then returns the national value for that date. Always shows the most recent quarter.

## Life Satisfaction %

Feeds the trend chart: share of Canadians in each category (high, moderate, low) per quarter.

```dax
Life Satisfaction % =
VAR Geo =
    IF(
        HASONEVALUE(LifeSatisfaction_Percent[Geography]),
        VALUES(LifeSatisfaction_Percent[Geography]),
        "Canada (excluding territories)"
    )
RETURN
DIVIDE(
    CALCULATE(
        MAX(LifeSatisfaction_Percent[Value]),
        LifeSatisfaction_Percent[Gender Group] = "Total, all persons",
        LifeSatisfaction_Percent[Measurement Type] = "Percentage of persons",
        LifeSatisfaction_Percent[Geography] = Geo
    ),
    100
)
```

The source table has a row for every province, gender group and confidence bound. Without the filters, `MAX` picked the highest row and the three categories added up to more than 100%. Filtering to the total population and the point estimate fixed it. Shows Canada by default, or a single province when one is selected.

## Average Life Satisfaction

Home page KPI: average life satisfaction score (out of 10) for the latest quarter.

```dax
Average Life Satisfaction =
VAR LatestDate =
    CALCULATE(
        MAX(Dim_Date[Reference Date]),
        REMOVEFILTERS(Dim_Date)
    )
RETURN
    CALCULATE(
        MAX(LifeSatisfaction_Average[Value]),
        Dim_Geography[Geography] = "Canada (excluding territories)",
        Dim_Date[Reference Date] = LatestDate
    )
```

## Life Satisfaction Change (pp)

Home page KPI: year-over-year change in high life satisfaction, in percentage points.

```dax
Life Satisfaction Change (pp) =
VAR LatestDate =
    CALCULATE(
        MAX(Dim_Date[Reference Date]),
        REMOVEFILTERS(Dim_Date)
    )
VAR BaselineDate =
    DATE(2024, 4, 1)
VAR CurrentValue =
    CALCULATE(
        MAX(LifeSatisfaction_High[Value]),
        REMOVEFILTERS(Dim_Date),
        Dim_Geography[Geography] = "Canada (excluding territories)",
        Dim_Date[Reference Date] = LatestDate
    )
VAR BaselineValue =
    CALCULATE(
        MAX(LifeSatisfaction_High[Value]),
        REMOVEFILTERS(Dim_Date),
        Dim_Geography[Geography] = "Canada (excluding territories)",
        Dim_Date[Reference Date] = BaselineDate
    )
RETURN
    CurrentValue - BaselineValue
```

Compares the latest quarter (Q2 2025) with the same quarter a year earlier (Q2 2024). Using the same quarter avoids seasonal differences between survey periods.

### Display version

```dax
Life Satisfaction Change Display =
VAR ChangeValue = [Life Satisfaction Change (pp)]
RETURN
    IF(
        ChangeValue > 0,
        "+" & FORMAT(ChangeValue, "0.0") & " pp",
        FORMAT(ChangeValue, "0.0") & " pp"
    )
```

Rounds to one decimal, adds a "+" for increases and appends "pp", so the card reads "+5.7 pp".

## High Life Satisfaction by Province (%)

Feeds the provincial map.

```dax
High Life Satisfaction by Province (%) =
VAR LatestDate =
    CALCULATE(
        MAX(Dim_Date[Reference Date]),
        REMOVEFILTERS(Dim_Date)
    )
RETURN
    CALCULATE(
        MAX(LifeSatisfaction_High[Value]) / 100,
        REMOVEFILTERS(Dim_Date),
        Dim_Date[Reference Date] = LatestDate
    )
```

Unlike the national KPI, this has no fixed geography filter, so each province on the map shows its own value.

## PeriodLookup (calculated table)

```dax
PeriodLookup =
DATATABLE(
    "Period", STRING,
    "PeriodSort", INTEGER,
    {
        {"Q2 2022", 1},
        {"Q4 2022", 2},
        {"Q2 2023", 3},
        {"Q4 2023", 4},
        {"Q3 2024", 5},
        {"Q4 2024", 6}
    }
)
```

Gives each survey quarter a sort number so charts and slicers show them in time order, not alphabetical order.

## Global Ranking

```dax
Global Ranking =
FORMAT(
    MAX(GlobalPeaceIndex[Ranking]),
    "0"
)
    & " / 163"
```

Shows Canada's Global Peace Index position as "14 / 163" on the Good Governance page.
