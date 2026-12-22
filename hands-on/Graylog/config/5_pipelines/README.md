### # Creating Pipelines in Graylog:

1. Graylog WebUI > System (menu) > Pipelines<br/>

<img width="962" height="502" alt="image" src="https://github.com/user-attachments/assets/9d994951-8b88-4e1f-b73f-3a6b229d8aa9" /><br/>

<br/>

### (1) Manage rules -> (2) Manage pipelines<br/>

<img width="1916" height="351" alt="image" src="https://github.com/user-attachments/assets/480a02fd-9094-4cfa-89e8-212bcac75230" /><br/>

<br/>

2. Graylog WebUI > System (menu) > Lookup Tables > Data Adapters > Create data adapter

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
