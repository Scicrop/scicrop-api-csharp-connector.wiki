This SQL example is used when you need to collect *Brazilian Vegetables Prices* data from AgroAPI.io and wants to store the collected data to your MS SQLServer database:

```sql

CREATE TABLE SCICROP_BRVEGPRICES_T(
  ID BIGINT IDENTITY(1,1) PRIMARY KEY,
  ProvIbge INT NOT NULL,  
  VegName VARCHAR(255) NOT NULL,
  VegPrice DECIMAL(10,5) NOT NULL,
  PriceDate DATE NOT NULL,
  DataSrc VARCHAR(255) NOT NULL,
  TimeInsert DATETIME DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX vegprice_collect_idx ON SCICROP_BRVEGPRICES_T (PriceDate);  
CREATE UNIQUE INDEX vegprice_unique_idx ON SCICROP_BRVEGPRICES_T (VegName, PriceDate, ProvIbge);
```