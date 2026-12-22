### # Adding Threat Intelligence Plugins:

1. Graylog WebUI > System (menu) > Content Packs

<img width="962" height="487" alt="image" src="https://github.com/user-attachments/assets/405ba2cf-1cc8-4573-b286-c08697c5a083" /><br/>

<br/>

> [!NOTE]
> Install all available packages.<br/>

<br/>

<img width="1917" height="807" alt="image" src="https://github.com/user-attachments/assets/1829d322-432c-4bde-a8eb-29b6b58664b3" /><br/>

<br/>

---
<br/>

### # Creating Lookup Tables in Graylog:

1. Graylog WebUI > System (menu) > Lookup Tables<br/>

<img width="967" height="492" alt="image" src="https://github.com/user-attachments/assets/d25f21a1-511c-4fa6-afb3-7c4839cd54cb" /><br/>

<br/>

### (1) Create Data Adapter -> (2) Create Cache -> (3) Create Lookup Table<br/>

<img width="1181" height="382" alt="image" src="https://github.com/user-attachments/assets/b1cbda64-47a6-4a41-88ac-d238540b2b78" /><br/>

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

### # IPdata Lookup Table

```
• Title: IPdata
• Description: Allows you to lookup the approximate location of any IP Address and also provide, aggregated Open Source threat intelligence data, etc.
• Name: ipdata
```
<br/>

---

3. Graylog WebUI > System (menu) > Lookup Tables > Data Adapters > Create data adapter

### # Criminal IP Data Adapter

```
• Configure Adapter: HTTP JSONPath
```
```
• Title: Criminal-IP
• Description: 
• Name: criminalip-api
• Lookup URL: https://api.criminalip.io/v1/asset/ip/report?ip=${key}
• Single value JSONPath: $.score.inbound
• Multi value JSONPath: $
• HTTP Headers:
	Name		Value
	x-api-key	<CRIMINAL-IP_API_KEY>
```

### # Criminal IP Cache

```
• Cache Type: Node-local, in-memory cache
• Title: Criminal-IP Cache
• Description: 
• Name: criminalip-api-cache
• Maximum entries: 1000
• Expire after access: 24 hours
```

### # Criminal IP Lookup Table

```
• Title: Criminal-IP
• Description: Helps uncover exposed assets, detect malicious infrastructure, and reduce risk by integrating context-rich threat intelligence.
• Name: criminalip
```
<br/>

---

4. Graylog WebUI > System (menu) > Lookup Tables > Data Adapters > Create data adapter

### # AbuseIPDB Data Adapter

```
• Configure Adapter: HTTP JSONPath
```
```
• Title: AbuseIPDB
• Description: 
• Name: abuseipdb-api
• Lookup URL: https://api.abuseipdb.com/api/v2/check?ipAddress=${key}&maxAgeInDays=180
• Single value JSONPath: $.data.abuseConfidenceScore
• Multi value JSONPath: $.data
• HTTP Headers:
	Name            Value
	Key             <ABUSEIPDB_API_KEY>
    Accept          application/json
```

### # AbuseIPDB Cache

```
• Cache Type: Node-local, in-memory cache
• Title: AbuseIPDB Cache
• Description: 
• Name: abuseipdb-api-cache
• Maximum entries: 1000
• Expire after access: 24 hours
```

### # AbuseIPDB Lookup Table

```
• Title: AbuseIPDB
• Description: Checks and identify IP addresses that have been associated with malicious activity online.
• Name: abuseipdb
```
<br/>

---

5. Graylog WebUI > System (menu) > Lookup Tables > Data Adapters > Create data adapter

### # GreyNoise Data Adapter

```
• Configure Adapter: GreyNoise Quick IP Lookup
```
```
• Title: GreyNoise
• Description: 
• Name: greynoise-api
• API Token: <GREYNOISE_API_KEY>
```

### # GreyNoise Cache

```
• Cache Type: Node-local, in-memory cache
• Title: GreyNoise Cache
• Description: 
• Name: greynoise-api-cache
• Maximum entries: 1000
• Expire after access: 24 hours
```

### # GreyNoise Lookup Table

```
• Title: GreyNoise
• Description: Lookup indicators for the given key and returns the values for the IP Quick Context endpoint.
• Name: greynoise
```
