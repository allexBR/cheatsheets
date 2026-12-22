### # Configuring Wazuh log ingestion for Graylog:

1. Graylog WebUI > Login > System (menu) > Inputs<br/>

<img width="962" height="412" alt="image" src="https://github.com/user-attachments/assets/7023f993-92ef-4f15-af8f-adb881aa84b0" /><br/>

2. Start a new input by selecting: Raw/Plaintext TCP and click Launch new input button<br/>

<img width="1047" height="772" alt="image" src="https://github.com/user-attachments/assets/2dfcff67-aa02-4e09-8f67-de7d6e565814" /><br/>

<br/>

<br/>

> [!NOTE]
> There's no need to change the default settings!<br/>
> Give it the title: 'Wazuh Events via Fluent Bit' and click Launch input button. The Graylog will now accept TCP messages on port 5555.<br/>

<img width="1620" height="1027" alt="image" src="https://github.com/user-attachments/assets/004b46d6-a91c-40d8-8fe4-5396a818fd0c" /><br/>

<br/>

3. Graylog WebUI > Login> System (menu) > Inputs > Click on 'More' buttom > select 'Add static field'

<br/>

<img width="1917" height="802" alt="image" src="https://github.com/user-attachments/assets/86c17200-ffc0-4f9d-80b7-00e18028baf8" /><br/>


• Field name: log_type<br/>
• Field value: wazuh
<br/>

<img width="752" height="450" alt="image" src="https://github.com/user-attachments/assets/3daba352-a260-4fd8-ab1a-c45030650a12" />

<br/>

# Wazuh server (configuration)
<br/>

### # Install Fluent Bit in Wazuh Manager:

<br/>

<br/>

> [!NOTE]
> Fluent Bit reads the alerts.json file and sends its entries to Graylog.<br/>

```
curl https://raw.githubusercontent.com/fluent/fluent-bit/master/install.sh | sh
```
<br/>

### # Edit the file /etc/fluent-bit/fluent-bit.conf to collect the alerts.json file and send it to Graylog:
```
mv /etc/fluent-bit/fluent-bit.conf /etc/fluent-bit/fluent-bit.conf.bak
```
```
nano /etc/fluent-bit/fluent-bit.conf
```
```
[SERVICE]
    flush        5
    daemon       Off
    log_level    info
    parsers_file parsers.conf
    plugins_file plugins.conf
    http_server  Off
    http_listen  0.0.0.0
    http_port    2020
    storage.metrics on
    storage.path /var/log/flb-storage/
    storage.sync normal
    storage.checksum off
    storage.backlog.mem_limit 5M
    Log_File /var/log/td-agent-bit.log

[INPUT]
    name  tail
    path  /var/ossec/logs/alerts/alerts.json
    tag wazuh
    parser  json
    Buffer_Max_Size 5MB
    Buffer_Chunk_Size 400k
    storage.type      filesystem
    Mem_Buf_Limit     512MB

#[FILTER]
#    Name    grep
#    Match   wazuh
#    Exclude data['integration'] ^(yeti|opencti|misp)$

[OUTPUT]
    Name  tcp
    Host  <GRAYLOG_SERVER_IP>
    Port  5555
    net.keepalive off
    Match wazuh
    Format  json_lines
    json_date_key true

#[OUTPUT]
#    Name stdout
#    Match wazuh
#    Format json_lines

```
<br/>

<br/>

```
systemctl enable fluent-bit
```
```
systemctl start fluent-bit
```
<br/>
```
tail -f /var/log/td-agent-bit.log
```
