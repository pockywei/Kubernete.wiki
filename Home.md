Welcome to the Kubernete wiki!

准备环境：
Ubuntu 16.04
2 GB or more of RAM per machine
2 CPUs or more
Swap disabled sudo swapoff -a
开启外网访问cntlm脚本跑好，chmod 777 hproxy_setup.sh 选 [ 6] US: proxyus.huawei.com

＃step 1：安装必要的一些系统工具  
sudo apt-get update  
sudo apt-get -y install apt-transport-https ca-certificates curl software-properties-common  

＃step 2：安装GPG证书  
curl -fsSL http：//mirrors.aliyun.com/docker-ce/linux/ubuntu/gpg | sudo apt-key add  -  
任然需要手动下下来，再传过去cat

＃Step 3：写入软件源信息  
sudo add-apt-repository“deb [arch = amd64] http://mirrors.aliyun.com/docker-ce/linux/ubuntu $（lsb_release -cs）stable


# Step4：安装指定版本的Docker-CE
apt-get update && apt-get install docker-ce=18.06.0~ce~3-0~ubuntu
apt-get update && apt-get install docker.io
sudo apt-get install -y docker-engine=18.06.1-ce

安装kubelet kubeadm和kubectl
＃step 1：
安装必要的一些系统工具  apt-get update && apt-get install -y apt-transport-https  

＃step 2：
安装GPG证书  curl https://mirrors.aliyun.com/kubernetes/apt/doc/apt-key.gpg | apt-key add  -  
任然需要手动下下来，再传过去 cat

＃step 3：
更新软件源信息  
cat << EOF> /etc/apt/sources.list.d/kubernetes.list  
deb https://mirrors.aliyun.com/kubernetes/apt/ kubernetes-xenial main  
EOF  

＃step 4：
更新并安装kubelet kubeadm kubectl  
apt-get update  
apt-get install -y kubelet kubeadm kubectl
apt-get update && apt-get upgrade

＃step 5：
kubeadm init --pod-network-cidr=10.244.0.0/16
export KUBECONFIG=/etc/kubernetes/admin.conf
kubectl apply -f https://raw.githubusercontent.com/coreos/flannel/bc79dd1505b0c8681ece4de4c0d86c5cd2643275/Documentation/kube-flannel.yml  下载不下来的，直接访问网址，把东西复制下来，然后apply。

Problems:
unable to recognize "kube-flannel.yml": Get http://localhost:8080/api?timeout=32s: dial tcp [::1]:8080: connect: connection refused


export KUBECONFIG=/etc/kubernetes/admin.conf