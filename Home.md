!https://github.com/user-attachments/assets/519923cd-e1b7-47fa-a797-f527db7171d5!

# Install kubernetes on raspberry pi 4 

## From chosen Node Example 192.168.0.190 - Install k3s
<pre><code>sudo curl -sfL https://get.k3s.io | sh -</code></pre>

## From Master Node Example 192.168.0.190 - Add String cgroup_memory=1 cgroup_enable=memory to /boot/firmware/cmdline.txt on All Nodes
<pre><code>sudo ssh rosh@192.168.0.190 "sudo sed -i  's/$/ cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/cmdline.txt ; cat /boot/firmware/cmdline.txt"</code></pre>
<pre><code>sudo ssh rosh@192.168.0.191 "sudo sed -i  's/$/ cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/cmdline.txt ; cat /boot/firmware/cmdline.txt"</code></pre>
<pre><code>sudo ssh rosh@192.168.0.192 "sudo sed -i  's/$/ cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/cmdline.txt ; cat /boot/firmware/cmdline.txt"</code></pre>
<pre><code>sudo ssh rosh@192.168.0.193 "sudo sed -i  's/$/ cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/cmdline.txt ; cat /boot/firmware/cmdline.txt"</code></pre>
<pre><code>sudo ssh rosh@192.168.0.194 "sudo sed -i  's/$/ cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/cmdline.txt ; cat /boot/firmware/cmdline.txt"</code></pre>
<pre><code>sudo ssh rosh@192.168.0.195 "sudo sed -i  's/$/ cgroup_memory=1 cgroup_enable=memory/' /boot/firmware/cmdline.txt ; cat /boot/firmware/cmdline.txt"</code></pre>

## From Master Node Example 192.168.0.190 - Assign TOKEN to Variable
<pre><code>TOKEN=$(sudo cat /var/lib/rancher/k3s/server/node-token)</code></pre>

## Add Worker Nodes

### From Master Node Example 192.168.0.190 - Run below commands 
<pre><code>sudo ssh rosh@192.168.0.192 "sudo curl -sfL https://get.k3s.io | K3S_URL=https://192.168.0.192:6443 K3S_TOKEN=K10b6b693140b8a77b9e4e7f0bf679f8b4f11c99ca1236459bab58a7405b28f574b::server:e49ef984a8ed38387769cfda028f7450 sh -"</code></pre>

<pre><code>sudo ssh rosh@192.168.0.193 "sudo curl -sfL https://get.k3s.io | K3S_URL=https://192.168.0.193:6443 K3S_TOKEN=K10b6b693140b8a77b9e4e7f0bf679f8b4f11c99ca1236459bab58a7405b28f574b::server:e49ef984a8ed38387769cfda028f7450 sh -"</code></pre>

## Reference
https://everythingdevops.dev/step-by-step-guide-creating-a-kubernetes-cluster-on-raspberry-pi-5-with-k3s/