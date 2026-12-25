**CDQ 详解，且做法比较独特。**

讲讲怎么推出来的。

:::success[第一步]{close}
显然可以 DP。
:::
:::error[第二步]{close}
猜测一个点可以由前面一串子段转移而来。
:::
:::success[第三步]{close}
发现第二步是错的。
:::
:::success[第四步]{close}
先列出 DP 式子：

先不管无解。

令 $len_i$ 表示以 $i$ 结尾的组数目**最大值**。

令 $f_i$ 表示以 $i$ 结尾且组数目为最大值的**方案数**。

$$
len_i=\max_{\substack{0\,\le\,j<i\\\max\limits_{k=j+1}^i c_k\,\le\,i-j\,\le\,\min\limits_{k=j+1}^i d_k}}\bigl(len_j+1\bigr)
$$
$$
f_i=\sum_{\substack{0\,\le\,j<i\\\max\limits_{k=j+1}^i c_k\,\le\,i-j\,\le\,\min\limits_{k=j+1}^i d_k\\len_j+1=len_i}}f_j
$$
特殊的：$len_0=0$，$f_0=1$。

$0$ 个人爱看这种东西。自己也可以推出来啦。
:::
:::success[第五步]{close}
先把转移条件单独拧出来：
$$
0\,\le\,j<i\\\max\limits_{k=j+1}^i c_k\,\le\,i-j\,\le\,\min\limits_{k=j+1}^i d_k
$$
第二步启示我们发觉一下单调性：

随 $j$ 减少：

- $i-j$ 增大。

- $\max\limits_{k=j+1}^i c_k$ 不减。

- $\min\limits_{k=j+1}^i d_k$ 不增。

因此可以得出：

$i-j\,\le\,\min\limits_{k=j+1}^i d_k$  有单调性。

找到最小的 $j$ 满足这个不等式。

显然可以 ST 表加二分。

设 $lt_i$ 表示最小的 $j$，且 $j$ 满足这个不等式。
:::
:::success[第六步]{close}
把式子整理一下，
$$
j\,<i\\\\j\,\ge\,lt_i\\\max\limits_{k=j+1}^i c_k+j\,\le\,i
$$
这引导我们尝试 CDQ。

$\max\limits_{k=j+1}^i c_k+j\,\le\,i$
但以上这个东西既带 $j$ 又带 $i$ 的，咋办？

那就把她俩强行分离。具体的，再 $(j,i]$ 中插入 CDQ 时的 $mid$。

改式子：
$$
j\,<i\\j\,\ge\,lt_i\\\max\limits_{k=j+1}^{mid} c_k+j\,\le\,i\\j\,\le\,i-\max\limits_{k=mid+1}^{i} c_k
$$
整理：
$$
\max\limits_{k=j+1}^{mid} c_k+j\,\le\,i\\lt_i\,\le\,j\,\le\,i-\max\limits_{k=mid+1}^{i} c_k
$$
对于 $mid$：
- 令 $q_j\,=\,\max\limits_{k=j+1}^{mid} c_k+j$
- 令 $p_i\,=\,i-\max\limits_{k=mid+1}^{i} c_k$

都很好预处理。

最终式子：
$$
q_j\,\le\,i\\lt_i\,\le\,j\,\le\,p_i
$$

- 对第一个不等式排序
- 对第二个不等式作带标记的线段树维护单点修，区间查即可。

时间复杂度 $O(n\log^2 n)$。
:::
:::info[代码（思路相同，但实现有略微差异，仅供参考）]{close}
```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod = 1e9 + 7;

inline int read() {
	int x = 0, a = getchar();
	while (!isdigit(a)) a = getchar();
	while (isdigit(a)) x = (x << 3) + (x << 1) + (a ^ 48), a = getchar();
	return x;
}

int n;
int c[1000005];
int d[1000005][21];
int lt[1000005];
int q[1000005];
int p[1000005];
int id[1000005];
int vis_tree[4000105], N;
int len_tree[4000105];
int f_tree[4000105];
int len[1000005];
int f[1000005];

bool cmp(int x, int y) {
	return q[x] < q[y];
}

void xg(int y, int l, int r, int x) {
	vis_tree[y] = N, len_tree[y] = -1e9, f_tree[y] = 0;
	if (l == r) {
		len_tree[y] = len[x], f_tree[y] = f[x];
		return;
	}
	int mid = l + r >> 1;
	if (x <= mid) xg(y << 1, l, mid, x);
	else xg(y << 1 | 1, mid + 1, r, x);
	if (vis_tree[y << 1] == N) len_tree[y] = len_tree[y << 1], f_tree[y] = f_tree[y << 1];
	if (vis_tree[y << 1 | 1] == N) {
		if (len_tree[y] == len_tree[y << 1 | 1])
			f_tree[y] = (1LL * f_tree[y] + f_tree[y << 1 | 1]) % mod;
		if (len_tree[y] < len_tree[y << 1 | 1])
			len_tree[y] = len_tree[y << 1 | 1], f_tree[y] = f_tree[y << 1 | 1];
	}
	return;
}

pair<int, int> cx(int y, int l, int r, int lt, int rt) {
	if (lt <= l && r <= rt) {
		if (vis_tree[y] == N) return make_pair(len_tree[y], f_tree[y]);
		else return make_pair((int) -1e9, 0);
	}
	pair<int, int> ans = make_pair((int) -1e9, 0);
	int mid = l + r >> 1;
	if (lt <= mid && vis_tree[y << 1] == N) {
		pair<int, int>g = cx(y << 1, l, mid, lt, rt);
		if (ans.first == g.first) ans.second = (1LL * ans.second + g.second) % mod;
		if (ans.first < g.first) ans = g;
	}
	if (mid < rt && vis_tree[y << 1 | 1] == N) {
		pair<int, int>g = cx(y << 1 | 1, mid + 1, r, lt, rt);
		if (ans.first == g.first) ans.second = (1LL * ans.second + g.second) % mod;
		if (ans.first < g.first) ans = g;
	}
	return ans;
}

void cdq(int l, int r) {
	if (l >= r) return;
	int mid = l + r >> 1;
	cdq(l, mid);
	N++;
	sort(id + l, id + mid + 1);
	for (int i = mid, s = 0; i >= l; i--)
		q[i] = s + i, s = max(s, c[i]);
	for (int i = mid + 1, s = 0; i <= r; i++)
		p[i] = i - (s = max(s, c[i]));
	sort(id + l, id + mid + 1, cmp);
	int i, k;
	for (i = l, k = mid + 1; i <= mid && k <= r;) {
		if (q[id[i]] <= k)
			xg(1, 0, n, id[i]), i++;
		else {
			if (lt[k] - 1 <= p[k]) {
				pair<int, int> g = cx(1, 0, n, lt[k] - 1, p[k]);
				if (g.first + 1 == len[k]) f[k] = (1LL * f[k] + g.second) % mod;
				if (g.first + 1 > len[k]) len[k] = g.first + 1, f[k] = g.second;
			}
			k++;
		}
	}
	while (k <= r) {
		if (lt[k] - 1 <= p[k]) {
			pair<int, int> g = cx(1, 0, n, lt[k] - 1, p[k]);
			if (g.first + 1 == len[k]) f[k] = (1LL * f[k] + g.second) % mod;
			if (g.first + 1 > len[k]) len[k] = g.first + 1, f[k] = g.second;
		}
		k++;
	}
	cdq(mid + 1, r);
	return;
}

int cx(int l, int r) {
	int c = __lg(r - l + 1);
	return min(d[l][c], d[r - (1 << c) + 1][c]);
}

signed main() {
	n = read();
	for (int i = 1; i <= n; i++) c[i] = read(), d[i][0] = read(), id[i] = i;
	for (int c = 1; c <= __lg(n); c++)
		for (int i = 1; i + (1 << (c - 1)) - 1 <= n; i++)
			d[i][c] = min(d[i][c - 1], d[i + (1 << (c - 1))][c - 1]);
	f[0] = 1, lt[1] = 1;
	for (int i = 2, l, mid; i <= n; i++) {
		l = lt[i - 1], lt[i] = i;
		while (l < lt[i]) {
			mid = l + lt[i] >> 1;
			if (cx(mid, i) >= i - mid + 1) lt[i] = mid;
			else l = mid + 1;
		}
	}
	for (int i = 1; i <= n; i++)
		len[i] = -1e9;//可以判无解
	cdq(0, n);
	if (len[n] > 0) cout << len[n] << ' ' << f[n] << '\n';
	else cout << "NIE\n";
	return 0;
}
```
:::
