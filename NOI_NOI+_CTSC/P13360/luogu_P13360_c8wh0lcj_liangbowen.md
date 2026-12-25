一眼题。尝试打表，将样例 3 放进 Graph Editor 得到

![](https://cdn.luogu.com.cn/upload/image_hosting/m9y9ij9i.png)

（用了一个小技巧，[Graph Editor](https://csacademy.com/app/graph_editor/) 中点击 Config，点击 Run Command 中的 Arrange as Tree 按钮就可以将图展示为树的形式。但这有一个不为人知的作用，就是可以分离连通块。）

所以这个题就是诈骗题，精细处理一下边界，**所有大于 $\left\lfloor\frac n2\right\rfloor$ 的质数都是孤立的，而其他点都全部连通**。

对着证明是简单的，因为 $x$ 是 $y$ 整数倍，$x\ne y$，那么要求 $x\ge 2y$，所以 $>\left\lfloor\frac n2\right\rfloor$ 的点之间都不可能存在边；而 $\le\left\lfloor\frac n2\right\rfloor$ 的任意点 $u$ 有路径 $u\to 2u\to 2$，所以它们内部都是连通的；最后考察 $u\le\left\lfloor\frac n2\right\rfloor$ 与 $v>\left\lfloor\frac n2\right\rfloor$ 的点之间的边，显然没有边当且仅当 $v$ 是质数。整合一下得到上述结论。$\square$

剩下的 dirty work 没啥意思，不写了，反正就是分段打表（用区间筛）求出大于 $\left\lfloor\frac n2\right\rfloor$ 的非质数的 $\sum x$ 与 $\sum x^2$ 然后随便怎么拆拆贡献~

upd：打表程序打 5e7，如果太大（1e8）可能会像我一样 qoj 1.8s AC 但是洛谷笨蛋机子 TLE。
