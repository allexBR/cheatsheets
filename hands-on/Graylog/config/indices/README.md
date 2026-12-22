### # Setting up a new Index:

1. Graylog WebUI > System (menu) > Indices > Create index set > Close Index Set Templates screen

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
