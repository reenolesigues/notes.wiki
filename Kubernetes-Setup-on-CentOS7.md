# Kubernetes CentOS7 Setup
(Reference : https://www.techrepublic.com/article/how-to-install-a-kubernetes-cluster-on-centos-7/)

Sample VMs
	kubemaster: 192.168.1.99
	kube2: 		192.168.1.109
	kube3: 		192.168.1.167

Actual VMs
10.72.5.118	k8s-master
10.72.5.20	node1

Pre-installation configuration

	Disable SELinux and swap on all three machines
		setenforce 0
		sed -i --follow-symlinks 's/SELINUX=enforcing/SELINUX=disabled/g' /etc/sysconfig/selinux
		swapoff -a (disable swap)
		swap isn't re-enabled during a reboot on each server
			vim /etc/fstab
			# /dev/mapper/centos-swap swap swap defaults 0 0 (comment out)
	
	Enable br_netfilter on all three machines
		modprobe br_netfilter
		echo '1' > /proc/sys/net/bridge/bridge-nf-call-iptables
	
Install Docker-ce on all three machines
	yum install -y yum-utils device-mapper-persistent-data lvm2
	yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo (add the Docker-ce repository)
	yum install -y docker-ce (Install Docker-ce)
	
Install Kubernetes on all three machines
	nano /etc/yum.repos.d/kubernetes.repo <or you can use vim>
		add below lines
			[kubernetes]
			name=Kubernetes
			baseurl=https://packages.cloud.google.com/yum/repos/kubernetes-el7-x86_64
			enabled=1
			gpgcheck=1
			repo_gpgcheck=1
			gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg
					https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg
	yum install -y kubelet kubeadm kubectl (Install Kubernetes with the command)
	
Cgroup changes (ensure that both Docker-ce and Kubernetes belong to the same control group )
	Note : Docker should already belong to cgroupfs (you can check this with the command docker info | grep -i cgroup)
	sed -i 's/cgroup-driver=systemd/cgroup-driver=cgroupfs/g' /etc/systemd/system/kubelet.service.d/10-kubeadm.conf (add Kubernetes to cgroupfs)
	systemctl daemon-reload
	systemctl restart kubelet
	
Initialize the Kubernetes cluster on kubemaster (and only on that machine)
	kubeadm init --apiserver-advertise-address=192.168.1.99 --pod-network-cidr=192.168.1.0/16 (adjust IPs based on your K8s master)
	
	Once that completes, head over to kube2 and issue the command (adjusting the IP address to fit your needs):
		kubeadm join 192.168.1.99:6443 --token TOKEN --discovery-token-ca-cert-hash DISCOVERY_TOKEN (TOKEN and DISCOVERY_TOKEN are the tokens displayed after the initialization command as shown on previous steps)
		
	Configuring Kubernetes
		Issue the following three commands (to create a new .kube configuration directory, copy the necessary configuration file, and give the file the proper ownership):
			mkdir -p $HOME/.kube
			sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
			sudo chown $(id -u):$(id -g) $HOME/.kube/config

	Deploy flannel network
		Now we must deploy the flannel network to the cluster with the command:
			kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/master/Documentation/kube-flannel.yml
			
Checking your nodes
	kubectl get nodes
