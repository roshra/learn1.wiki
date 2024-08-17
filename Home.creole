{{https://github.com/user-attachments/assets/519923cd-e1b7-47fa-a797-f527db7171d5|OM}}

# Install kubernetes on raspberry pi 4 

## From chosen Node Example 192.168.0.190 - Install k3s
<pre><code>sudo curl -sfL https://get.k3s.io | sh -</code></pre>

## From Master Node Example 192.168.0.190 - Add String cgroup_memory=1 cgroup_enable=memory to /boot/firmware/cmdline.txt on All Nodes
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

## From Master Node Example 192.168.0.190 - Assign TOKEN to Variable
<pre><code>TOKEN=$(sudo cat /var/lib/rancher/k3s/server/node-token)</code></pre>

## Add Worker Nodes

### Run below command on all Worker Nodes
<pre><code>curl -sfL https://get.k3s.io | K3S_URL=https://192.168.0.190:6443 \
  K3S_TOKEN="K1034624c29fbe926567ac254b53bce3c9e7fa6ecf2f94bb2eb51a325a81ed194a3::server:bfe4019032d3308223858c21b32c1199" sh -</code></pre>


## Reference
https://everythingdevops.dev/step-by-step-guide-creating-a-kubernetes-cluster-on-raspberry-pi-5-with-k3s/