最简单的Trojan一键脚本，效率高/速度快/延迟低，系统支持centos7 + / debian9 + / ubuntu16 +，完美支持tls1.3，个人体验速度和延迟都缩短v2ray + ws + tls1.3，本次的trojan一键脚本使用了官方编译的二进制文件，构造非常快速和简单。脚本中集成了Trojan的Windows客户端，自动配置证书及启动脚本，安装完成直接下载客户端即可。

本文原创发布于atrandys.com，任何转发不注明出处者都是小偷。

系统要求及脚本介绍

1，系统支持centos7 + / debian9 + / ubuntu16 +

2，域名需要解析到VPS并生效。

3，脚本自动续签https证书

4，自动配置伪装网站，位于/ usr / share / nginx / html /目录下，可自行替换其中的内容

5，请不要在任何生产环境中使用一键脚本，此条适用于本站所有脚本，专门用于科学上网的VPS可以随意使用。

6，trojan不能用CDN，不要开启CDN

7，如果您在用谷歌云，阿里云等产品的时候，需要在控制台开放80、443端口。

一，使用一键脚本安装复制以下命令在VPS中执行，选择安装trojan，然后输入解析到VPS的域名并回车（不要带http：//，只输入域名，例如atrandys.com或xxx.atrandys。 com），开始安装，然后等待安装完成即可。

注意：如果提示SELinux状态问题，请按要求输入Y重启VPS，然后再执行本脚本，否则可能https证书申请出错

curl -O https://raw.githubusercontent.com/DuoBaoX/trojan/master/trojan_mult.sh && chmod + x trojan_mult.sh && ./trojan_mult.sh

另外建议安装bbr，进行网络共享，以下脚本安装，建议用原版bbr加速，不多余述了

cd / usr / src && wget -N --no-check-certificate“ https://raw.githubusercontent.com/DuoBaoX/Linux-NetSpeed/master/tcp.sh ” && chmod + x tcp.sh && ./tcp .sh

二，下载Windows客户端安装完成后，会展示一条下载地址，复制地址，并下载下来即可。

如果你真的忘记下载了，那么进入/ usr / share / nginx / html /目录下，找到一个乱码文件夹，进入会见客户端文件，使用sftp下载下来即可。