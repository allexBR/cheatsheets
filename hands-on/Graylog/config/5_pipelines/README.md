### # Creating Pipelines in Graylog:

Graylog WebUI > System (menu) > Pipelines<br/>

<img width="962" height="505" alt="image" src="https://github.com/user-attachments/assets/bf76cf37-70b1-475e-b400-13fc90f9f273" /><br/>

<br/>

### (1) Create Data Adapter -> (2) Create Cache -> (3) Create Lookup Table<br/>

<img width="1181" height="382" alt="image" src="https://github.com/user-attachments/assets/b1cbda64-47a6-4a41-88ac-d238540b2b78" /><br/>

<br/>

Graylog WebUI > System (menu) > Lookup Tables > Data Adapters > Create data adapter

### # IPdata Data Adapter

```
• Data Adapter Type: HTTP JSONPath
```
```
• Title: IPdata
• Description: 
• Name: ipdata-api
• Lookup URL: https://api.ipdata.co/${key}?api-key=<IPDATA_API_KEY>
• Single value JSONPath: $.country_name
• Multi value JSONPath: $
```

### # IPdata Cache

```
• Cache Type: Node-local, in-memory cache
```
```
• Title: IPdata Cache
• Description: 
• Name: ipdata-api-cache
• Maximum entries: 1000
• Expire after access: 24 hours
```
