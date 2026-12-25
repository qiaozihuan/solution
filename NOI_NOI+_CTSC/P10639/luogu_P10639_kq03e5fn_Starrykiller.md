> 选自 数据结构做题记录 **LXIV**。

Segbeats 板子题。我们维护区间的

- $\mathrm{mx},\mathrm{secmx},\mathrm{mxcnt}$：最大值，严格次大值，最大值的个数；
- $\mathrm{mn},\mathrm{secmn},\mathrm{mncnt}$：最小值，严格次小值，最小值的个数；
- $\mathrm{sum}$：区间和。

以区间 chmax $v$ 为例，当当前区间完全包含询问区间时：

- $v\le \mathrm{mn}$：无事可做，直接返回；
- $\mathrm{mn}\lt v\lt \mathrm{secmn}$：直接修改 $\mathrm{mn}$ 即可；
- $\mathrm{secmn} \le v$：递归处理。

chmin 同理，对于 add 操作只需要维护一个 lazytag 即可。

需要注意的是，本题中同时有 chmax 和 chmin 操作，对于区间内只有 1~2 个本质不同的数的时候，需要特别处理一下。

同时需要注意 pushdown 时各个 tag 的顺序。

然后就做完了，[代码](https://www.luogu.com.cn/paste/63ppl9v5)很好写。时间复杂度可以证明是 $\Theta(m\log^2 n)$ 的。
