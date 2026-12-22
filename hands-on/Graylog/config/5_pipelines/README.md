### # Creating Pipelines in Graylog:

1. Graylog WebUI > System (menu) > Pipelines<br/>

<img width="962" height="502" alt="image" src="https://github.com/user-attachments/assets/9d994951-8b88-4e1f-b73f-3a6b229d8aa9" /><br/>

<br/>

### (1) Manage rules -> (2) Manage pipelines<br/>

<img width="1916" height="351" alt="image" src="https://github.com/user-attachments/assets/480a02fd-9094-4cfa-89e8-212bcac75230" /><br/>

<br/>

2. Graylog WebUI > System (menu) > Pipelines > Manage rules > Create pipeline rule

<img width="1916" height="317" alt="image" src="https://github.com/user-attachments/assets/b1bc4011-0735-4483-b82a-9e593342c5fd" /><br/>

<img width="1917" height="790" alt="image" src="https://github.com/user-attachments/assets/078de132-3237-470a-abe9-8f16f9068030" /><br/>

<img width="1917" height="811" alt="image" src="https://github.com/user-attachments/assets/7897702d-5989-4406-9709-6bcdf75091f8" /><br/>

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
