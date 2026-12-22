### # Setting up a new Index:

1. Graylog WebUI > System (menu) > Indices > Create index set > Close Index Set Templates screen<br/>

<img width="962" height="782" alt="image" src="https://github.com/user-attachments/assets/320f5f8e-7b48-49ee-8a88-d282fdce814f" /><br/>

2. Graylog WebUI > System (menu) > Indices > Create index set<br/>

<img width="1917" height="802" alt="image" src="https://github.com/user-attachments/assets/6c0b8349-7a19-4d54-8152-a81979e3fbe3" /><br/>

4. Graylog WebUI > System (menu) > Indices > Create index set > Close Index Set Templates screen<br/>

<img width="1917" height="927" alt="image" src="https://github.com/user-attachments/assets/e0ab909e-cadd-4106-9381-bde9294665d1" /><br/>

<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/c51a2e7f-9a11-4be7-8689-444915470fb2" /><br/>

### # Create Index Set<br/>

• Title: Wazuh Events<br/>
• Description: This index stores events created by and related to the Wazuh.<br/>
• Index prefix: wazuh-alerts<br/>
• Index Shards: 4<br/>
• Index Replicas: 0<br/>
• Field type refresh interval: 5 seconds<br/>

<br/>

### # Rotation & Retention > Select: Legacy (Deprecated)<br/>

• Rotation strategy: Index Size<br/>
• Max index size: 10737418240 bytes (10.0GiB)<br/>
• Index retention strategy: Delete<br/>
• Max number of indices: 10<br/>
• Index field type profile: Not set<br/>

