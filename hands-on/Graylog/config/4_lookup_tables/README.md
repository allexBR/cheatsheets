### # Configuring Wazuh log ingestion for Graylog:

1. Graylog WebUI > Login > System (menu) > Inputs<br/>



2. Start a new input by selecting: Raw/Plaintext TCP and click Launch new input button<br/>



<br/>

<br/>

> [!NOTE]
> There's no need to change the default settings!<br/>
> Give it the title: 'Wazuh Events via Fluent Bit' and click Launch input button. The Graylog will now accept TCP messages on port 5555.<br/>



<br/>

3. Graylog WebUI > Login> System (menu) > Inputs > Click on 'More' buttom > select 'Add static field'

<br/>




• Field name: log_type<br/>
• Field value: wazuh
<br/>



