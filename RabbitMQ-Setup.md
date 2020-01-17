Node 1 (rabbit@os01-clh0v62v1w) : URVGPGNCLCKQGUWZSCAN
Node 2 (rabbit@os01-clgx72m5mp) : LBHAOCRQGOBLAHSXCKVK
Node 3 (rabbit@os01-cl6onlw1zl) : PLIAFAVEWGCZYGYLXRBH

	systemctl status rabbitmqctl-server
	rabbitmqctl status

Ref: https://rabbitmq.docs.pivotal.io/37/rabbit-web-docs/clustering.html
	
Directories:
	/var/lib/rabbitmq/.erlang.cookie
	/var/log/rabbitmq/
	/etc/rabbitmq
	
To Cluster:
	Copy .erlang.cookie to /var/lib/rabbitmq/. (chown rabbitmq:rabbitmq | chmod 400)
	check md5sum, should match source
	stop rabbitmq-server (kill -9 all rabbit pids)
	rabbitmqctl stop_app
	rabbitmq-server -detached
	rabbitmqctl -n rabbit@os01-clgx72m5mp list_vhosts (testing before cluster : this should work for clustering to proceed)
	rabbitmqctl join_cluster rabbit@os01-clgx72m5mp
	rabbitmqctl start_app
	rabbitmqctl cluster_status
	Setup HA on cluster:
		rabbitmqctl set_policy ha-all "" '{"ha-mode":"all","ha-sync-mode":"automatic"}'
	
	
To HA and Test (https://www.flux7.com/tutorial/rabbitmq-tutorial-creating-highly-available-message-queues-using-rabbitmq/)

==============================================




rabbitmqadmin declare queue name=reenoqueuetie
rabbitmqadmin list queues
rabbitmqadmin delete queue name=hello

Create vhost
	rabbitmqctl add_vhost hc
List vhosts
	rabbitmqctl list_vhosts
	 
Create user
	rabbitmqctl add_user prism prism
Set user custom tag
	rabbitmqctl set_user_tags prism management (set to 'management' to grant admin access - needed for exchange, etc.)
List users
	rabbitmqctl list_users
	
Set user persmission to vhost
	rabbitmqctl set_permissions -p hc prism ".*" ".*" ".*"
List permissions to your vhost
	rabbitmqctl list_permissions -p hc
	
Create an exchange for  acting as message routing agents
	rabbitmqadmin declare exchange --vhost=hc --user=prism --password=prism name=prism_exchange type=direct durable=true
	Note: If error check /var/log/rabbitmq/rabbit@er3r3.log for the error (i.e. HTTP access denied: user 'prism' - Not management user)
Create a failed exchange for  acting as message routing agents
	rabbitmqadmin declare exchange --vhost=hc --user=prism --password=prism name=prism_failed_exchange type=direct durable=true
List all exchanges created for the vhost
	rabbitmqctl list_exchanges -p hc
	
Create message queue
	rabbitmqadmin declare queue --vhost=hc --user=prism --password=prism name=prism_queue durable=true
Create message queue for failure
    rabbitmqadmin declare queue --vhost=hc --user=prism --password=prism name=prism_fail_queue durable=true
List all queues created for the vhost
	rabbitmqctl list_queues -p hc

Create a binding which is used to configure a relation between a queue and an exchange
	rabbitmqadmin declare binding --vhost=hc --user=prism --password=prism source=prism_exchange destination=prism_queue
Create a binding for the failure exchange and queue	
    rabbitmqadmin declare binding --vhost=hc --user=prism --password=prism source=prism_failed_exchange destination=prism_fail_queue
List all created binding on a vhost
    rabbitmqctl list_bindings -p hc

Reference: https://gist.github.com/fforbeck/868462c0f7664d92e19e