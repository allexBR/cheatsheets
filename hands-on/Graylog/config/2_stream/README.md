### # Setting up a new Stream:

1. Graylog WebUI > Streams (menu) > Create stream<br/>

<img width="1915" height="547" alt="image" src="https://github.com/user-attachments/assets/ec31aa4f-5f8d-446e-8fc9-f55e43bd46cc" /><br/>

<img width="687" height="841" alt="image" src="https://github.com/user-attachments/assets/e7f0d269-d4b1-4df2-af40-4597f0f27446" /><br/>

<img width="687" height="840" alt="image" src="https://github.com/user-attachments/assets/86f7930b-ea09-424a-9bbe-b85a9787a380" /><br/>

• Title: Wazuh Alerts<br/>
• Description: Contains all Wazuh events that are forwarded via Fluent Bit<br/>
• Index set: Wazuh Events<br/>
• Select: Remove matches from ‘Default Stream’<br/>

<br/>

2. Graylog WebUI > Streams (menu) > Select 'Wazuh Alerts' box > Click on 'More' buttom > Select Quick Add Rule option<br/>

<img width="1916" height="912" alt="image" src="https://github.com/user-attachments/assets/7212bc27-5b6d-4a17-982d-85105720a3bb" /><br/>

<img width="1650" height="782" alt="image" src="https://github.com/user-attachments/assets/5de3a1d4-1e1e-45ac-8065-c4bc6b55488c" /><br/>

• Field: log_type<br/>
• Type: match exactly<br/>
• Value: wazuh<br/>
