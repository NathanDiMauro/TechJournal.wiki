### Get API Key
1. Naviagte to graylog web page
2. Go to systems/sidecars
3. Create API token, save for later

### Install side car via powershell
```
wget https://github.com/Graylog2/collector-sidecar/releases/download/1.1.0/graylog_sidecar_installer_1.1.0-1.exe -o sidecar.exe
./sidecar.exe /S -SERVERURL=http://log01-nate:9000/api -APITOKEN=1q2t6t4467bahivtlom5lrtb824b9r0cfs42pmos9p6hbeijn01r
```

### Register and start the service via powershell
```
cd 'C:\Program Files\Graylog\sidecar\'
./graylog-sidecar.exe -service install
./graylog-sidecar.exe -service start
```

### Configure Collector
1. Back on the graylog webpage navigate to systems/sidecars and click the blue configuration button at the top
2. Click create configuration under configurations
3. Enter the name (sec350-windows-collector)
4. Choose color (Blue)
5. Choose configuration (winlogbeat on Windows)
6. Enter the following configuration:
```
# Needed for Graylog
fields_under_root: true
fields.collector_node_id: ${sidecar.nodeName}
fields.gl2_source_collector: ${sidecar.nodeId}

output.logstash:
   hosts: ["log01-nate:5044"]
path:
  data: C:\Program Files\Graylog\sidecar\cache\winlogbeat\data
  logs: C:\Program Files\Graylog\sidecar\logs
tags:
 - windows
winlogbeat:
  event_logs:
   - name: Security
```
7. Click Create 
8. Naviagte to the blue administration button at the top
9. Click the checkbox for winlogbeat
10. Click the configure drop down over on the right
11. Choose the collector (sec350-windows-collector)