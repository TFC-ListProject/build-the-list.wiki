## Database

The following will load census data in CSV format to the database:

```
truncate table census_uppper_chamber_results;
truncate table census_lower_chamber_results;

\copy census_upper_chamber_results FROM '{path/to/file.csv}' DELIMITER ',' CSV HEADER;
\copy census_lower_chamber_results FROM '{path/to/file.csv}' DELIMITER ',' CSV HEADER;
```