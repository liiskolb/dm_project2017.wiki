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
    
    Our data includes 1 year sales data of COOP Tartu shops (the full list of shops in this retail chain is given below). This data contains all the common fields pertaining to check data. The most relevant of those are: client ID, product name, broader category of a product, date and time of a transaction as well as whether product was on sale or not), the amount of items purchased. This information is sufficient to meet our data mining goals.

    <img src="https://github.com/liiskolb/dm_project2017/blob/master/shops.png" width="40%">
   
* **Exploring data**

    The data is described in the previous point. As usual for sales data it needs to be cleaned and there exists some inconsistencies due to the change of products over a year. However, the amount of data is sufficient and there are no signs of problems coming from cleaning the data.

* **Verifying data quality**
    
    The rows with missing data will be excluded. The products that do not have a corresponding field in the product description data will be either removed or the description will be filled manually. The data contains only complete purchases. This means that the rows with incorrect entries by the salesperson are excluded already in the database query. In case of problems with data obtained from 1 year, we will narrow time the period so that we would have sufficient amount of complete data. 


