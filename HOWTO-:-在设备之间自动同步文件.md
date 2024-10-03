ZTM通过内置的 Cloud Mini-App 可以实现在不同的设备间同步文件。在练习这个功能前，可以先练习这个[共享文件教程](https://github.com/flomesh-io/ztm-draft/wiki/HOWTO-:-使用ztm共享文件) 。

1. 登陆ZTM App控制台

通常来说这一步就是使用浏览器访问 http://localhost:7777/ 

![0](https://github.com/user-attachments/assets/51ad5f3a-6cfe-469c-b7ba-81cf71546308)

2. 打开Cloud Mini-App

在左侧菜单选择"Apps"，然后选择"Cloud":

![1](https://github.com/user-attachments/assets/1b191c8e-710a-4d4a-a4b0-f89bff120eca)


3. 在目录上选择 "Auto Sync" 菜单

点击打开 "Users" 目录，然后在用户（我的当前用户是root）当前目录上鼠标右键点击，在弹出菜单中选择 "Auto Sync":

![2](https://github.com/user-attachments/assets/05e9a77c-f62f-4ec8-96ff-1a4de6c01da7)

![4](https://github.com/user-attachments/assets/e7cfd4e7-5813-4047-bf0d-ac04aaec3f34)

4. 设置自动同步

在弹出窗口中，左侧选择要接收文件的设备，例子中是 "cai-iphone" ；右侧选择 "Download" 。这样 root 用户在任何设备上传的文件，都会同步到 root 用户的手机上：

![5](https://github.com/user-attachments/assets/481a5e4b-b406-46ec-888c-f64abbbb48c1)

![6](https://github.com/user-attachments/assets/e94115eb-0c90-4e38-b137-016470dad967)

保存同步配置后，ZTM App会在后台自动从 root 用户不同设备共享的文件下载到 root 用户的 iphone 中。

5. 在 iPhone 验证

在 iPhone 的文件管理器中查看同步过来的文件：

![7](https://github.com/user-attachments/assets/2dcec3d5-3f79-4a44-a61f-cc7e89398143)

 ***对于如上的同步设置，在CLI也可以用 "ztm cloud mirror" 命令进行配置***，比如：

~~~bash
caishu@caishu-macair4 ztm % ztm cloud mirror /users/root --download
Endpoint: cai-macair (8f0c306b-1d3b-4a22-b32b-8728f9e9afb0)
Pathname: /users/root
Auto-downloading: on
Auto-upload: off
~~~
