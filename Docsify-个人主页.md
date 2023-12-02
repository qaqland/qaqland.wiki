之前的个人主页是 mdBook 做的，期间修改 GitHub Action 导致很多麻烦，再加上后来的后来内容逐渐解耦：

* BusyBox 的内容转移到 TiddlyWiki
* 博客转移到 hashnode
* 发病转移到 WriteFreely
* 个人主页就放个人介绍和网址就好。

选择了 Docsify 因为不需要构建，本来也就一个 `README.md`。关闭了侧边栏之后宽度不顺眼，开始动手改。

首先考虑直接修改 `content` 的 `css::left`，让有没有打开侧边栏时都保证左边的距离，但是考虑到手机等设备也需要访问就作罢——手机访问默认是没有侧边栏的，而电脑有。

去看这部分的逻辑处理，源码里对手机的支持又分了两种，`css` 和 `js` 各判断了一次，其中 `isMobile` 这个函数写的非常不优雅，看起来是我都不一定会写的函数，这让我有点小失望。

之前看过 mdBook 的源码，Docsify 的处理基本相同（没想到大家都是这样做的）：侧边栏和内容区都在左边开始摆放着，侧边栏关闭就是把它 `tranx` 到左边看不到的区域，侧边栏打开就是内容区的 `left` 增加一个侧边栏宽的距离。

`render` 与 `toggle` 不在一个位置，尝试使用自己做插件 hook 但效果不好。`content` 的 `left` 不好修改，注意力转向它的子节点有个叫 `id="main"` 的元素，加上宽度尝试下：

```css
#main {
    width: 768px;
}
```

效果非常好，而且由于它本身的 `class="markdown-section"` 有个属性 `max-width: 80%;` 让我不用再去关心移动端等小屏幕的尺寸问题，嗯它还有个居中，刚好我也不用写了。

从 TailwindCSS 毛来的字体，加大一丢丢 `h1` 元素的字号，完成，收工！

```yaml
font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
```