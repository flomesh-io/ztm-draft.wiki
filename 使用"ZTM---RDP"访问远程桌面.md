RDP (Remote Desktop Protocol https://en.wikipedia.org/wiki/Remote_Desktop_Protocol) 是微软开发的远程桌面共享软件，是windows自带的远程桌面工具。RDP默认通过3389端口通讯，但是要求客户端和服务端之间直接连接。通过使用ZTM，RDP客户端和服务端可以在没有直接网络的情况下进行连接，比如出差时使用酒店wifi访问办公室的windows桌面电脑。“ZTM+RDP”的方案可以用于替代TeamView、ToDesk、向日葵等远程访问工具，该方案最大优势是安全及隐私保护。TeamView/ToDesk/向日葵等都需要用户注册并使用其SAAS服务，RPD客户端和服务端通信会经过这些SAAS服务器，存在信息泄漏可能。"ZTM+RDP" 方案完全运行在用户自己控制环境中，包括中转服务器（运行ZTM Hub）也是用户自己管理并只有自己拥有访问权，极大保护了用户隐私，提供了更高的安全能力。

本文介绍和演示如下使用场景：在咖啡厅wifi环境下使用macOS的ZTM客户端，通过ZTM远程访问办公室的windows桌面电脑RDP。在自己构建ZTM环境时，我们采用aws上的ZTM AMI，一键完成ZTM Hub的部署。过程如下：
* 在aws使用AMI部署ZTM Hub
* 在MacOS安装ZTM，并连接到ZTM Hub
* 在Windows安装ZTM，并连接到ZTM Hub
* 在MacOS的ZTM控制台配置隧道，打通MacOS到Windows的RDP连接
* 验证连接

## 1. 使用AMI部署ZTM Hub

1. 登陆aws控制台，选择“创建实例”。在这个例子中，我们选择的新加坡Region

2. 在选择AMI的时候，输入ZTM，并“搜索”，如图所示：

![1](https://github.com/user-attachments/assets/ea152d2e-38f5-4122-b115-dec84b17a031)

3. 在搜索结果页面可以看到Flomesh ZTM的AMI信息，点击"Select"按钮，如图所示：

![2](https://github.com/user-attachments/assets/7f385b51-3dc2-4781-9b7e-1833150bed7c)

4. 返回到创建实例页面后，类型默认是T3.Small，如果只是个人使用，可以选择更小的实例类型，比如T3.Micro，如图所示：

![3](https://github.com/user-attachments/assets/18004751-d1f7-43ef-bb05-25ba2ed4f6f6)

5. 点击创建实例。ZTM AMI有7天的免费时间，在7天内可以随时退订；如果想继续使用，价格是每小时1美分，aws在月账单中自动扣费

6. 实例启动后，ssh到EC2上，查看/root/.ztm/ztm-permit.json文件。这个文件包含了连接到ZTM Hub所需要的所有信息，包括密钥和Hub的地址：
~~~shell
root@ip-172-31-43-150:~# cat .ztm/ztm-permit.json
{"ca":"-----BEGIN CERTIFICATE-----\nMIICoTCCAYkCFCMS6GYjC6Yedc2xjfvFs4eJaj/OMA0GCSqGSIb3DQEBCwUAMA0x\nCzAJBgNVBAMMAmNhMB4XDTI0MDcyOTEwMTkxM1oXDTI1MDcyOTEwMTkxM1owDTEL\nMAkGA1UEAwwCY2EwggEiMA0GCSqGSIb3DQEBAQUAA4IBDwAwggEKAoIBAQC69592\nlVV+TFUOLXezcc7KUlXmpvpCH8YvnUdnwPaQTupyAMTIiIKnjOaJsZ/UlUi7aSHB\nD5cWbelOF7r1CjmyXJJhHH3kp5e8jNBt4L8+zqXoDKa0q0IhUYM1KX1+2KDuqQaF\nAndgl2O8/lFAoyib6l+wSPZKY85MIgnuvdkvMSKQyCDaOjFI9Onh3k/PeS/2uKYB\n6b6JRo35zqHSUaq4MVyRM/+THE9Tl93J2rYZffHt6D94LyZeWhkJD3mdiZOA7upU\nRxtOG0wO/DxcJ7YD9GfwDtpY7tQfUmF4VpMdsGeMK0RMn3Sb5N3nMrBwNY7MY5lF\n8T8o2xA/HIncIGvbAgMBAAEwDQYJKoZIhvcNAQELBQADggEBAChL8iGawye6hfUk\nHxtDqfCxCEK9QPttBexr0A0hYoFBbTIROQC78nkO5+0C/uhiUxqGwOhIsyBs/ilE\nQ/bPjTooq50/XooBVjz5v5YB1d0KItBSzJIBVWOVNxWBRFO6BusFRJIfqHULWjLB\nNUhq3VXJwcgTQALZKZI1SjDYhY0B/ZTaJn2mSwuBVhM4hMGxkuqI+zfUZhYrM0V8\n5VWYOrLYHMNBy+WM6dREuxPUvdNVe10f7QRJqAh8Zv7cwanwbu5xm2lX1mysSmRF\nFNbznsOzAgKV/T9oHAkdUGCGCJx+SoK+W0/HqW/qUftAmYDhvSAK+JJtVBsVp91+\nviaOEbs=\n-----END CERTIFICATE-----\n","agent":{"certificate":"-----BEGIN CERTIFICATE-----\nMIICozCCAYsCFADCU21/DU5I7rcyTXiPv+GPkNxOMA0GCSqGSIb3DQEBCwUAMA0x\nCzAJBgNVBAMMAmNhMB4XDTI0MDcyOTEwMTkxM1oXDTI1MDcyOTEwMTkxM1owDzEN\nMAsGA1UEAwwEcm9vdDCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMHm\n6p1EwERfQb6FJzuDX/mzaUdsUOW7C/jGpsmTsPyYpOhXjg/CcCD3llhGyqESJ2pi\nJD3vPfCCxCWGJ8AVvKEc3vwflfv6ym+9hgBBYP1CjqLuBp4UNq9XhSRb0RgKz9QO\nGBDxyfhWGY5YCpxb4juwWVLw9X5TTUVNIJ0ntPZUocBQ/JM76fNks0CaIxpPEkVc\nh6uUGwRCAOMb3h+7bBct/tWt7sCav7wqRjKCueuBTCO/zUhbifjAaOyg3W70VnVD\n1blKxTIMKO7NsS7gQh9mkarEdDV9v5NKkTHjsqo6F6oBKKUER7z16qikA4HrJBr2\nG31R6Uf7CIc63+9baCsCAwEAATANBgkqhkiG9w0BAQsFAAOCAQEAXpziWlO9k5Y0\nhaK+npkqCZtujY02dy1nrkwfTOOfxrvk0QiLNIp5CMGlWDS6I8o8h0a50SUQQd54\nnZXpZP++TjI/hhQShQ3cZC8KKvkP7AV6rgUWO3SpCWHLL32CeqDI5o87lvb77+Uc\n5aMDK/kol1TUN635ruC7CJCJNiy+gTjJrxdl7/DiaYsez7G30IzwV+t5qvAxoJAs\nq4QilxsLMPg/8Y3xZ7HowlLxzy3QCV1paceFedja9wxqym7se5e++lbdqYPvE9If\nuU4Rzbrj5QGnNV1WJRXlhnuNW3TO5/hHryK1wi8EHHIWyzP4Xs7yVivmOplEksXU\nYSrbdu+n+Q==\n-----END CERTIFICATE-----\n","privateKey":"-----BEGIN PRIVATE KEY-----\nMIIEvAIBADANBgkqhkiG9w0BAQEFAASCBKYwggSiAgEAAoIBAQDB5uqdRMBEX0G+\nhSc7g1/5s2lHbFDluwv4xqbJk7D8mKToV44PwnAg95ZYRsqhEidqYiQ97z3wgsQl\nhifAFbyhHN78H5X7+spvvYYAQWD9Qo6i7gaeFDavV4UkW9EYCs/UDhgQ8cn4VhmO\nWAqcW+I7sFlS8PV+U01FTSCdJ7T2VKHAUPyTO+nzZLNAmiMaTxJFXIerlBsEQgDj\nG94fu2wXLf7Vre7Amr+8KkYygrnrgUwjv81IW4n4wGjsoN1u9FZ1Q9W5SsUyDCju\nzbEu4EIfZpGqxHQ1fb+TSpEx47KqOheqASilBEe89eqopAOB6yQa9ht9UelH+wiH\nOt/vW2grAgMBAAECggEAE1/z/H/0qEBObO+YInm3mtdDA0h+8t2UTijnXIf97NeB\nzteE0e1PT/P9WVfFgn+yYY5p6ahgq4odeFRl32ssnHqqi03KqlF+bdjlrVvbCaNf\nZkdbcOs7JZ0cqCvmgjz+VEWOQQ8v67kKt67zbHk/60/tNPzvws4nD/ArfJiNm/lf\nIOd9zyprD9WKpwyaQb0ccQJFYf1rYCfIgDNn5+J3WcKUrw7/K0+OAUFgcTE8rSA+\nfV/OR/IoxR1bvEjQgkL1amoGCWIO37n+g8GjqTslWafoLU6RiP3VnwPka1ktfT7l\n9cKHnIzuTGT8svUbKxXTLLgtYKoc1TsZCi7VhxpoRQKBgQD4So+ZkMeo6nN+w4g1\nfeT+c4lKaQ6vUmD8IslrVfJl0ZrUqrxwNk1Vr9IOff3bzT5NdNVarcLyzIfGCedq\nIhuuDrvaC9bpggETatiiNYDbqQWyREGAc3teFtn//Y0jG13O0XQJ7gchXzeVvYCc\n5NG/zutXE/cxmzv8DKLoG3crLQKBgQDH7BDBr76AjRJ+QNthryAgSRvg0H6usnqM\nxpSg6BFWU0KTrJGDJCTSzh0A7uq1uJWI+EgbtcSZyABjLZreRmWyudww8f+Q807N\nmB+JQwgBPTHotzqT61DqASPelFi3nJslz/2EZHFIAzFv6hIi6rLrSH2KTlxwCwqG\nzygTbgSXtwKBgEkMHp1OY/9FIr+LpToflMxrj1ut9t0Lvm7PiTSj75GXDhc9N/1H\nbI8mEAWleZc+FfNRySdJcc5e8B8KcOPfrwcRXKD01MCUN97Pk3Z9iTCW1I8y15aD\n4yq2TGKs5OYMOhgLtTjqp3xh83SbLhw4IQWK4BAS7J/Wqfg8NbYztAoGADsef\n8YG5lq1XOag3z7/voxNkkTk4tFeTgcbIhCDD71rWaC5wz34jjsYYFNKU3XxY6bhZ\nNFs6vpevl6VudpJDwHPHGIM7fo7OO5rMcgxXkifhAbBSD09tOu98pF7ZNDHKsn/u\n4RO/4DAEPp7SWmx5b7V7OndSlCHs1EyKTO1sP38CgYAcsL4LCZ7ZlFlL038HBJCF\nezf/bmyD8hcNA2qI6NZxp4vX75i3vCLwGrh45ut8Lu9xGjq/gafVvd0E9Lz0m3+0\nZdVgDwNeDN9RBXeILePlOfWTlzDrYo88C3gujkzidibTL70OBjcrlpc+V1ZVFNb4\nojuJqro5Ue7GV4Vo9pQyrg==\n-----END PRIVATE KEY-----\n"},"bootstraps":["54.179.128.116:8888"]}
~~~

## 2. 安装macOS ZTM

在ztm 的release页面下载macOS对应的dmg文件，注意适配m1处理器或者x86处理器。比如我使用的是macair m1，所以下载这个：https://github.com/flomesh-io/ztm/releases/download/v0.1.0/ztm-app-v0.1.0-macos-arm64.dmg 。注意扩展名为.dmg的是面向图形界面用户的，扩展名为.tar.gz 是面向命令行用户的，他们的功能没有差异，用户体验上有所差异。安装后运行，如下图：

![4](https://github.com/user-attachments/assets/16b3aae1-ed4b-4965-9060-6154fa995aec)

点击加号，选择“Join Mesh”；在弹出的窗口点击右上角的"+ Join"按钮，如图：

![5](https://github.com/user-attachments/assets/d3449afa-1753-488d-8423-6051679cee12)

在添加页面中填写“Mesh Name”，这个随便填写即可。填写“Join As”，这个也是随便填写，用于标识本地所在的节点。在右侧"Permit"的位置，点击铅笔图标，输入#1.6步拷贝的ztm-permit.json的内容。填写后点击"Save"。如下图：

![6](https://github.com/user-attachments/assets/64218b01-59e2-4584-a067-3bd65cd155d7)

保存后，会在Mesh列表页显示Mesh状态是Connected，如图：

![7](https://github.com/user-attachments/assets/a0c15e82-e15d-4fc8-9b80-1c07e9433f4b)

注意"Hubs"的位置会显示一个数字，"1"表示有一个终端（EP=EndPoint）连接到了这个Hub。


## 3. 安装Windows ZTM

和安装macOS ZTM非常类似，安装windows ZTM过程简单而且直接。安装启动后，添加mesh即可。添加成功后，点击左侧Endpoints有看到两个EP连接到了Hub，如图：

![8](https://github.com/user-attachments/assets/5c17f0ed-36a7-4e54-b105-16891ed2dc2f)

## 4. 配置ZTM 隧道用于RDP连接

接下来我们在ZTM配置一个隧道。建立隧道后的两个端点（EP）就可以跨越互联网进行通信，而不需要两个EP之间有直接的网络连接。如下的操作都是在macOS上。在浏览器访问 http://127.0.0.1:7777/ ，这个地址是ztm提供的服务，在左侧菜单选择"Apps"菜单，然后点击"Tunnel"图标，如图：

![10](https://github.com/user-attachments/assets/3f7a2496-29ba-4874-8611-01ebc80ff2ae)

在Tunnel页面右上角，点击"+"，创建一个Tunnel。如图：

![11](https://github.com/user-attachments/assets/885ed40b-ef6d-4a44-902b-16bbc22bb7be)

如下图创建隧道：

![12](https://github.com/user-attachments/assets/8366021e-b5fb-4159-b1db-5f497680b535)

在ZTM中，“隧道”是一个核心的网络能力。这里详细介绍一下ZTM中“隧道”以及用处和配置。

在常规的IP网络中，如果需要从A到B建立一个网络连接，那么需要有从A到B的路由，同时B监听在某个端口。这个时候我们称为“A到B路由可达”。在真实的世界里，这种“路由可达”并不总是一个容易的事情，比如在该例子中，从咖啡店的WIFI网络到办公室桌面电脑，往往是“路由不可达”的。ZTM的核心功能之一就是解决这个“路由不可达”但仍然需要“互相访问”的问题，也就是ZTM Tunnel。

在上图的配置中，首先我们给Tunnel一个名字，配置在Metadata中，这个例子中是“office-rdp”，Protocol 我们选择TCP。

接下来我们配置Inbound。在一个ZTM网络中，任意两个EndPoint都是可以使用Tunnel互通的。比如在我们的例子里，在咖啡厅网络中的Macair可以访问办公室里windows桌面电脑；反过来，办公室的windows桌面电脑也可以访问随身携带在咖啡厅使用的Macair。当有更多设备接入同一个ZTM网络时，我们可以使用Tunnel在任意两个设备之间建立Tunnel实现连接。但是，在同一个ZTM中的任意两个设备，如果没有Tunnel就是无法通讯的。我们必须明确的在两个设备之间建立Tunnel并配置正确的访问权限才能通讯，这样做具有更好的安全特性，也是ZTM中ZT（Zero Trust）概念的体现。对于一个从A到B的Tunnel，我们称A为"Inbound"，B为"Outbound"。把Tunnel想象成一个水管，水在里边可以单向流动，那么水流入的一端就是Inbound，水流出的一端就是Outbound。

在我们的例子中，Mac这端就是Inbound，Windows这端就是Outbound。所以我们在配置中，Inbound的EndPoint，我们选择"Caishu-macair"；Outbound的Endpoint我们选择"win"。

接下来我们配置Inbound的Listens，这里是"IP:Port, IP:Port"格式，我们可以配置一个"IP:Port"就是"127.0.0.1:3390"，注意这里的IP需要是Macair这端存在的IP，通常我们用127.0.0.1或者0.0.0.0。使用127.0.0.1是更安全的，这样Macair之外的电脑是无法连接上来的。3390这个端口是我们随便选择的，只要是本地没有使用的端口就可以。并且多数情况下我们选择1024以上的端口，因为低于1024的端口需要特权才能监听。

同样我们配置Oubount的Targets参数，这个参数描述了提供RDP服务的IP和端口，在我们的例子中就是win上的3389端口。

接下来我们配置Allowed Exits和Allowed Entrances。这两个参数可以不配置，在配置的情况下，这两个参数约束了能够连接到Tunnel的EP。配置在Allowed Exists中的EP，是Tunnel允许的出口，这里我们配置的是"win"，也就是这个来自Caishu-macair的Tunnel只能从win出去。在Outbound侧，Allowed Entrances表示只有来自Caishu-macair的Tunnel才能连接到win上。可能会好奇：既然一个Tunnel已经是明确配置了从Caishu-macair到win，为什么还需要限制两端呢？这是因为我们可以在一个Tunnel上配置多个Inbound和多个Outbound的场景。假如除了Macair需要访问这个win的RDP，我还有一个thinkpad也需要访问这个win RDP，此时我可以配置两个EP。同样，在Outbound侧，也可以配置不止一个，比如除了办公室的win RDP，还有另外一个备用电脑win-backup RDP，此时就可以配置多个Outbound。多个Outbound在办公环境并不常见，但是在服务器环境是非常常见的，通常需要不止一个服务提供者，用来构建高可用和灾备方案。这两个配置项看起来有点复杂，所以对于常用的场景，只要留着他们不做任何配置就可以了，虽然这样有一点不符合"最小访问原则"。

到这里，Tunnel的配置就完成了，点击Inbound和Outbound上的对号图标，并保存。结果如下图：

![13](https://github.com/user-attachments/assets/1a93889f-22bb-4c40-90de-091ec498d526)

## 5. 验证连接

此时，我们在Macair上使用RDP客户端工具，连接127.0.0.1:3390就可以通过ZTM Tunnel连接到办公室桌面电脑的win RDP上了～如图是我使用的RDP客户端工具的配置：

![14](https://github.com/user-attachments/assets/c7b31a89-911e-41bf-9a47-57095f8cf1eb)

