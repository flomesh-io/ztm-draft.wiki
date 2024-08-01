2024年7月，OpenSSH爆出CVE-2024-6387 (RegreSSHion)安全漏洞。如果来不及修复该漏洞，或者担心修复可能带来其它负面影响，那么可以使用ZTM来快速保护受影响主机，并提供不间断的、安全的SSH访问。该方案也适用各种漏洞，当没有足够时间修复或者担心修复带来其它负面影响时候，都可以采用这种做法来快速屏蔽风险，并维持服务不中断。

假设我们有一个受该CVE影响的主机A，如下演示使用ZTM在不升级SSH服务的情况下提供安全的访问。该方案的思路是：在主机A上运行ZTM Agent，在另外两个安全的主机X和Y上运行ZTM Hub；A上的ZTM Agent连接到X-Hub和Y-Hub，并建立X-A和Y-A两条隧道用于从X和Y经过隧道访问A的SSH服务；最后我们关闭A上SSH服务的公开访问，使其监听在127.0.0.1:22端口。这样实施以后，管理员可以从X和Y主机通过ZTM隧道SSH访问A主机，其它的任何方式都无法访问A主机SSH服务，并且任何扫描和爆破等手段都无法影响A主机。配置过程如下：

1. A主机安装ZTM Agent

从ZTM Release页面下载适合版本的ZTM。比如在这个例子里，我下载了generic_linux-x86_64版本（https://github.com/flomesh-io/ztm/releases/download/v0.1.0/ztm-aio-v0.1.0-generic_linux-x86_64.tar.gz）。下载后解压缩，并把ztm可执行文件拷贝到/usr/local/bin/。然后验证如下：
~~~bash
admin@ip-172-31-0-137:~$ tar xzvf ztm-aio-v0.1.0-generic_linux-x86_64.tar.gz
bin/ztm
admin@ip-172-31-0-137:~$ sudo cp bin/ztm /usr/local/bin/
admin@ip-172-31-0-137:~$ ztm version
ZTM:
  Version : v0.1.0
  Commit  : 58e91bd4eb840a453cdd7929055ab5611bc4455a
  Date    : Fri, 26 Jul 2024 14:15:04 +0800
Pipy:
  Version : 1.3.0
  Commit  : e391b8da94f619b13adf9265eb42aed3cb224cf7
  Date    : Fri, 26 Jul 2024 13:13:18 +0800
~~~

运行`ztm start agent`来启动ztm agent。需要用sudo来执行这个命令，因为ztm会注册到系统服务上，然后启动agent。验证如下：
~~~bash
admin@ip-172-31-0-137:~$ sudo ztm start agent
admin@ip-172-31-0-137:~$ ps -ef | grep ztm
root         630       1  0 13:04 ?        00:00:00 /usr/local/bin/ztm run agent --data /root/.ztm --listen 127.0.0.1:7777
root         633     630  0 13:04 ?        00:00:00 /usr/local/bin/ztm --pipy repo://ztm/agent --args --data /root/.ztm --listen 127.0.0.1:7777
admin        637     586  0 13:05 pts/0    00:00:00 grep ztm
admin@ip-172-31-0-137:~$ sudo systemctl status ztm-agent
● ztm-agent.service - ztm agent service
     Loaded: loaded (/etc/systemd/system/ztm-agent.service; disabled; preset: enabled)
     Active: active (running) since Thu 2024-08-01 13:04:40 UTC; 1min 15s ago
   Main PID: 630 (ztm)
      Tasks: 6 (limit: 1137)
     Memory: 100.0M
        CPU: 261ms
     CGroup: /system.slice/ztm-agent.service
             ├─630 /usr/local/bin/ztm run agent --data /root/.ztm --listen 127.0.0.1:7777
             └─633 /usr/local/bin/ztm --pipy repo://ztm/agent --args --data /root/.ztm --listen 127.0.0.1:7777

Aug 01 13:04:40 ip-172-31-0-137 systemd[1]: Started ztm-agent.service - ztm agent service.
~~~

2. X和Y主机安装ZTM Hub

ZTM的可执行文件是all-in-one的，也就是hub和agent都是同一个二进制文件，通过启动参数不同来运行不同的功能。所以安装过程和在A主机上安装ZTM Agent非常接近，只是在启动时候，除了启动ZTM Agent，也需要启动ZTM Hub。可以参考如下操作过程：
~~~bash
admin@ip-172-31-8-122:~$ wget https://github.com/flomesh-io/ztm/releases/download/v0.1.0/ztm-aio-v0.1.0-generic_linux-x86_64.tar.gz
--2024-08-01 13:17:20--  https://github.com/flomesh-io/ztm/releases/download/v0.1.0/ztm-aio-v0.1.0-generic_linux-x86_64.tar.gz
Resolving github.com (github.com)... 140.82.113.3
Connecting to github.com (github.com)|140.82.113.3|:443... connected.
HTTP request sent, awaiting response... 302 Found
Location: https://objects.githubusercontent.com/github-production-release-asset-2e65be/786869480/40985ed2-fc06-4a8f-be56-77963583330e?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=releaseassetproduction%2F20240801%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240801T131720Z&X-Amz-Expires=300&X-Amz-Signature=93b4c7e8394bcdf1ccead0d5da22049a1d2abd3985eb8aedbace977939e5e572&X-Amz-SignedHeaders=host&actor_id=0&key_id=0&repo_id=786869480&response-content-disposition=attachment%3B%20filename%3Dztm-aio-v0.1.0-generic_linux-x86_64.tar.gz&response-content-type=application%2Foctet-stream [following]
--2024-08-01 13:17:20--  https://objects.githubusercontent.com/github-production-release-asset-2e65be/786869480/40985ed2-fc06-4a8f-be56-77963583330e?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=releaseassetproduction%2F20240801%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240801T131720Z&X-Amz-Expires=300&X-Amz-Signature=93b4c7e8394bcdf1ccead0d5da22049a1d2abd3985eb8aedbace977939e5e572&X-Amz-SignedHeaders=host&actor_id=0&key_id=0&repo_id=786869480&response-content-disposition=attachment%3B%20filename%3Dztm-aio-v0.1.0-generic_linux-x86_64.tar.gz&response-content-type=application%2Foctet-stream
Resolving objects.githubusercontent.com (objects.githubusercontent.com)... 185.199.108.133, 185.199.109.133, 185.199.110.133, ...
Connecting to objects.githubusercontent.com (objects.githubusercontent.com)|185.199.108.133|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 10253106 (9.8M) [application/octet-stream]
Saving to: ‘ztm-aio-v0.1.0-generic_linux-x86_64.tar.gz’

ztm-aio-v0.1.0-generic_linux-x86_64.ta 100%[===========================================================================>]   9.78M  44.3MB/s    in 0.2s

2024-08-01 13:17:20 (44.3 MB/s) - ‘ztm-aio-v0.1.0-generic_linux-x86_64.tar.gz’ saved [10253106/10253106]

admin@ip-172-31-8-122:~$ tar xzvf ztm-aio-v0.1.0-generic_linux-x86_64.tar.gz
bin/ztm
admin@ip-172-31-8-122:~$ sudo cp bin/ztm /usr/local/bin/
admin@ip-172-31-8-122:~$ ztm version
ZTM:
  Version : v0.1.0
  Commit  : 58e91bd4eb840a453cdd7929055ab5611bc4455a
  Date    : Fri, 26 Jul 2024 14:15:04 +0800
Pipy:
  Version : 1.3.0
  Commit  : e391b8da94f619b13adf9265eb42aed3cb224cf7
  Date    : Fri, 26 Jul 2024 13:13:18 +0800
admin@ip-172-31-8-122:~$ sudo ztm start hub --names 172.31.8.122:443 --listen 0.0.0.0:443 --permit permit.json

A permit file is saved to /home/admin/permit.json

To join the mesh on an endpoint:

  1. Send the file 'permit.json' to the endpoint
  2. Execute the following command on the endpoint:

       ztm join my-mesh --as my-first-ep --permit permit.json
~~~

3. Agent-A注册到Hub-X和Hub-Y

4. 配置隧道X-A和隧道X-B用于从X和Y访问A的SSH服务

5. 关闭A的开放SSH服务
