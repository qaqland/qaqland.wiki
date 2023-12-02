## 自定义分辨率

便携屏分辨率 1920x1280，现有 Modes 没有这个选项

**1. 修改 grub** (Optional)

```diff
+GRUB_GFXMODE=1920x1280x32
```

`grub-mkconfig` 生成对应文件重启略

**2. 使用 wlr-randr 自定义 mode**

```bash
wlr-randr --output HDMI-A-1 --custom-mode 1920x1280 --scale 2
```

## Foot 终端

### 字体

~~官方文档没看懂~~ https://codeberg.org/dnkl/foot#user-content-fonts

```bash
cd /usr/share/font/xxx
fc-query -b mono <TAB>     # 获取字体名称
hx ~/.config/foot/foot.ini
```

### 主题

https://codeberg.org/dnkl/foot/src/branch/master/themes/nord

## PipeWire

// 待学习

* https://wiki.alpinelinux.org/wiki/PipeWire
* https://zh.wikipedia.org/wiki/PipeWire
* https://lwn.net/Articles/847412/

## 启动脚本

// 复制的，待学习

```bash
#!/bin/bash

session="$1"
if [[ "$session" = "" ]];
then
	session="sway"
fi

export MOZ_ENABLE_WAYLAND="1"
export MOZ_DBUS_REMOTE=1
export XDG_CURRENT_DESKTOP=sway
export XDG_SESSION_TYPE=wayland
export QT_QPA_PLATFORM="wayland-egl"

/usr/libexec/pipewire-launcher

dbus-run-session $session
```