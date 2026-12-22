### # Configuring Wazuh log ingestion for Graylog:

1. Graylog WebUI > Login > System (menu) > Inputs<br/>

<img width="1265" height="922" alt="image" src="https://github.com/user-attachments/assets/6eee813d-092f-4efc-80cf-4d3a48e68fae" /><br/>

2. Start a new input by selecting: Raw/Plaintext TCP and click Launch new input buttom<br/>

<img width="1047" height="772" alt="image" src="https://github.com/user-attachments/assets/2dfcff67-aa02-4e09-8f67-de7d6e565814" /><br/>

<br/>

<br/>

<br/>

> [!NOTE]
> There's no need to change the default settings!<br/>
> Give it the title: 'Wazuh Events via Fluent Bit' and select Save. The Graylog will now accept TCP messages on port 5555.<br/>

<img width="1620" height="1027" alt="image" src="https://github.com/user-attachments/assets/004b46d6-a91c-40d8-8fe4-5396a818fd0c" /><br/>

<br/>

<img width="692" height="907" alt="image" src="https://github.com/user-attachments/assets/7cadd6df-864d-4d6c-bb17-ae2165ae41be" /><br/>

<br/>

3. Graylog WebUI > Login> System (menu) > Inputs > Click on 'More' buttom > select 'Add static field'

<br/>

<img width="1917" height="802" alt="image" src="https://github.com/user-attachments/assets/86c17200-ffc0-4f9d-80b7-00e18028baf8" /><br/>


• Field name: log_type<br/>
• Field value: wazuh
<br/>

<img width="752" height="450" alt="image" src="https://github.com/user-attachments/assets/3daba352-a260-4fd8-ab1a-c45030650a12" />









