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



