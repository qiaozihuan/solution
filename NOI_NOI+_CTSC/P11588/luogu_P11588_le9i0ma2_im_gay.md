> 规定本文字符串下标从 $1$ 开始，下文记 $c = |P|$ 表示颜色。

对于本质不同子序列问题，我们考虑 **最小表示**。

具体地，我们计数一个子序列，当且仅当 **不存在本质相同子序列的下标字典序小于该子序列**。通俗来讲，就是 **不能通过把某些字符左移获得本质相同子序列**。我们在 dp 时需要注意这一点。

括号序列常用的思路就是区间 dp。先尝试 $f_{l,r}$ 表示 $[l,r]$ 区间合法本质不同子序列数量，且要求 $s_l,s_r$ 选中且匹配。再用 $g_{l,r}$ 表示 $[l,r]$ 区间合法本质不同子序列数量，且要求 $s_l,s_r$ 选中。

以下只考虑对 $l,r$ 合法状态的转移。

转移需要分 $l,r$ 是否匹配。当 $l,r$ 匹配，枚举内部区间 $[x,y]$ 有

$$f_{l,r} = [\text{pre}(r)<l] + \sum_{l < x < y < r} g_{x,y}$$

其中 $[\text{pre}(r)<l]$ 表示子序列下标仅 $\{l,r\}$。这样转移有一个问题：不一定是最小表示，需要要求 $x,y$ 不能向前调整。

我们记 $\text{pre}(u)$ 表示和 $u$ 字符、颜色完全相同的前一个字符所在位置，则重写转移

$$f_{l,r} = [\text{pre}(r)<l] + \sum_{\substack{l < x < y < r \\ \text{pre}(x) < l, c_x \ne c_l \\ \text{pre}(r) < y, c_y \ne c_r}}g_{x,y}$$

当 $l,r$ 不匹配时，枚举和 $l$ 匹配的左括号 $x$，再枚举 $x$ 后右括号 $y$：

$$g_{l,r} = f_{l,r} + \sum_{\substack{l<x<y<r \\ \text{pre}(y)<x, c_x \ne c_y }} f_{l,x}\cdot g_{y,r}$$

注意这里 $g$ 的定义是 **不一定匹配**，所以 $f_{l,r} \subset g_{l,r}$。另外一些条件没有被加入（比如 $c_x \ne c_l$）是因为在 $f_{l,x}/g_{y,r}$ 中已经被处理过了。

这样时间复杂度是 $\mathcal O(n^4)$。

---

考虑优化和式。对于 $f$：

$$f_{l,r} = [\text{pre}(r)<l] +  \sum_{\substack{y=\max(l+2,\text{pre}(r)+1) \\ c_y \ne c_r}}^{r-1}\sum_{\substack{l<x<y \\ \text{pre}(x)<l \\ c_x \ne c_l}} g_{x,y}$$

我们把最后一个和式预处理出来，记作 $h(l,y)$ 即可。这样是两遍 $\mathcal O(n^3)$。

对于 $g$：

$$g_{l,r} = f_{l,r} + \sum_{l<x<r-1} f_{l,x} \cdot \left( \sum_{\substack{x < y < r \\ \text{pre}(y)<x \\ c_x \ne c_y}}g_{y,r}\right)$$

哎，后面这个式子不就是 $h(x,r)$ 吗。这样我们就做到了时间复杂度 $\mathcal O(n^3)$。

答案是 $\sum_{\text{pre}(l)=0}\sum_{r>l}g_{l,r}$，注意这里并不必要钦定 $r$ 的位置。
