~~模考的题，被成功单杀了。~~

~~作为我的第一道黑题，就来写篇题解吧！~~

~~我们班有个大佬 [myzlm](https://www.luogu.com.cn/user/1015345) 居然场切黑题。~~

---

# P15133 [ROIR 2026] 最后的滑动窗口问题 题解

## 题意简述

给定长度为 $n$ 的数组 $a_1,\dots,a_n$，$q$ 次询问，每次给出 $l,r,k$，求子段 $a_l,\dots,a_r$ 中所有长度为 $k$ 的滑动窗口的最小值之和。

## 第一步：将最小值拆成“高度”计数

对于任意一个窗口，其最小值 $m$ 可以看作“有多少个整数 $v$ 满足窗口内所有数都 $\ge v$”。  
因此，一个窗口的贡献等价于对所有高度 $v$，统计区间内存在多少个长度为 $k$ 且所有元素均 $\ge v$ 的窗口，再把这些数量累加。

## 第二步：求固定高度 $v$ 时的贡献

由于 $a_i$ 的取值范围高达 $10^9$，直接枚举肯定不行，考虑优化。 

对于固定的 $v$，令：

$$
b_i=\begin{cases}
1,& a_i \ge v\\
0,& a_i < v
\end{cases}
$$

那么长度为 $k$ 且全为 $1$ 的窗口个数，等于所有连续 $1$ 段贡献之和。  
若某段连续 $1$ 的长度为 $len$，则它提供的窗口数为 $\max(0, len-k+1)$。

## 第三步：用“代表元素”合并高度层
设位置 $i$ 左右第一个小于 $a_i$ 的位置分别为 $L_i-1$ 和 $R_i + 1$（即 $[L_i, R_i]$ 是以 $a_i$ 为最小值的最大区间）。  
当高度 $v$ 满足：

$$
\max(a_{L_i - 1}, a_{R_i + 1}) < v \le a_i
$$

时，$[L_i, R_i]$ 恰好形成一个连续 $1$ 段，长度为 $len_i = R_i - L_i +1$。  
这样的高度共有：

$$
t_i = a_i - \max(a_{L_i - 1}, a_{R_i + 1})
$$

层（若某侧不存在，对应值视为 $0$）。
于是全局贡献可写为：

$$
\sum_i t_i \times \max(0, len_i - k + 1)
$$

## 第四步：将区间查询转为前缀查询
定义 $F(x, k)$ 为原数组前缀 $[1, x]$ 上所有长度为 $k$ 的滑动窗口最小值之和。  
对于询问 $(l, r, k)$，有：

$$
\operatorname{ans}(l, r, k) = F(r, k) - F(l + k - 2, k)
$$

因此我们只需处理所有形如 $(x, k)$ 的前缀询问。

## 第五步：计算 $F(x,k)$ 的两种贡献

对于每个区间 $[L_i, R_i]$，它在前缀 $[1, x]$ 中的交集长度为：

$$
len_i(x) = |[L_i, R_i] \cap [1, x]|
$$

它对 $F(x, k)$ 的贡献为：

$$
t_i \times \max(0, len_i(x) - k + 1)
$$

分类讨论：
### 情况一：区间完全包含在前缀内
即 $R_i \le x$，此时 $len_i(x) = len_i$。  
贡献为：

$$
t_i \times \max(0, len_i - k + 1)
$$

只有当 $len_i \ge k$ 时有贡献，并可写成：

$$
t_i \times len_i - t_i \times(k - 1)
$$

因此需要维护所有满足 $R_i \le x$ 且 $len_i \ge k$ 的区间的：

$$
\sum t_i,\qquad \sum t_i \times len_i
$$

### 情况二：区间跨越前缀边界
即 $L_i \le x < R_i$，此时 $len_i(x) = x - L_i + 1$。  
贡献为：
$$
t_i \times (x - L_i + 1 - k + 1) = t_i \times (x + 2 - k) - t_i \times L_i
$$
需要满足 $x - L_i + 1 \ge k$，即 $ L_i \le x -k + 1$。  
因此维护所有满足 $L_i \le x < R_i$ 且 $L_i \le x -k + 1$ 的区间的：

$$
\sum t_i,\qquad \sum t_i\times L_i
$$

## 第六步：离线处理实现
将所有前缀询问 $(x, k)$ 离线，分别处理两类贡献。
### 处理情况一（完全包含）

- 将区间按 $len_i$ 降序排序，询问按 $k$ 降序排序。
- 扫描询问，将 $len_i \ge k$ 的区间加入两个树状数组（下标为 $R_i$）：
- `bit1` 维护 $\sum t_i$
- `bit2` 维护 $\sum t_i \times len_i$
- 查询时，在树状数组中查询前缀 $x$，得到：

$$
\sum t_i \times len_i - (k - 1) \sum t_i
$$

### 处理情况二（部分包含）

- 将区间按 $R_i$ 降序排序，询问按 $x$ 降序排序。
- 扫描询问，将 $R_i > x$ 的区间加入两个树状数组（下标为 $L_i$）：
- `bit1` 维护 $\sum t_i$
- `bit2` 维护 $\sum t_i \times L_i$
- 查询时，令 $pos = x - k + 1$，若 $pos > 0$，在树状数组中查询前缀 $pos$，得到：
  
$$
(x - k + 2) \times \sum t_i - \sum t_i \times L_i
$$

将两类贡献累加到对应的前缀询问答案中。

## 复杂度分析

- 单调栈求 $L_i,R_i$：$O(n)$。
- 排序区间和询问：$O((n+q)\log(n+q))$。
- 树状数组操作：$O((n+q)\log n)$。
总时间复杂度 $O((n+q)\log n)$，空间复杂度 $O(n+q)$。

## 代码实现

```cpp
#include<bits/stdc++.h>
#define int long long
#define i128 __int128
#define INF 1e18
using namespace std;

const int N = 1e5 + 10;

struct fenwick {
	int n;
	vector<int> tree;
	
	fenwick() {}
	fenwick(int sz) { init(sz); }
	
	void init(int sz) {
		n = sz;
		tree.assign(sz + 1, 0);
	}
	
	int lowbit(int x) { return x & -x; }
	
	void add(int pos, int val) {
		if (pos <= 0) return;
		while (pos <= n) {
			tree[pos] += val;
			pos += lowbit(pos);
		}
	}
	
	int query(int pos) {
		if (pos <= 0) return 0;
		int res = 0;
		while (pos > 0) {
			res += tree[pos];
			pos -= lowbit(pos);
		}
		return res;
	}
};

struct seg {
	int l, r, t;
	int len() const {
		return r - l + 1;
	}
};

struct Query { int id, x, k, c; };

int n, q, a[N], ans[N], st[N];
vector<seg> segs;
vector<Query> qs;

void solve() {
	memset(ans, 0, sizeof(ans));
	
	cin >> n >> q;
	for (int i = 1; i <= n; i++)
		cin >> a[i];
	
	vector<int> L(n + 2), R(n + 2);
	stack<int> stk;
	
	for (int i = 1; i <= n; i++) {
		while (!stk.empty() && a[stk.top()] > a[i]) {
			R[stk.top()] = i - 1;
			stk.pop();
		}
		if (stk.empty()) L[i] = 1;
		else L[i] = stk.top() + 1;
		stk.push(i);
	}
	
	while (!stk.empty()) {
		R[stk.top()] = n;
		stk.pop();
	}
	
	segs.clear();
	for (int i = 1; i <= n; i++) {
		int l = 0, r = 0;
		if (L[i] > 1) l = a[L[i] - 1];
		if (R[i] < n) r = a[R[i] + 1];
		int t = a[i] - max(l, r);
		segs.push_back({L[i], R[i], t});
	}
	
	qs.clear();
	for (int i = 1; i <= q; i++) {
		int l, r, k;
		cin >> l >> r >> k;
		qs.push_back({i, r, k, 1});
		qs.push_back({i, l + k - 2, k, -1});
	}
	
	vector<seg> v1 = segs;
	sort(v1.begin(), v1.end(), [](seg A, seg B) {
		return A.len() > B.len();
	});
	
	vector<Query> q1 = qs;
	sort(q1.begin(), q1.end(), [](Query A, Query B) {
		return A.k > B.k;
	});
	
	fenwick bit1(n), bit2(n);
	int ptr = 0;
	for (auto qu : q1) {
		while (ptr < v1.size() && v1[ptr].len() >= qu.k) {
			seg s = v1[ptr++];
			bit1.add(s.r, s.t);
			bit2.add(s.r, s.t * s.len());
		}
		int res = bit2.query(qu.x) - (qu.k - 1) * bit1.query(qu.x);
		ans[qu.id] += res * qu.c;
	}
	
	vector<seg> v2 = segs;
	sort(v2.begin(), v2.end(), [](seg A, seg B) {
		return A.r > B.r;
	});
	
	sort(q1.begin(), q1.end(), [](Query A, Query B) {
		return A.x > B.x;
	});
	
	bit1.init(n);
	bit2.init(n);
	ptr = 0;
	for (auto qu : q1) {
		while (ptr < v2.size() && v2[ptr].r > qu.x) {
			seg s = v2[ptr++];
			bit1.add(s.l, s.t);
			bit2.add(s.l, s.t * s.l);
		}
		int pos = qu.x - qu.k + 1;
		if (pos > 0) {
			int res = (qu.x - qu.k + 2) * bit1.query(pos) - bit2.query(pos);
			ans[qu.id] += res * qu.c;
		}
	}
	
	for (int i = 1; i <= q; i++) 
		cout << ans[i] << '\n';
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	int T;
	T = 1;
	while (T--) solve();
	return 0;
}
```

如果你觉得这篇题解的内容对你有帮助的话，点个赞吧！
