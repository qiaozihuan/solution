## 思路分析

普通莫队的实现就是询问区间依靠 $l,r$ 指针反复横跳。他要求我们能够在较优的时间复杂度内（一般为 $O(1)$）用 $[l,r]$ 的答案及状态转移出 $[l\pm1,r]$ 或 $[l,r\pm1]$ 的答案及状态。这时候，我们通过一定的方式找到一个较优的询问序列，使得其左右横跳的次数较为少。

重排询问：首先我们先这 $n$ 个点顺序平均分成 $\sqrt n$ 个块，然后询问间排序时以左端点所在的块编号为第一关键字，右端点为第二关键字。这时候，右端点右移距离不超过 $n\sqrt n$，左端点移动次数在 $m\sqrt n$ 的级别控制内。于是总复杂度在 $O((n+m)\sqrt n)$。

但是有的题只支持快速的转移到 $[l-1,r]$ 或 $[l,r+1]$。这时候，回滚莫队就派上了用场。

问题很简单，有的信息在增加或删除的时候很难在一个能接受的时间复杂度内处理出来。于是，我们就只让他扩展。

具体的，我们暴力处理完块内的询问后，块间的我们让他的左端点固定在 $block_r+1$ 的位置，保持右端点单增，每到一个询问，记录当前的状态，让左端点扩展，到之后记录答案，然后利用记录的状态等信息快速滚回到 $block_r+1$。

换言之，我们尽可能优先利用 $[l,r]$ 到 $[l,r+1]$ 的转移，在此基础之上利用块长的小数量级暴力契合左边界。

因此，时间复杂度保持在了 $O((n+m)\sqrt n)$。代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read() {
	int r = 0; char c = getchar();
	while (c < '0' || c>'9') c = getchar();
	while (c >= '0' && c <= '9') r = r * 10 + (c ^ 48), c = getchar();
	return r;
}
inline void write(long long x) {
	if (x > 9) write(x / 10);
	putchar(x % 10 ^ 48);
	return;
}
inline void writi(long long args) {
	write(args); putchar(10);
}
struct node {
	int l, r, id;
}q[100005];
int n, m, v[100005], sz, tot; long long ans[100005], res;
unordered_map<int, int>tv; int t[100005], vlt[100005];
#define blk(x) (x/sz)
inline bool cmp(const node& l, const node& r) {
	if (blk(l.l) ^ blk(r.l)) return blk(l.l) < blk(r.l);
	return l.r < r.r;
}
inline void add(int p) {
	t[p]++; res = max(res, vlt[p] * 1ll * t[p]);
}
signed main() {
	n = read(), m = read(); sz = ceil(sqrt(m));
	for (int i = 1; i <= n; ++i) {
		v[i] = read();
		if (!tv[v[i]])
			tv[v[i]] = ++tot,
			vlt[tot] = v[i];
		v[i] = tv[v[i]];
	}
	for (int i = 1; i <= m; ++i)
		q[i].l = read(), q[i].r = read(), q[i].id = i;
	sort(q + 1, q + m + 1, cmp);
	for (int k = 1; k <= m;) {
		int pt = k, rt, lp, rp;
		while (pt <= m && blk(q[pt].l) == blk(q[k].l))pt++;
		rt = blk(q[k].l) * sz + sz;
		while (k < pt && q[k].r < rt) {
			res = 0; int id = q[k].id, l = q[k].l, r = q[k].r;
			for (int i = l; i <= r; ++i) add(v[i]); k++;
			ans[id] = res; 
			for (int i = l; i <= r; ++i)t[v[i]]--;
		}
		res = 0; lp = rt; rp = rt - 1;
		while (k < pt) {
			int id = q[k].id, l = q[k].l, r = q[k].r;
			while (rp < r) add(v[++rp]);
			long long bak = res;
			while (lp > l) add(v[--lp]);
			ans[id] = res;
			while (lp < rt) t[v[lp++]]--;
			res = bak; k++;
		}
		memset(t, 0, sizeof t);
	}
	for (int i = 1; i <= m; ++i) writi(ans[i]);
	return 0;
}
```
