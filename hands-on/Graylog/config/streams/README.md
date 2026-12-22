### # Setting up a new Stream:

1. Graylog WebUI > Streams (menu) > Create stream<br/>

• Title: Wazuh Alerts<br/>
• Description: Contains all Wazuh events that are forwarded via Fluent Bit<br/>
• Index set: Wazuh Events<br/>
• Select: Remove matches from ‘Default Stream’<br/>

<br/>

2. Graylog WebUI > Streams (menu) > Select 'Wazuh Alerts' box > Click on 'More' buttom > Select Quick Add Rule option<br/>

• Field: log_type<br/>
• Type: match exactly<br/>
• Value: wazuh<br/>
