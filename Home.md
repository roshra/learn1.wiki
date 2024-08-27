![OM](https://github.com/user-attachments/assets/519923cd-e1b7-47fa-a797-f527db7171d5)

# Create Kubernetes Cluster

## Prerequisite
* Raspberry Pi 4 - Six raspberry pi's running on Raspberry OS 
<pre><code>
rosh@node1:~ $ cat /etc/os-release 
PRETTY_NAME="Debian GNU/Linux 12 (bookworm)"
NAME="Debian GNU/Linux"
VERSION_ID="12"
VERSION="12 (bookworm)"
VERSION_CODENAME=bookworm
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"
</code></pre>

* All the Nodes Stacked with in OS and Network Ready State
<pre><code>
Host Name : IP Address
node1     : 192.168.0.190
node2     : 192.168.0.191
node3     : 192.168.0.192
node4     : 192.168.0.193
node5     : 192.168.0.194
node6     : 192.168.0.195
</code></pre>


## Run below commands on all nodes
<pre><code>sudo ssh rosh@192.168.0.190 "sudo swapoff -a \
; sudo sed -i 's/^CONF_SWAPSIZE=.*/CONF_SWAPSIZE=0/' /etc/dphys-swapfile ; sudo sed -i  's/$/ cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/cmdline.txt ; cat /boot/firmware/cmdline.txt ; sudo cp /boot/firmware/cmdline.txt /boot/cmdline.txt; sudo reboot now"</code></pre>
<pre><code>sudo ssh rosh@192.168.0.191 "sudo swapoff -a \
; sudo sed -i 's/^CONF_SWAPSIZE=.*/CONF_SWAPSIZE=0/' /etc/dphys-swapfile ; sudo sed -i  's/$/ cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/cmdline.txt ; cat /boot/firmware/cmdline.txt ; sudo cp /boot/firmware/cmdline.txt /boot/cmdline.txt; sudo reboot now"</code></pre>
<pre><code>sudo ssh rosh@192.168.0.192 "sudo swapoff -a \
; sudo sed -i 's/^CONF_SWAPSIZE=.*/CONF_SWAPSIZE=0/' /etc/dphys-swapfile ; sudo sed -i  's/$/ cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/cmdline.txt ; cat /boot/firmware/cmdline.txt ; sudo cp /boot/firmware/cmdline.txt /boot/cmdline.txt ; sudo reboot now"</code></pre>
<pre><code>sudo ssh rosh@192.168.0.193 "sudo swapoff -a \
; sudo sed -i 's/^CONF_SWAPSIZE=.*/CONF_SWAPSIZE=0/' /etc/dphys-swapfile ; sudo sed -i  's/$/ cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/cmdline.txt ; cat /boot/firmware/cmdline.txt ; sudo cp /boot/firmware/cmdline.txt /boot/cmdline.txt; sudo reboot now"</code></pre>
<pre><code>sudo ssh rosh@192.168.0.194 "sudo swapoff -a \
; sudo sed -i 's/^CONF_SWAPSIZE=.*/CONF_SWAPSIZE=0/' /etc/dphys-swapfile ; sudo sed -i  's/$/ cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/cmdline.txt ; cat /boot/firmware/cmdline.txt ; sudo cp /boot/firmware/cmdline.txt /boot/cmdline.txt; sudo reboot now"</code></pre>
<pre><code>sudo ssh rosh@192.168.0.195 "sudo swapoff -a \
; sudo sed -i 's/^CONF_SWAPSIZE=.*/CONF_SWAPSIZE=0/' /etc/dphys-swapfile ; sudo sed -i  's/$/ cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/cmdline.txt ; cat /boot/firmware/cmdline.txt ; sudo cp /boot/firmware/cmdline.txt /boot/cmdline.txt; sudo reboot now"</code></pre>

## From node1, Install k3s
<pre><code>sudo curl -sfL https://get.k3s.io | sh -</code></pre>

## From node1, fetch TOKEN
<pre><code>TOKEN=$(sudo cat /var/lib/rancher/k3s/server/node-token)</code></pre>
`K1034624c29fbe926567ac254b53bce3c9e7fa6ecf2f94bb2eb51a325a81ed194a3::server:bfe4019032d3308223858c21b32c1199`

## Add Worker Nodes
Here we have Run this command on node2,node3,node4,node5
<pre><code>curl -sfL https://get.k3s.io | K3S_URL=https://192.168.0.190:6443 \
  K3S_TOKEN="K1034624c29fbe926567ac254b53bce3c9e7fa6ecf2f94bb2eb51a325a81ed194a3::server:bfe4019032d3308223858c21b32c1199" sh -</code></pre>

## Fetch Cluster Node details
<pre><code>
NAME    STATUS   ROLES                       AGE     VERSION        INTERNAL-IP     EXTERNAL-IP   OS-IMAGE                         KERNEL-VERSION      CONTAINER-RUNTIME
node1   Ready    control-plane,etcd,master   4h13m   v1.30.3+k3s1   192.168.0.190   <none>        Debian GNU/Linux 12 (bookworm)   6.6.31+rpt-rpi-v8   containerd://1.7.17-k3s1
node2   Ready    <none>                      4h9m    v1.30.3+k3s1   192.168.0.191   <none>        Debian GNU/Linux 12 (bookworm)   6.6.31+rpt-rpi-v8   containerd://1.7.17-k3s1
node3   Ready    <none>                      61m     v1.30.3+k3s1   192.168.0.192   <none>        Debian GNU/Linux 12 (bookworm)   6.6.31+rpt-rpi-v8   containerd://1.7.17-k3s1
node4   Ready    <none>                      50m     v1.30.3+k3s1   192.168.0.193   <none>        Debian GNU/Linux 12 (bookworm)   6.6.31+rpt-rpi-v8   containerd://1.7.17-k3s1
node5   Ready    <none>                      45m     v1.30.3+k3s1   192.168.0.194   <none>        Debian GNU/Linux 12 (bookworm)   6.6.31+rpt-rpi-v8   containerd://1.7.17-k3s1
node6   Ready    <none>                      43m     v1.30.3+k3s1   192.168.0.195   <none>        Debian GNU/Linux 12 (bookworm)   6.6.31+rpt-rpi-v8   containerd://1.7.17-k3s1


</code></pre>

## Raspberry pi is not connecting to wireless post power on, issue below command to  resolve
<pre><code>
rosh@node1:~ $ sudo  kubectl get nodes -o wide
NAME    STATUS     ROLES                       AGE   VERSION        INTERNAL-IP     EXTERNAL-IP   OS-IMAGE                         KERNEL-VERSION      CONTAINER-RUNTIME
node1   Ready      control-plane,etcd,master   10d   v1.30.3+k3s1   192.168.0.190   <none>        Debian GNU/Linux 12 (bookworm)   6.6.31+rpt-rpi-v8   containerd://1.7.17-k3s1
node2   Ready      <none>                      10d   v1.30.3+k3s1   192.168.0.191   <none>        Debian GNU/Linux 12 (bookworm)   6.6.31+rpt-rpi-v8   containerd://1.7.17-k3s1
node3   Ready      <none>                      10d   v1.30.3+k3s1   192.168.0.192   <none>        Debian GNU/Linux 12 (bookworm)   6.6.31+rpt-rpi-v8   containerd://1.7.17-k3s1
node4   NotReady   <none>                      10d   v1.30.3+k3s1   192.168.0.193   <none>        Debian GNU/Linux 12 (bookworm)   6.6.31+rpt-rpi-v8   containerd://1.7.17-k3s1
node5   NotReady   <none>                      10d   v1.30.3+k3s1   192.168.0.194   <none>        Debian GNU/Linux 12 (bookworm)   6.6.31+rpt-rpi-v8   containerd://1.7.17-k3s1
node6   Ready      <none>                      10d   v1.30.3+k3s1   192.168.0.195   <none>        Debian GNU/Linux 12 (bookworm)   6.6.31+rpt-rpi-v8   containerd://1.7.17-k3s1

</code></pre>

<pre><code>
sudo rm -rf /var/run/wpa_supplicant/wlan0 
sudo wpa_supplicant -c/etc/wpa_supplicant/wpa_supplicant.conf -iwlan0
sudo reboot  now
</code></pre>




## Reference
https://everythingdevops.dev/step-by-step-guide-creating-a-kubernetes-cluster-on-raspberry-pi-5-with-k3s/