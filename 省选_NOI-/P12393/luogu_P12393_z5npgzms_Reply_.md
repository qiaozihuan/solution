~~倍增是绝对不会的，只能硬上数据结构了。~~

### Sub1

预处理 lca，枚举所有点，复杂度 $n^2$。

### Sub2

是链，答案可能是到根方向或到叶子节点方向都可以。

### Sub3

观察到没有 $t$ 的限制，故直接输出到点 $x$ 的最长距离即可。

### Sub4

离线操作，在 dfs 的时候处理询问。

在 dfs 中记录 $u$ 的祖先 $v$，$v$ 的子孙中在非 $u$ 子树中离其最远的点的 $dep$ 为 $md_v$。

令某个点 $u$ 的祖先为 $v$，那么其产生的答案为 $dep_u-dep_v+ \min (t,md_v-dep_v)$。

权值线段树维护 $dep_v$ 的最小值和 $md_v-2\times dep_v$ 的最大值，但还要注意**回溯**的时候把修改撤掉。

[Code](https://www.luogu.com.cn/paste/4ifdajwc)

### Sub5

单点修改，便可将线段树改为主席树，还不用回溯，方便许多。

[Code](https://www.luogu.com.cn/paste/1g72eamz)

马蜂很丑请见谅。
