This SQL example is used when you need to collect FREIGHT data from AgroAPI.io and wants to store the collected data to your MS SQLServer database:

```sql

CREATE TABLE SCICROP_FREIGHT_T(
  ID BIGINT IDENTITY(1,1) PRIMARY KEY,
  CitySrc VARCHAR(255) NOT NULL,
  ProvAcroSrc VARCHAR(255) NOT NULL, 
  CitySrcIbge BIGINT NOT NULL,  
  CityDst VARCHAR(255) NOT NULL,
  ProvAcroDst VARCHAR(255) NOT NULL,
  CityDestIbge BIGINT NOT NULL, 
  CollectDate DATE NOT NULL,
  CropName VARCHAR(255) NOT NULL,
  CropSrc VARCHAR(255) NOT NULL, 
  FreightPrice DECIMAL(10,5) NOT NULL,
  FreightDist DECIMAL(15,4) NOT NULL,
  TimeInsert DATETIME DEFAULT CURRENT_TIMESTAMP NOT NULL
);
CREATE INDEX freight_collect_idx ON SCICROP_FREIGHT_T (CollectDate);  
CREATE UNIQUE INDEX freight_unique_idx ON SCICROP_FREIGHT_T (CitySrcIbge, CityDestIbge, CollectDate, FreightPrice, CropName);
```
If you need to drop these elements:

```sql
DROP TABLE SCICROP_FREIGHT_T;
DROP INDEX SCICROP_FREIGHT_T.freight_collect_idx;
DROP INDEX SCICROP_FREIGHT_T.freight_unique_idx;
```