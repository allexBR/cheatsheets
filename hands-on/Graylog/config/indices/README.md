### # Setting up a new Index:

1. Graylog WebUI > System (menu) > Indices > Create index set > Close Index Set Templates screen<br/>

<img width="962" height="782" alt="image" src="https://github.com/user-attachments/assets/320f5f8e-7b48-49ee-8a88-d282fdce814f" /><br/>

<img width="1917" height="802" alt="image" src="https://github.com/user-attachments/assets/6c0b8349-7a19-4d54-8152-a81979e3fbe3" /><br/>

<img width="1917" height="927" alt="image" src="https://github.com/user-attachments/assets/e0ab909e-cadd-4106-9381-bde9294665d1" /><br/>

• Title: Wazuh Events
• Description: This index stores events created by and related to the Wazuh.
• Index prefix: wazuh-alerts
• Index Shards: 4
• Index Replicas: 0
• Field type refresh interval: 5 seconds

Rotation & Retention > Select: Legacy (Deprecated)
• Rotation strategy: Index Size
• Max index size: 10737418240 bytes (10.0GiB)
• Index retention strategy: Delete
• Max number of indices: 10
• Index field type profile: Not set
