### # Adding Threat Intelligence Plugins:

Graylog WebUI > System (menu) > Content Packs

<img width="962" height="487" alt="image" src="https://github.com/user-attachments/assets/405ba2cf-1cc8-4573-b286-c08697c5a083" /><br/>

<br/>

> [!NOTE]
> Install all available packages.<br/>

<br/>

<img width="1917" height="807" alt="image" src="https://github.com/user-attachments/assets/1829d322-432c-4bde-a8eb-29b6b58664b3" /><br/>

<br/>

### # Creating Lookup Tables in Graylog:

Graylog WebUI > System (menu) > Lookup Tables<br/>

<img width="967" height="492" alt="image" src="https://github.com/user-attachments/assets/d25f21a1-511c-4fa6-afb3-7c4839cd54cb" /><br/>


### Create Data Adapter -> Create Cache -> Create Lookup Table -> Create Pipeline (Manage Rule)<br/>

<img width="1181" height="382" alt="image" src="https://github.com/user-attachments/assets/b1cbda64-47a6-4a41-88ac-d238540b2b78" /><br/>

### ## IPdata Data Adapter ##

• Configure Adapter: HTTP JSONPath<br/>
• Title: IPdata<br/>
• Description: <br/>
• Name: ipdata-api<br/>
• Lookup URL: https://api.ipdata.co/${key}?api-key=<INSERT_IPDATA_API_KEY><br/>
• Single value JSONPath: $.country_name<br/>
• Multi value JSONPath: $<br/>

<br/>

### ## IPdata Cache ##

• Cache Type: Node-local, in-memory cache<br/>
• Title: IPdata Cache<br/>
• Description: <br/>
• Name: ipdata-api-cache<br/>
• Maximum entries: 1000<br/>
• Expire after access: 24 hours<br/>

<br/>

## IPdata Lookup Table ##

• Title: IPdata<br/>
• Description: Allows you to lookup the approximate location of any IP Address and also provide, aggregated Open Source threat intelligence data, etc.<br/>
• Name: ipdata<br/>







