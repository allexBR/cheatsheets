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

### # IPdata Pipeline Manage Rule

**Rule source:**
```
rule "IPData Enrichment"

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
✅ Create rule
```
<br/>

---

### # GreyNoise Pipeline Manage Rule

**Rule source:**
```
rule "GreyNoise Enrichment"

when
    has_field("data_srcip")

then
    let feed = lookup(
        lookup_table: "greynoise",
        key: to_string($message.data_srcip)
    );

    set_field("intel_feed_greynoise_classification", feed["classification"]);
    set_field("intel_feed_greynoise_noise", feed["noise"]);
    set_field("intel_feed_greynoise_riot", feed["riot"]);

end
```
```
✅ Create rule
```
<br/>

---

### # AbuseIPDB Pipeline Manage Rule

**Rule source:**
```
rule "AbuseIPDB Enrichment"

when
    has_field("data_srcip")
    
then
    let feed = lookup("abuseipdb", to_string($message.data_srcip));

    set_field("intel_feed_abuseipdb_confidenceScore", feed["abuseConfidenceScore"]);
    //set_field("intel_feed_abuseipdb_countryCode", feed["countryCode"]);
    set_field("intel_feed_abuseipdb_usageType", feed["usageType"]);
    set_field("intel_feed_abuseipdb_domain", feed["domain"]);
    //set_field("intel_feed_abuseipdb_isp", feed["isp"]);
    //set_field("intel_feed_abuseipdb_isPublic", feed["isPublic"]);
    set_field("intel_feed_abuseipdb_isWhitelisted", feed["isWhitelisted"]);
    set_field("intel_feed_abuseipdb_isTor", feed["isTor"]);
    set_field("intel_feed_abuseipdb_totalReports", feed["totalReports"]);
    set_field("intel_feed_abuseipdb_lastReportedAt", feed["lastReportedAt"]);
    //set_field("intel_feed_abuseipdb_numDistinctUsers", feed["numDistinctUsers"]);
    
end
```
```
✅ Create rule
```
<br/>

---

### # Criminal-IP Pipeline Manage Rule

**Rule source:**
```
rule "Criminal-IP Enrichment"

when
    has_field("data_srcip")
    
then
    let feed = lookup(
        lookup_table: "criminalip",
        key: to_string($message.data_srcip)
    );

    let issues = to_map(feed["issues"]);
    let score = to_map(feed["score"]);

    set_field("intel_feed_criminalip_is_vpn", issues["is_vpn"]);
    set_field("intel_feed_criminalip_is_cloud", issues["is_cloud"]);
    set_field("intel_feed_criminalip_is_tor", issues["is_tor"]);
    set_field("intel_feed_criminalip_is_proxy", issues["is_proxy"]);
    set_field("intel_feed_criminalip_is_hosting", issues["is_hosting"]);
    set_field("intel_feed_criminalip_is_mobile", issues["is_mobile"]);
    set_field("intel_feed_criminalip_is_darkweb", issues["is_darkweb"]);
    set_field("intel_feed_criminalip_is_scanner", issues["is_scanner"]);
    set_field("intel_feed_criminalip_is_snort", issues["is_snort"]);

    set_field("intel_feed_criminalip_score_inbound", score["inbound"]);
    set_field("intel_feed_criminalip_score_outbound", score["outbound"]);

end
```
```
✅ Create rule
```
<br/>

---

### # OTX-IP Pipeline Manage Rule

**Rule source:**
```
rule "OTX IP Lookup"

when
    has_field("data_srcip")
    
then
    let feed = lookup(
        lookup_table: "otx-api-ip",
        key: to_string($message.data_srcip)
    );

    set_field("intel_feed_otx_accuracy_radius", feed["accuracy_radius"]);
    set_field("intel_feed_otx_false_positive", feed["false_positive"]);
    set_field("intel_feed_otx_flag_title", feed["flag_title"]);
    //set_field("intel_feed_otx_pulse_info", feed["pulse_info"]);
    set_field("intel_feed_otx_reputation", feed["reputation"]);
    set_field("intel_feed_otx_sections", feed["sections"]);
    set_field("intel_feed_otx_validation", feed["validation"]);

end
```
```
✅ Create rule
```

<br/>

3. System (menu) > Pipelines > Manage pipeline > Create pipeline

<img width="1917" height="315" alt="image" src="https://github.com/user-attachments/assets/a0ee2bcf-6524-475c-a326-b02d0da7cf48" /><br/>

<img width="1581" height="657" alt="image" src="https://github.com/user-attachments/assets/b8c21817-3e8c-466c-b726-3333593af5ea" /><br/>

<img width="1917" height="637" alt="image" src="https://github.com/user-attachments/assets/b491ab55-0f54-4943-8062-d97e5d39c25e" /><br/>

<img width="1917" height="651" alt="image" src="https://github.com/user-attachments/assets/ceeb4b94-de75-452a-96d8-e2ad179be9c7" /><br/>

<img width="1917" height="935" alt="image" src="https://github.com/user-attachments/assets/d7d7f0b6-93f4-4696-b9a6-afb8220610b0" /><br/>

<img width="1917" height="627" alt="image" src="https://github.com/user-attachments/assets/c0d93d38-1f3a-4daa-a580-8cdfe440482b" /><br/>

---
