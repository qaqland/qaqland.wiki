选择 fish 因为既想要高级的现代体验又不想给 bash 或者 zsh 装插件

## ENV

// 待学习

## fish_trace(debug)

开启 fish_trace 展示详细执行情况，可以观察到具体 shell 的展开与调用、执行

需要设置环境变量开启，非空是开 `set fish_trace on`（`set fish_trace` 关掉）

```bash
$ cc -o display-test main.c -DVERSION="0.0.1" $(pkg-config --cflags --libs sdl2)
-> pkg-config --cflags --libs sdl2
> cc -o display-test main.c -DVERSION=0.0.1 '-I/usr/include/SDL2 -I/usr/include/directfb -D_REENTRANT -lSDL2'
main.c:1:10: fatal error: SDL_events.h: No such file or directory
    1 | #include "SDL_events.h"
      |          ^~~~~~~~~~~~~~
compilation terminated.
```

## pkg-config

```bash
cc -o display-test main.c -DVERSION=\"0.0.1\" `pkg-config --cflags --libs sdl2`
```

```fish
cc -o display-test main.c -DVERSION=\"0.0.1\" $(pkg-config --cflags --libs sdl2 | string split -n " ")
```

1. fish 不支持 `` 包含的子进程调用
2. 需要把传来的大字符串分解为单独的字符串

https://fishshell.com/docs/current/faq.html#my-command-pkg-config-gives-its-output-as-a-single-long-string