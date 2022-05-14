Overview
Deploy Process
Install blackbox-exporter 
Integrate blackbox-exporter with prometheus 
Verify
Deploy SSL Expiration Monitoring  online
 

 

Overview
🌚 Blackbox exporter generates metrics that depend on the response time of internal or external endpoints, such as HTTP/S, TCP, ICMP, DNS.

It gathers information about the SSL certificate. You can create alerts for expired or invalid certificates.

Blackbox exporter observes a variety of endpoints and fires off alarms if something goes amiss. ( Like DNS lookup, HTTP latencies, etc… )

Today, we will use prometheus Blackbox-Exporter to monitor TLS certificates.

Deploy Process
Install blackbox-exporter 
create config.yml


modules:
  http_2xx:
    prober: http
    timeout: 5s
    http:
      method: GET
      preferred_ip_protocol: "ip4"
  http_post_2xx:
    prober: http
    http:
      method: POST
  tcp_connect:
    prober: tcp
  pop3s_banner:
    prober: tcp
    tcp:
      query_response:
      - expect: "^+OK"
      tls: true
      tls_config:
        insecure_skip_verify: false
  ssh_banner:
    prober: tcp
    tcp:
      query_response:
      - expect: "^SSH-2.0-"
      - send: "SSH-2.0-blackbox-ssh-check"
  irc_banner:
    prober: tcp
    tcp:
      query_response:
      - send: "NICK prober"
      - send: "USER prober prober prober :prober"
      - expect: "PING :([^ ]+)"
        send: "PONG ${1}"
      - expect: "^:[^ ]+ 001"
  icmp:
    prober: icmp

 

run with docker

 


# put config.yml above into [SRC_DIR] and execute the following command line to start
# blackbox_exporter docker. runs without "--config.file" option, will use "/etc/blackbox_exporter/config.yml"
# as the default config file.
docker run  -d -p 9115:9115 --name blackbox_exporter -v [SRC_DIR]:/etc/blackbox_exporter prom/blackbox-exporter:v0.19.0
 

Integrate blackbox-exporter with prometheus 
add the following code snippet in  prometheus configure yml.


  - job_name: "SSL Expiration"
    metrics_path: /probe
    params:
      module: [http_2xx]  # Look for a HTTP 200 response.
    static_configs:
      - targets:
        - https://www.wiredcraft.com
        - https://teleport.wiredcraft.cn
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: blackbox_exporter:9115
run prometheus with docker


docker run -p 9090:9090 -v [SRC_DIR]/prometheus.yml:/etc/prometheus/prometheus.yml prom/prometheus
 

Verify
access prometheus web to check if blackbox-exporter take affect



access grafana web to check ssl status

Prerequisite (import template id: 13230 to grafana)


Deploy SSL Expiration Monitoring  online
we need to update ansible playbook in wiredcraft products  repo, then use ansible-playbook to deploy corresponding changes online.

PR for products repo.

https://github.com/Wiredcraft/products/pull/63/files

blackbox-exporter setup

login monitor server with ssh and switch path to /opt/wcl/products .

make sure current git branch is master and pull the latest version code.

execute blackbox-exporter setup.

update prometheus configuration file and restart prometheus container to make bind between prometheus and blackbox-exporter take affect.

how to add a new domain monitoring 