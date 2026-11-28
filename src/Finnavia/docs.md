###  ing_finavia_bronze (notebook)
Notebook ingests data from Finavia API, that contains XML of a flights (precise schema can be found at officail finavia portal) -> stores data as a delta table in dev.bronze.raw_finavia_data (xml is in raw format in column xml_payload)

Important to create databricks secret scope="finavia_scope" and key="finavia_api_key".

###  finavia_scd2_silver (notebook)
Notebook parses XML from dev.bronze.raw_finavia_data and incrementaly loads data into dev.silver.finavia_flights_history following SCD type 2 architecture
