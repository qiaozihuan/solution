### 代码

对于每一次修改，将线段树划分为 5 类点。

![QQ截图20231123095905.png](https://cdn.acwing.com/media/article/image/2023/11/23/139576_e7af7d8589-QQ截图20231123095905.png) 

- 一类点：与修改区间相交且不被包含（黑色）。
- 二类点：被修改区间完全包含，且存在标记（蓝色）。
- 三类点：与修改区间不相交且父节点为一类点（橙色）。
- 四类点：被修改区间完全包含，且没有标记（浅蓝色）。
- 五类点：与修改区间不相交且父节点不为一类点（黄色）。

设 $f_{u,i}$ 表示第 i 次修改后，$2^i$ 棵线段树中所有 u 有标记的数量。

设 $g_{u,i}$ 表示第 i 次修改后，$2^i$ 棵线段树中所有 1 -> u 路径上无标记的数量。

- 对于一类点: 

$$f_{u,i} = f_{u,i-1}$$

$$g_{u,i} = g_{u,i - 1} + 2^{i-1}$$

- 对于二类点：

$$f_{u,i} = f_{u,i-1} + 2^{i-1}$$

$$g_{u,i} = g_{u,i-1}$$

- 对于三类点:

$$f_{u,i} = f_{u,i-1} + (2^{i-1} - g_{u,i - 1})$$

$$g_{u,i} = 2g_{u,i-1}$$

- 对于四类点：

$$f_{u,i} = 2f_{u,i - 1}$$

$$g_{u,i} = g_{u,i - 1}$$

- 对于五类点：

$$f_{u,i} = 2f_{u,i - 1}$$

$$g_{u,i} = 2g_{u,i - 1}$$

一二三类点个数均为 $O(\log n)$，但四五类点不是。

对于四五类点，可以设一个懒标记解决。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N = 200010, mod = 998244353;
int n, m, k;

struct Node {
	int sf, f, g, tf, tg;
	bool leaf;
} tr[N << 2];

void add(int &x, int y) {x = (x + y) % mod;}

void pushup(int u) {
	tr[u].sf = ((long long)tr[u].f + tr[u << 1].sf + tr[u << 1 | 1].sf) % mod;
}

void pushtf(int u, int x) {
	tr[u].sf = 1ll * tr[u].sf * x % mod;
	tr[u].f = 1ll * tr[u].f * x % mod;
	tr[u].tf = 1ll * tr[u].tf * x % mod;
}

void pushtg(int u, int x) {
	tr[u].g = 1ll * tr[u].g * x % mod;
	tr[u].tg = 1ll * tr[u].tg * x % mod;
}

void pushdown(int u) {
	if (tr[u].tf != 1) {
		pushtf(u << 1, tr[u].tf), pushtf(u << 1 | 1, tr[u].tf);
		tr[u].tf = 1;
	} if (tr[u].tg != 1) {
		pushtg(u << 1, tr[u].tg), pushtg(u << 1 | 1, tr[u].tg);
		tr[u].tg = 1;
	}
}

void build(int u, int l, int r) {
	tr[u].g = tr[u].tf = tr[u].tg = 1;
	if (l == r) return;
	int mid = l + r >> 1;
	build(u << 1, l, mid), build(u << 1 | 1, mid + 1, r);
}

void modify(int u, int s, int t, int l, int r) {
	pushdown(u);
	if (r < s || l > t) {
		add(tr[u].f, (k - tr[u].g + mod) % mod);
		tr[u].g = tr[u].g * 2 % mod;
		pushtf(u << 1, 2), pushtf(u << 1 | 1, 2);
		pushtg(u << 1, 2), pushtg(u << 1 | 1, 2);
	} else if (l <= s && t <= r) {
		add(tr[u].f, k);
		pushtf(u << 1, 2), pushtf(u << 1 | 1, 2);
	} else {
		add(tr[u].g, k);
		int mid = s + t >> 1;
		modify(u << 1, s, mid, l, r);
		modify(u << 1 | 1, mid + 1, t, l, r);
	}
	pushup(u);
}

int main() {
	k = 1;
	scanf("%d%d", &n, &m);
	build(1, 1, n);
	for (int i = 1; i <= m; i ++ ) {
		int op;
		scanf("%d", &op);
		if (op == 1) {
			int l, r;
			scanf("%d%d", &l, &r);
			modify(1, 1, n, l, r);
			k = k * 2 % mod;
		} else printf("%d\n", tr[1].sf);
	}
	return 0;
}
```
