# CUPS Printer Driver for Brother DCP-7080D

针对大陆特供 Brother DCP-7080D 型号单色激光打印机的 CUPS 驱动程序的修正。

Patch and fixes for CUPS Driver for Brother DCP-7080D the monochrome laser printer specifically sold in Mainland China.

低价捡的二手机器（）

# Offcial Source

你需要先安装这两个驱动包：LPD wrapper 和 CUPS wrapper

You have to install these two drivers: LPD wrapper and CUPS wrapper

[Get the drivers from Brother Support](https://support.brother.com/g/b/producttop.aspx?c=cn_ot&lang=en&prod=dcp7080d_cn)

具体更正请自行使用 `diff` 比较此仓库查阅。

Check the fixes and changes yourself via `diff` this repository.

## 啊我操了！

这 Perl 代码太难评了：设计好的路径不去用，拿到路径填填补补，又用正则改回去，是员工给自己找活干吗？

`BASEPATH` 都定好了是 `/opt/brother/Printers/DCP7080D`，你都知道型号了直接用 `/opt/brother/Printers/${PRINTER}/lpr/filter_br${PRINTER}` 代换掉就完了呗，还要玩一遍正则表达式去拿 `$PRINTER`，给自己玩死了还得用户自己花时间折腾。😅

## My printer machine is `aarch64/arm7/armhf/riscv64/mips64` but not `i386`！

我从二手市场淘了一台十几块钱的机器来跑 CUPS。
但它不是 `x86`！😭

孩子们，`qemu-user-static` 来救你们了～

For running a CUPS server, I purchased a machine from 2nd-hand market for 2 bucks.
But sadly it's not a `x86` machine! 😭

Boys, `qemu-user-static` comes here to save your life~

```bash
podman pull --arch i386 debian:bookworm
podman run -it --rm --name deb debian:bookworm /bin/bash

podman cp deb:/lib/i386-linux-gnu /lib/
ln -s /lib/i386-linux-gnu/ld-linux.so.2 /lib/
```

这真的有用，孩子们，骗你是小狗。

## Wireless Printer? IPP Everywhere!

有群友问我：你为什么不买一台支持 Wi-Fi Direct 的打印机？

马个比！这种设计简直就是一坨史！
谁要一台必须得断开室内的网，然后单独连接到另一个 Wi-Fi 的打印机？！

放着通用标准不用，还要去配合厂商的私有协议，这不是傻逼是什么？

孩子们，`avahi-daemon` 你们打开了吗？给你看看我的 ♥️ `cupsd.conf`

记得 `Allow from all` 和 `DefaultEncryption Never` 可以免去认证和加密的烦恼。

Somebody on IRC asked me: why not purchase a printer that support Wi-Fi Direct printing?

Well that's totally a garbage design:
Who needs a printer that you must disconnect from your Wi-Fi and connect to another one?!

Pay attention on OEMs proprietory protocols and put commonly used standards away?
What else could he be beyond an idiot?

Has your `avahi-daemon` enabled on your Armbian? I gonna show you my~ `cupsd.conf`

Remember: More settings brings LESS trouble :)

### 设置完成之后，你的 Android 打印服务就会认出你机器上的所有打印机！

### After settings done, your Android Printing Service will recognize all the printers connected on your machine!

```
# Listen on all networks
Port 631
Listen /run/cups/cups.sock

DefaultEncryption Never

# Discovery through Avahi Daemon! Your Android phones will like it :)
Browsing Yes
BrowseLocalProtocols dnssd

# At least to protect your daemon configurations
DefaultAuthType Basic

# Nobody doesn't need it
WebInterface Yes

# Timeout after cupsd exits if idle (applied only if cupsd runs on-demand - with -l)
IdleExitTimeout 60

# Allow from ALL!
<Location />
  Order allow,deny
  Allow from all
</Location>

# Allow from ALL!
<Location /admin>
  AuthType Default
  Require user @SYSTEM
  Order allow,deny
  Allow from all
</Location>
```

```bash
systemctl restart cups
```

## 我操，🧊！

啊～你已经是一个会自己动手的宝宝了。

Now you can do it with your own hand~
