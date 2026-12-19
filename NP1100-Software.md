# NP1100

```log
	                   _      _      __       __     
	                 /' \   /' \   /'__`\   /'__`\   
	  ___    _____  /\_, \ /\_, \ /\ \/\ \ /\ \/\ \  
	/' __`\ /\ '__`\\/_/\ \\/_/\ \\ \ \ \ \\ \ \ \ \ 
	/\ \/\ \\ \ \L\ \  \ \ \  \ \ \\ \ \_\ \\ \ \_\ \
	\ \_\ \_\\ \ ,__/   \ \_\  \ \_\\ \____/ \ \____/
	 \/_/\/_/ \ \ \/     \/_/   \/_/ \/___/   \/___/ 
	           \ \_\                                 
	            \/_/                                 
```

# Boot log

Serial console capture of a normal system boot (bootrom -> U-Boot 1.1.6 ->
Linux 2.4.20-celf3 -> yaffs2 rootfs -> OPie desktop), from a QEMU session
with the V3.3.74 firmware:

[qemu-uart-boot.log](https://opennoah.github.io/assets/NP1100/qemu-uart-boot.log)

The raw capture contains GBK text and NUL bytes.

# Firmware

Field | Value (V3.3.74 package)
---|---
软件版本 (software version) | V3.3.74 20091014
数据版本 (data version) | V3.3.73 20081222
U-Boot | 1.1.6 (Oct 12 2009), board "Ingenic PAVO"
Kernel | Linux 2.4.20-celf3 (gcc 3.3.1)
Console | ttyS0, 57600n8
Root filesystem | yaffs2 on mtd3 (read-only), settings on mtd4 (read-write)

The 产品信息 (product info) app shows the versions above; see \
[NP1100-Gallery](NP1100-Gallery).

# Desktop

The OPie desktop of the "np1000" family, with app categories \
switched by the menu bar:

- **学习** — study apps (12 in the V3.3.74 base): 图形计算, 同步学习,
  多科助考, 名校课堂, 口袋英语, 视频教学, 英语阅读, 智能背单词,
  趣味背单词, 影音互动, 听说全能, 造句高手
- **工具** — system tools (11): 资源管理, 系统设置, 密码设置, 声音设置,
  TTS设置, 开机设置, 手写设置, 笔点校正, 时间设置, 系统工具, 扩展应用

Other apps include 诺米团特刊 (a magazine app with a 目录/contents page
and per-column pages) and the 搜学王 branded splash shown at boot. \
Qtopia restores the last-open windows at boot, so the guest opens \
directly into the last used app.
