up：修改了一些错误。

这个题可以单侧递归线段树。

我们在线段树结点上至少要维护前缀最大值之和、前缀最小值之和、答案。

前两者简单，考虑维护答案怎么办，记结点 $u$ 的答案为 $\mathrm{ans}_u$。

写成 $\mathrm{ans}_u=\mathrm{ans}_{\mathrm{ls}(u)}+\mathrm{sol}(\mathrm{rs},\max_{\mathrm{ls}},\min_{\mathrm{ls}})$。

其中 $\mathrm{sol}(u,x,y)=\sum_{i=l}^{r}\max\{\max_{j=l}^{i}a_j,x\}\times \min\{\min_{j=l}^{i}a_j,y\}$。其中 $[l,r]$ 是 $u$ 对应的线段树结点。

要计算 $\mathrm{sol}(u,x,y)$，可以讨论情况：

1. $x\ge \max_{\mathrm{ls}},y\le \min_{\mathrm{ls}}$：显然在前半边中，前缀最大值取到 $x$，前缀最小值取到 $y$。那么此时 $\mathrm{sol}(u,x,y)=\mathrm{len}_{\mathrm{ls}}\times x \times y+\mathrm{sol}(\mathrm{rs},x,y)$。
2. $x< \max_{\mathrm{ls}},y\le \min_{\mathrm{ls}}$：显然在前半边中，前缀最小值取到 $y$。那么此时对于前半边求出 $t=\sum_{i=l}^{r}\max\{\max_{j=l}^{i}a_j,x\}$ 即可，这就是最简单的单侧递归形式，单次复杂度为 $\mathcal{O}(\log n)$。此时 $\mathrm{sol}(u,x,y)=t\times y+\mathrm{sol}(\mathrm{rs},\max_{\mathrm{ls}},y)$。
      
3.  $x\ge \max_{\mathrm{ls}},y> \min_{\mathrm{ls}}$：此时与 2. 同理。
4.  $x< \max_{\mathrm{ls}},y> \min_{\mathrm{ls}}$：区间后半边的贡献就是 $\mathrm{ans}_u-\mathrm{ans}_{\mathrm{ls}}$。于是可以直接得到 $\mathrm{sol}(u,x,y)=\mathrm{sol}(\mathrm{ls},x,y)+\mathrm{ans}_u-\mathrm{ans}_{\mathrm{ls}}$。

容易发现情况 2. 或情况 3. 均可以直接在 $\mathcal{O}(\log n)$ 的复杂度内求解并继续递归，所有情况只会向单侧递归，故我们可以在 $\mathcal{O}(\log^2 n)$ 的时间复杂度内求出 $\mathrm{sol}(u,x,y)$。

修改是简单的，维护一些标记即可。

于是整个问题容易在 $\mathcal{O}\big(q \log^3 n+n \log^2 n\big)$ 的时间复杂度内解决。空间复杂度为 $\mathcal{O}(n)$。
