### # Creating Pipelines in Graylog:

1. Graylog WebUI > System (menu) > Pipelines<br/>

<img width="962" height="502" alt="image" src="https://github.com/user-attachments/assets/9d994951-8b88-4e1f-b73f-3a6b229d8aa9" /><br/>

<br/>

### (1) Manage rules -> (2) Manage pipelines<br/>

<img width="1916" height="351" alt="image" src="https://github.com/user-attachments/assets/480a02fd-9094-4cfa-89e8-212bcac75230" /><br/>

<br/>

2. Graylog WebUI > System (menu) > Pipelines > Manage rules > Create pipeline rule

<img width="1916" height="317" alt="image" src="https://github.com/user-attachments/assets/b1bc4011-0735-4483-b82a-9e593342c5fd" /><br/>

<img width="1917" height="790" alt="image" src="https://github.com/user-attachments/assets/078de132-3237-470a-abe9-8f16f9068030" /><br/>

<img width="1917" height="811" alt="image" src="https://github.com/user-attachments/assets/7897702d-5989-4406-9709-6bcdf75091f8" /><br/>

### # IPdata Data Adapter

**Rule source:**
```
rule "IPData IP Lookup"

when
    has_field("data_srcip")
    
then
    let geoinfo = lookup("ipdata", to_string($message.data_srcip));
    set_field("geo_ipdata_country_name", geoinfo["country_name"]);
    set_field("geo_ipdata_country_code", geoinfo["country_code"]);
    set_field("geo_ipdata_continent_name", geoinfo["continent_name"]);
    set_field("geo_ipdata_continent_code", geoinfo["continent_code"]);
    set_field("geo_ipdata_latitude", geoinfo["latitude"]);
    set_field("geo_ipdata_longitude", geoinfo["longitude"]);
    set_field("geo_ipdata_city", geoinfo["city"]);
    set_field("geo_ipdata_region", geoinfo["region"]);
    set_field("geo_ipdata_country_flag", geoinfo["emoji_flag"]);

    let asn = to_map(geoinfo["asn"]);
    set_field("geo_ipdata_asn_code", asn["asn"]);
    set_field("geo_ipdata_asn_name", asn["name"]);
    set_field("geo_ipdata_asn_route", asn["route"]);
    set_field("geo_ipdata_asn_type", asn["type"]);

    let threat = to_map(geoinfo["threat"]);
    set_field("intel_feed_ipdata_is_tor", threat["is_tor"]);
    set_field("intel_feed_ipdata_is_proxy", threat["is_proxy"]);
    set_field("intel_feed_ipdata_is_anonymous", threat["is_anonymous"]);
    set_field("intel_feed_ipdata_is_known_attacker", threat["is_known_attacker"]);
    set_field("intel_feed_ipdata_is_known_abuser", threat["is_known_abuser"]);
    set_field("intel_feed_ipdata_is_threat", threat["is_threat"]);

end
```
```
Create Rule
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
