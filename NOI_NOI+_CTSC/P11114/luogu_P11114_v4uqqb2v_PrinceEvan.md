# 思路

首先我们可以发现如果要服务乘客 $i$ 必须先服务完 $1 \sim i-1$，读者可以自己证明一下。

然后考虑动态规划，设 $f_i$ 表示服务完 $1 \sim i$ 的乘客的最小步数。由于我们服务乘客的顺序是一定的（从左往右），所以到每个人要开的瓶数、到每个人时最大空瓶数是固定的，可以预处理出来。小面用 $used_i$ 表示服务完 $1 \sim i$ 的乘客至少要开的瓶数，$cnt0_i$ 表示服务到第 $i$ 个人时最大空瓶数，$dis_i$ 表示从第 $i$ 名乘客的位置到举例最近的储藏室在回到原位的举例。然后可以分类讨论一下：

* $c=1$：$f_i=f_j+dis_j+i-j-2 \quad j \in [1,i-1] \land used_j+cnt0_j \ge used_i$

* $c=2$：$f_i=f_j+dis_j+i-j \quad j \in [1,i-1] \land used_j+cnt0_j \ge used_i$

* $c=3$：只需将前两种情况贪心地结合起来，当 $i<\frac{n}{2}$ 时用 $c=2$ 的方程，否则用 $c=1$ 的方程。

不难发现 $c=1$ 和 $c=2$ 时的方程只有是否减二的差别，所以可以将这个也预处理出来（每一位是否减二），存在数组 $base$，然后记得处理 $i \le m$ 的情况，状态转移方程：

$$f_i=\begin{cases}
i \quad i \le m \\
f_j+dis_j+i-j-base_j \quad j \in [1,i-1] \land used_j+cnt0_j \ge used_i \quad i>m
\end{cases}$$

::::success[暴力代码]

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

const int maxn = 1e6 + 5, inf = INT_MAX;

int n, m, k, p, c, a[maxn], base[maxn];

ll used[maxn], cnt0[maxn], dis[maxn], f[maxn];

// 到 i 要开的瓶数，取瓶后的空瓶数 

int buc[maxn];

int main() {
	cin >> n >> m >> k >> p >> c;
	cnt0[0] = m;
	for(int i = 1; i <= n; i++) {
		cin >> a[i];
		used[i] += used[i - 1], cnt0[i] += cnt0[i - 1];
		if(buc[a[i]] % p == 0) used[i]++, cnt0[i]--;
		buc[a[i]]++;
		if(buc[a[i]] % p == 0) cnt0[i]++;
		if(c == 1) dis[i] = 2 * (n - i + 1), base[i] = 2;
		else if(c == 2) dis[i] = 2 * i;
		else {
			if(i < n - i + 1) dis[i] = i * 2;
			else dis[i] = (n - i + 1) * 2, base[i] = 2;
		}
	}
	for(int i = 1; i <= n; i++) {
		if(used[i] <= m) f[i] = i;
		else {
			f[i] = inf;
			for(int j = 1; j < i; j++) {
				if(used[j] + cnt0[j] >= used[i])
					f[i] = min(f[i], f[j] + dis[j] + i - j - base[j]);
			}
		}
	}
	cout << f[n] + 1 << "\n";
	return 0;
}
```

::::

这份代码是 $n^2$ 的，考虑优化。根据我们的预处理不难发现 $used_j+cnt0_j$ 一定是单调不下降的，所以 $f_i$ 一定是由一个连续区间转移过来的，这个区间是 $[bl,i-1]$，其中 $bl$ 是第一个 $j$ 满足 $used_j+cnt0_j \ge used_i$，而状态转移方程里的 $f_j+dis_j-j+base_j$ 都只与 $j$ 有关，放进线段树里就行了。有其他大佬是用单调队列优化的，不太懂，因为我的做法里 $used$ 并不是单调的，所以不能用单调队列优化。

# 代码

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;

const int maxn = 1e6 + 5;

const ll inf = LLONG_MAX;

int n, m, k, p, c, a[maxn], base[maxn], t[maxn];

ll used[maxn], cnt0[maxn], dis[maxn], f[maxn];

// 到 i 要开的瓶数，取瓶后的空瓶数 

int buc[maxn];

struct segment_tree {
	ll tr[maxn << 2];
	
	inline int ls(int p) { return p << 1; }
	inline int rs(int p) { return p << 1 | 1; }
	inline void push_up(int p) { tr[p] = min(tr[ls(p)], tr[rs(p)]); }
	
	void build(int p, int l, int r) {
		if(l == r) return (void)(tr[p] = inf);
		int mid = (l + r) >> 1;
		build(ls(p), l, mid), build(rs(p), mid + 1, r);
		push_up(p);
	}
	
	void update(int id, int p, int l, int r, ll k) {
		if(l == r) return (void)(tr[p] = k);
		int mid = (l + r) >> 1;
		if(id <= mid) update(id, ls(p), l, mid, k);
		else update(id, rs(p), mid + 1, r, k);
		push_up(p);
	}
	
	ll qry(int l, int r, int p, int pl, int pr) {
		if(l <= pl && pr <= r) return tr[p];
		int mid = (pl + pr) >> 1;
		ll res = inf;
		if(l <= mid) res = min(res, qry(l, r, ls(p), pl, mid));
		if(mid < r) res = min(res, qry(l, r, rs(p), mid + 1, pr));
		return res;
	}
} sgt;

int main() {
	cin >> n >> m >> k >> p >> c;
	cnt0[0] = m;
	for(int i = 1; i <= n; i++) {
		cin >> a[i];
		used[i] += used[i - 1], cnt0[i] += cnt0[i - 1];
		if(buc[a[i]] % p == 0) used[i]++, cnt0[i]--;
		buc[a[i]]++;
		if(buc[a[i]] % p == 0) cnt0[i]++;
		if(c == 1) dis[i] = 2 * (n - i + 1), base[i] = 2;
		else if(c == 2) dis[i] = 2 * i;
		else {
			if(i < n - i + 1) dis[i] = i * 2;
			else dis[i] = (n - i + 1) * 2, base[i] = 2;
		}
		t[i] = used[i] + cnt0[i];
	}
	sgt.build(1, 1, n);
	for(int i = 1; i <= n; i++) {
		if(used[i] <= m) f[i] = i;
		else {
			int bl = lower_bound(t + 1, t + n + 1, used[i]) - t;
			f[i] = sgt.qry(bl, i - 1, 1, 1, n) + i;
		}
		sgt.update(i, 1, 1, n, f[i] + dis[i] - i - base[i]);
	}
	cout << f[n] + 1 << "\n";
	return 0;
}
```

感谢 @Samxia12456 巨佬在我写这题时提供的“感情支持”。
