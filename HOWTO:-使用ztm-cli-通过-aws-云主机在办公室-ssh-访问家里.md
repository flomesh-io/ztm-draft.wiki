## ztm cli 简介 
ztm 最新提交支持了一个新的功能 -- 命令行工具，称为 `ztm cli` 。目前该功能计划在 Release 0.0.3 中发布，早期用户可以自己编译来尝试这个功能。

ztm 是 all-in-one 打包模式，所有需要的资源都在编译后的可执行文件中。如果采用编译的方式，这个可执行文件就是 [ztm-source]/bin/ztm 。如下演示如何通过一个aws云主机打通家里和办公室网络，在办公室 ssh 访问家里主机。

## 操作过程

1. 申请一个aws ec2 云主机。为了配置和描述简单，我们给这个云主机一个域名 demo.icurl.io 。把ztm可执行文件放到/usr/local/bin/目录中

2. 调整云主机的安全策略，开通8888端口。（ztm hub 也可以不运行在8888端口，比如标准443端口，但是绑定低端端口需要特权用户操作。出于安全考虑，ztm hub默认运行在8888端口)

3. 在云主机启动 ca 进程。我习惯于使用 screen 来运行
~~~bash
admin@ip-172-31-26-200:~$ ztm run ca
2024-05-20 22:47:01.223 [INF] [listener] Listening on TCP port 9999 at 0.0.0.0
~~~

4. 在云主机启动 hub 进程
~~~bash
admin@ip-172-31-26-200:~$ ztm run hub
  hub
  agent
MIICoTCCAYkCFHACpkrW9ZY15NB8TiagkLakGbtcMA0GCSqGSIb3DQEBCwUAMA0x
CzAJBgNVBAMMAmNhMB4XDTI0MDUyMDIyNDcwMVoXDTI1MDUyMDIyNDcwMVowDTEL
MAkGA1UEAwwCY2EwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQCkVbdN
kEQ8sFjvdI2/t03ZcO1lXchQzYBVbaV8e/oe1YcA7z6jyiqaDJIP0MnVapcTZz9q
y3khxvQsEe+UU2Xu78Gq/7afLUpKSBSvnPyD5h240Xtpc2QWxq9DHwHrpnv6ZVvp
nQ8vEswX+ETuGofcO9LJcIdBFUU/EnWYsNyjWSmUkr8W46lscZRKdPhvRbKeEai9
8yy5waG3nvKuy4VwofiMTiUVzl9BL8kOv+79580YodsZkFuMUIdw4Z7zoCRvX6a5
TKcf6IF2qhnUTzTF9rX3OnwSvn4j9MhxW4wh/6a/qbIRenxM9ujDpQRaSh1Mu44b
WoxzPLELkse8BYZDAgMBAAEwDQYJKoZIhvcNAQELBQADggEBAJlCqqaLodROX4PL
tvY3jPxi4Ntu9rVpFQxA+c+v1oroK0sUiyVZ0jVb72xRVfnV+Jf9Q86AMEfPowDQ
AynzqlcSVPBVmQ7DPtGybJURRljKzvyLg9xGxhuM0GfZMIZ5ZQpm1fe/PkT9R60T
P8TRDSVKRGjHACIsnR/TDvOmcUhh6eYiM/8mE4QJDI0YBECPkc4fNNOb/4w7dQ4K
/6RcbbbQbqQoPdYVMvMQARFxHGLoJOvJb7Jl2VI7fk5rA6c0fGnhm/T86a2EdumA
mz85hJXRB8qKuYqyfXBfpstCCF0N4kq2jyX3Z4x8zUHJxDAfrRHvjFn58Cqv/CH7
zobC6C0=
-----END CERTIFICATE-----

===============
Hub certificate
===============
-----BEGIN CERTIFICATE-----
MIICoDCCAYgCFHHPSHJYIMJmlpGJVhP0psOD7LxBMA0GCSqGSIb3DQEBCwUAMA0x
CzAJBgNVBAMMAmNhMB4XDTI0MDUyMDIyNDcxMloXDTI1MDUyMDIyNDcxMlowDDEK
MAgGA1UEAwwBMDCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAJfpsRB2
7QDp1r58w8YEYkA2dbIfi7g/j9LDF3b0YR9a2AVwszVUwu/nqFuVFI0s4dUIUWuO
KlNQdg1nUbHh6+Gmc6MgVmt/aNd/0PDF8eLH9Bi9BLLyJpcicDsUJDrmUnVpDcAW
adpKHHsCoDy/ZhPv9Rnhy/0qEGYSNi/vo+7V8SXJYDeL+gPbhh05jXpDkaTXHo7j
+6CimdS7TjG0VzzhAhzbyfwf1x6dN/t4CxaDkYvUvaGxLHNJc2L6i05BKUzvdlz0
QDJtQKGpWYeiKdvTxLHGWglxndFD5vSY3AGOk5dHYkvsbbN6UOm10IK7+FrAaHRs
YOmshd9LYy0sntkCAwEAATANBgkqhkiG9w0BAQsFAAOCAQEASkcGAS0Qsq3RhIOB
Ph2vSzXuq+2YFMR5wjAmzc/dcNGCWisyqR/zXkyRu3P0o3RvZsG5J0UxQqymgXOR
1fw1ad1XlN0P2eKKlJ8WCnFvH163b8eh4gSyEvhaKjIcKYWAWAnXJ6Y/uagG8I0z
zcIHwCh/oyLEwZqdBYP+1XqJng8xgL7YSOh6gSMrWz7Vxp86ZVgrLBUoOhOHScCC
00xer93C9rdpen1PXGwF8Sho3iDjPy8MfU3xsPAntiD+0CdX5Iwx0bAqEIlK7VAQ
xNffLmeYWB+o1ZffTYy9kvmmJJrTdnxGbpx9VCrmHp++o8PYv7Pu4Lf+Wcqb+INm
wHC1Ng==
-----END CERTIFICATE-----

2024-05-20 22:47:12.222 [INF] [listener] Listening on TCP port 8888 at 0.0.0.0
2024-05-20 22:47:12.224 [INF] Hub started at 0.0.0.0:8888
~~~

5. 在云主机上添加一个用户，名称为“home-agent"：
~~~bash
admin@ip-172-31-26-200:~$ ztm invite home-agent --bootstrap demo.icurl.io:8888 > home-agent.json
~~~

6. 在云主机上添加一个用户，名称为“office-agent":
~~~bash
admin@ip-172-31-26-200:~$ ztm invite office-agent --bootstrap demo.icurl.io:8888 > office-agent.json
~~~

7. 下载 home-agent.json 到家里主机上，并在家里主机上启动 ztm agent 和导入这个json。ztm 可执行文件是跨系统的，因此可以在linux / windows / macOS 上运行ztm agent，命令是完全一样的。我的主机是 macOS 
~~~bash
caishu@caishu-macair4 ztm % ztm run agent &
caishu@caishu-macair4 ztm % ztm join demo-icurl --as home-agent --permit home-agent.json
~~~

8. 参考 #7 步骤，下载 office-agent.json 到办公室主机上，启动ztm，导入 office-agent.json ：
~~~
ztm run agent &
ztm join demo-curl --as office-agent --permit office-agent.json
~~~

9. 作为演示，我们把家里的 22 端口（sshd服务）做成服务，使得我可以在办公室用 ssh 远程访问家里 macos （在家里执行如下cli命令）: 
~~~
ztm create service 'tcp/home-sshd' --host 127.0.0.1 --port 22
~~~

10. 在办公室主机把上一步的服务映射到本地（创建一个ztm port) ：
~~~
ztm create port 'localhost/tcp/22222' --mesh demo-icurl --service 'tcp/home-sshd'
~~~

11. 验证。在办公室主机ssh访问本地2222端口就可以登陆家里macos主机了：
~~~
ssh -p 22222 caishu@localhost
~~~

## 结论

到这里，我们使用 ztm cli 打通了家里和办公室主机通讯，使得可以在办公室访问家里的sshd服务。整个过程包括了如下的步骤：
1. 创建云主机，安装ztm
2. 修改云主机安全策略，打开8888端口
3. 在云主机上启动 ca 和 hub 服务
4. 在云主机上通过 `ztm invite` 命令为家里主机和办公室主机创建所需的配置文件
5. 在家里主机和办公室主机通过 `ztm join` 命令导入配置文件，完成“加入mesh”
6. 在家里主机使用 `ztm create service` 命令创建(注册) home-sshd 服务
7. 在办公室主机使用 `ztm create port` 命令创建 port 指向 home-sshd 服务