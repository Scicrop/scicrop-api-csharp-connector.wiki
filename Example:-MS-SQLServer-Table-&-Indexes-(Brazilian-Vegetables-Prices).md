This SQL example is used when you need to collect *Brazilian Vegetables Prices* data from AgroAPI.io and wants to store the collected data to your MS SQLServer database:

```sql

CREATE TABLE SCICROP_BRVEGPRICES_T(
  ID BIGINT IDENTITY(1,1) PRIMARY KEY,
  ProvIbge INT NOT NULL,  
  VegPrice DECIMAL(10,5) NOT NULL,
  PriceDate DATE NOT NULL,
  TimeInsert DATETIME DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX VegPrice_collect_idx ON SCICROP_BRVEGPRICES_T (PriceDate);  
CREATE UNIQUE INDEX VegPrice_unique_idx ON SCICROP_FREIGHT_T (CitySrcIbge, CityDestIbge, CollectDate, FreightPrice, CropName);
```