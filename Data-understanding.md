# Data understanding

* **Gathering data**
    * _Outline data requirements_

        Sales data from period of 1 year.
        
        Data includes:
        * Products sales data at the level of check lines
        * Data about campaign dates
        * Data about product grouping, descriptions
    * _Verify data availability_

        We are currently acquiring the data from the company.
    * _Define selection criteria_

        Data that is accessible from the company's database. We will obtain 2 tables: one about product descriptions and types, second about purchases of registered clients over a period of time.

* **Describing data**
   
* **Exploring data**

* **Verifying data quality**
    
    The rows with missing data will be excluded. The products that do not have a corresponding field in the product description data will be either removed or the description will be filled manually. The data contains only complete purchases. This means that the rows with incorrect entries by the salesperson are excluded already in the database query. In case of problems with data obtained from 1 year, we will narrow time the period so that we would have sufficient amount of complete data. 


