`ELK Setup on CentOS7 (Complete Reference at https://www.digitalocean.com/community/tutorials/how-to-install-elasticsearch-logstash-and-kibana-elastic-stack-on-centos-7)

Pre Requisites
	Install OpenJDK 8 (64bit version) `not just copied and pasted jdk, install as root`
		cd ~
		wget --no-cookies --no-check-certificate --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com%2F; oraclelicense=accept-securebackup-cookie" "http://link_copied_from_site"
		sudo yum localinstall jdk-8u161-linux-x64.rpm
		rm ~/jdk-8u161-linux-x64.rpm
			Java should be installed at /usr/java/jdk1.8.0_161/jre/bin/java, and linked from /usr/bin/java
Install NGINX
	
Install ElasticSearch
	sudo rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch (download and install the Elasticsearch public signing key)
	sudo vi /etc/yum.repos.d/elasticsearch.repo ( add the Elastic repository. Use your preferred text editor to create the file elasticsearch.repo in the /etc/yum.repos.d/ directory)
		`Copy block setup below on new repo`
		[elasticsearch-6.x]
		name=Elasticsearch repository for 6.x packages
		baseurl=https://artifacts.elastic.co/packages/6.x/yum
		gpgcheck=1
		gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
		enabled=1
		autorefresh=1
		type=rpm-md
	sudo yum install elasticsearch
	sudo vi /etc/elasticsearch/elasticsearch.yml (Elasticsearch listens for traffic from everywhere on port 9200. You will want to restrict outside access to your Elasticsearch instance to prevent outsiders from reading your data or shutting down your Elasticsearch cluster through the REST API. Find the line that specifies network.host, uncomment it, and replace its value with localhost so it looks like this)
		network.host: localhost
	sudo systemctl start elasticsearch (start the Elasticsearch service with systemctl)
	sudo systemctl enable elasticsearch (enable Elasticsearch to start up every time your server boots:)
	Test
		curl -X GET "localhost:9200"
		Configuration directory at /etc/elasticsearch
		Logs at /var/log/elasticsearch
		
Install Kibana
	sudo yum install kibana
	sudo systemctl enable kibana
	sudo systemctl start kibana
		Configuration directory at /etc/kibana
	Test
		http://your_server_ip/status
		
Install Logstash
	sudo yum install logstash
	Configuration file : /etc/logstash/conf.d
	
Install filebeat (see also metricbeat, packetbeat, heartbeat, etc)
	sudo yum install filebeat
	sudo vi /etc/filebeat/filebeat.yml (edit filebeat config - comment out below lines)
		#output.elasticsearch:
		# Array of hosts to connect to.
		#hosts: ["localhost:9200"]
		.
		.
		.
		output.logstash:
		# The Logstash hosts
		hosts: ["localhost:5044"]
	Enable filebeat
		sudo filebeat modules enable system
		View enabled and disabled modules
			sudo filebeat modules list
		sudo filebeat setup --template -E output.logstash.enabled=false -E 'output.elasticsearch.hosts=["localhost:9200"]'
		sudo filebeat setup -e -E output.logstash.enabled=false -E output.elasticsearch.hosts=['localhost:9200'] -E setup.kibana.host=localhost:5601
		sudo systemctl start filebeat
		sudo systemctl enable filebeat
		Test
			curl -X GET 'http://localhost:9200/filebeat-*/_search?pretty'




			
--------------------------------------------------------------------------------





Commands:

Metricbeat
metricbeat -c metricbeat.yml -e

Filebeat:
nohup filebeat -e -c /etc/filebeat/filebeat.yml -d "publish" >> filebeat_monitoring.log &



Logstash (/usr/share/logstash/bin - executable dir)
- To verify your configuration
/usr/share/logstash/bin/logstash -f /etc/logstash/logstash-sample.conf --config.test_and_exit 

- start Logstash
nohup /usr/share/logstash/bin/logstash -f /etc/logstash/logstash-sample.conf --config.reload.automatic >> /user/api_webservice/static_log/logstash_logs/logstash_monitoring.log &
-------------------------------------------------------------

Elasticsearch
elasticsearch.bat

Removed index:
curl -XDELETE localhost:9200/nameofindex
-------------------------------------------------------------

Kibana 
			`