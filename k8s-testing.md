# k8s

# https://kubernetes.io/docs/setup/independent/install-kubeadm/

#disable selinux
sed -i s/SELINUX=enforcing/SELINUX=disabled/g /etc/selinux/config
setenforce 0

# sudo no password 增加
vi /etc/sudoers
%wheel ALL=(ALL) NOPASSWD: ALL

# disable swap, delete anything about swap
vi /etc/default/grub
vi /etc/fstab

reboot

# stop/disable firewilld 
systemctl stop firewalld && systemctl disable firewalld


# net.bridge.bridge-nf-call-iptables is set to 1
cat <<EOF >  /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
sysctl --system


# install some packages that kubeadm need
yum install -y ebtables ethtool


# install docker 1.12

yum install -y docker
systemctl enable docker && systemctl start docker


# enable k8s repo from google
cat <<EOF > /etc/yum.repos.d/kubernetes.repo
[kubernetes]
name=Kubernetes
baseurl=http://10.68.69.139/kubernetes/
enabled=1
gpgcheck=0
EOF

# install k8s pageates
yum install -y kubelet kubeadm kubectl
systemctl enable kubelet && systemctl start kubelet


cat <<EOF > /etc/sysctl.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
EOF
sysctl -p

#load docker images
cd /home/images/;
for i in `ls` ; do docker load < $i ; done;
docker images;


kubeadm init  --pod-network-cidr=10.244.0.0/16 --kubernetes-version=v1.8.0


root@k8s-master ~]# docker images
REPOSITORY                                               TAG                 IMAGE ID            CREATED             SIZE
gcr.io/google_containers/kube-apiserver-amd64            v1.8.0              0e8dfbdff483        2 days ago          194 MB
gcr.io/google_containers/kube-controller-manager-amd64   v1.8.0              ed645752b229        2 days ago          129.2 MB
gcr.io/google_containers/kube-scheduler-amd64            v1.8.0              758acd37d575        2 days ago          54.88 MB
gcr.io/google_containers/etcd-amd64                      3.0.17              243830dae7dd        7 months ago        168.9 MB
gcr.io/google_containers/pause-amd64                     3.0                 99e59f495ffa        17 months ago       746.9 kB


kubeadm] WARNING: kubeadm is in beta, please do not use it for production clusters.
[init] Using Kubernetes version: v1.8.0
[init] Using Authorization modes: [Node RBAC]
[preflight] Running pre-flight checks
[preflight] WARNING: hostname "k8s-master.local" could not be reached
[preflight] WARNING: hostname "k8s-master.local" lookup k8s-master.local on 10.170.0.1:53: no such host
[preflight] WARNING: firewalld is active, please ensure ports [6443 10250] are open or your cluster may not function correctly
[kubeadm] WARNING: starting in 1.8, tokens expire after 24 hours by default (if you require a non-expiring token use --token-ttl 0)
[certificates] Generated ca certificate and key.
[certificates] Generated apiserver certificate and key.
[certificates] apiserver serving cert is signed for DNS names [k8s-master.local kubernetes kubernetes.default kubernetes.default.svc kubernetes.default.svc.cluster.local] and IPs [10.96.0.1 192.168.99.101]
[certificates] Generated apiserver-kubelet-client certificate and key.
[certificates] Generated sa key and public key.
[certificates] Generated front-proxy-ca certificate and key.
[certificates] Generated front-proxy-client certificate and key.
[certificates] Valid certificates and keys now exist in "/etc/kubernetes/pki"
[kubeconfig] Wrote KubeConfig file to disk: "admin.conf"
[kubeconfig] Wrote KubeConfig file to disk: "kubelet.conf"
[kubeconfig] Wrote KubeConfig file to disk: "controller-manager.conf"
[kubeconfig] Wrote KubeConfig file to disk: "scheduler.conf"
[controlplane] Wrote Static Pod manifest for component kube-apiserver to "/etc/kubernetes/manifests/kube-apiserver.yaml"
[controlplane] Wrote Static Pod manifest for component kube-controller-manager to "/etc/kubernetes/manifests/kube-controller-manager.yaml"
[controlplane] Wrote Static Pod manifest for component kube-scheduler to "/etc/kubernetes/manifests/kube-scheduler.yaml"
[etcd] Wrote Static Pod manifest for a local etcd instance to "/etc/kubernetes/manifests/etcd.yaml"
[init] Waiting for the kubelet to boot up the control plane as Static Pods from directory "/etc/kubernetes/manifests"
[init] This often takes around a minute; or longer if the control plane images have to be pulled.
[apiclient] All control plane components are healthy after 485.502470 seconds
[uploadconfig] Storing the configuration used in ConfigMap "kubeadm-config" in the "kube-system" Namespace
[markmaster] Will mark node k8s-master.local as master by adding a label and a taint
[markmaster] Master k8s-master.local tainted and labelled with key/value: node-role.kubernetes.io/master=""
[bootstraptoken] Using token: 119869.cdf71b2bc36b2480
[bootstraptoken] Configured RBAC rules to allow Node Bootstrap tokens to post CSRs in order for nodes to get long term certificate credentials
[bootstraptoken] Configured RBAC rules to allow the csrapprover controller automatically approve CSRs from a Node Bootstrap Token
[bootstraptoken] Creating the "cluster-info" ConfigMap in the "kube-public" namespace
[addons] Applied essential addon: kube-dns
[addons] Applied essential addon: kube-proxy

Your Kubernetes master has initialized successfully!

To start using your cluster, you need to run (as a regular user):

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  http://kubernetes.io/docs/admin/addons/

You can now join any number of machines by running the following on each node
as root:

 kubeadm join --token 13b0c1.1724bf20274d3a10 10.68.69.93:6443 --discovery-token-ca-cert-hash sha256:9a411688b6f142804ec040d3beae13295e13c5fc363db554cf14e43b833604f7

  
  


docker pull quay.io/coreos/flannel:v0.8.0-amd64

kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/v0.8.0/Documentation/kube-flannel.yml
kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/v0.8.0/Documentation/kube-flannel-rbac.yml

kubectl get all --namespace=kube-system


kubectl apply -f kube-flannel.yml
kubectl apply -f kube-flannel-rbac.yml

kubectl get pods --all-namespaces

kubectl get node
NAME               STATUS    ROLES     AGE       VERSION
k8s-master.local   Ready     master    1h        v1.8.0




systemctl enable ntpd
systemctl start ntpd
ntpq -p
timedatectl set-timezone Asia/Shanghai
timedatectl set-ntp 1
timedatectl


yum install wget telnet perl perl-devel net-tools kernel-devel  vim-enhanced.x86_64 git acpid tree ntp unzip python-setuptools