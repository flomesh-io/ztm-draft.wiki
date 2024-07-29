RDP (Remote Desktop Protocol https://en.wikipedia.org/wiki/Remote_Desktop_Protocol) 是微软开发的远程桌面共享软件，是windows自带的远程桌面工具。RDP默认通过3389端口通讯，但是要求客户端和服务端之间直接连接。通过使用ZTM，RDP客户端和服务端可以在没有直接网络的情况下进行连接，比如出差时使用酒店wifi访问家里的windows桌面电脑。“ZTM+RDP”的方案可以用于替代TeamView、ToDesk、向日葵等远程访问工具，该方案最大优势是安全及隐私保护。TeamView/ToDesk/向日葵等都需要用户注册并使用其SAAS服务，RPD客户端和服务端通信会经过这些SAAS服务器，存在信息泄漏可能。"ZTM+RDP" 方案完全运行在用户自己控制环境中，包括中转服务器（运行ZTM Hub）也是用户自己管理并只有自己拥有访问权，极大保护了用户隐私，提供了更高的安全能力。

本文介绍和演示如下使用场景：在咖啡厅wifi环境下使用macOS的ZTM客户端，通过ZTM远程访问家里的windows桌面电脑RDP。在自己构建ZTM环境时，我们采用aws上的ZTM AMI，一键完成ZTM Hub的部署。过程如下：
* 在aws使用AMI部署ZTM Hub
* 在MacOS安装ZTM，并连接到ZTM Hub
* 在Windows安装ZTM，并连接到ZTM Hub
* 在MacOS的ZTM控制台配置隧道，打通MacOS到Windows的RDP连接
* 验证连接

## 1. 使用AMI部署ZTM Hub

## 2. 安装macOS ZTM

## 3. 安装Windows ZTM

## 4. 配置ZTM 隧道用于RDP连接

## 5. 验证连接
