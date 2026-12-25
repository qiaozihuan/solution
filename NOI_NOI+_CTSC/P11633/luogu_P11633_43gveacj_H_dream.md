## 前言
这篇题解主要是对 Ri 老师的思路的具体讲解，本文会在给出思路的同时加上自己实现时遇到的细节问题，比较适合实力位于 S 组到 NOIP 的同学阅读。~~毕竟大佬们都太强了，蒟蒻看不懂。~~

## 思路
假设我们已经求出了最终对每个人扣多少血，把它画成一个柱状图：

![](https://cdn.luogu.com.cn/upload/image_hosting/a1lnp8vt.webp)

然后你会发现其实它就像一座座山，我们可以用 DP 来模拟这个爬山的过程。关于每次选择的区间，我们必然是先能让这些山一起建起来就一起建起来，也就是图中红色线的部分。

我们先定义一个朴素 DP：设 $dp_{i,h}$ 表示当前是第 $i$ 座山，且这一座山的高度为 $h$。下山没有额外代价，因为我们可以在建上一座山的时候顺便建好这一座山；上山需要 $(h_i - h_{i - 1}) \times m$ 的额外代价，因为这个时候上一次建山的时候就只能顺便把它建到和当前这座山高度相同的位置，再高的部分需要额外自己建。暴力转移复杂度 $O(nV)$。

考虑优化转移过程，发现有很多操作非常蠢，比如想干掉敌军又不完全干掉（干到剩一滴血突然圣母？），再比如因为不想让友军死而下山，但是把友军从 $-10$ 滴血救到了 $-2$ 滴血，救了和没救一样。

于是优化上面这个过程，我们发现只有三种情况：
1. 不管，即不上山也不下山，$h_i = h_{i - 1}$；
2. 救友军，最优的情况就是给他剩一滴血，$h_i = \min(h_{i - 1}, a_i-1)$；
3. 杀死敌军，最优的情况就是刚好干死，$h_i = \max(h_{i - 1}, a_i)$。

于是我们得到状态转移方程式：
$$
dp_{i,h} = dp_{i - 1, h} + b_i[h \ge a_i]\\
dp_{i, \min(h, a_i - 1)} = dp_{i - 1, h}(b_i < 0)\\
dp_{i, \max(h, a_i)} = dp_{i - 1, h} - (a_i - h) \times m + b_i(b_i > 0)
$$
两维肯定是存不下的，所以我们先滚动数组滚掉第一维。然后考虑把下标的 $\min$ 和 $\max$ 去掉（就是分讨一下，然后第二条和第三条式子有部分的情况可以合并到第一条式子里）：
$$
dp_{i, h} = dp_{i - 1, h} + b_i[h \ge a_i]\\
dp_{i, a_i - 1} = \max _ {h > a_i - 1} \{ dp_{i - 1, h} \}(b_i < 0)\\
dp_{i, a_i} = \max _ {h < a_i} \{ dp_{i - 1, h} - (a_i - h) \times m \} + b_i(b_i > 0)
$$
不会变化的部分我们自然不会管，故我们只关注发生变化的部分：
1. 第一条式子就是一个区间加：对区间 $[a_i, \infty]$ 加上 $b_i$；
2. 第二条式子就是一个查询区间最大值和单点修改取最大值：查询区间 $[a_i, \infty]$ 的最大值，记这个最大值为 $k$，再让 $dp_{i, a_i} \gets \max(dp_{i, a_i}, k)$。

这些操作都可以用线段树来维护。然后第三条式子比较麻烦一点，我们另外讲。化简第三条式子可以得到：
$$
dp_{i, a_i} = \max _ {h < a_i} \{ dp_{i - 1, h} + h \times m \} - a_i \times m + b_i(b_i > 0)
$$
然后你会发现它不仅需要区间最大值，还要加上一个 $h \times m$，不好直接从区间最大值里推导出来，所以我们考虑直接在线段树里另外维护 $dp_{i, h} + h \times m$ 的最大值。具体地，我们的线段树需要维护两个值：$Max0$ 表示这段区间内 $dp_{i, h}$ 的最大值，$Max1$ 表示这段区间内 $dp_{i, h} + h \times m$ 的最大值。当我们区间加的时候就正常打懒标和下传；当单点修改取最大值的时候，先让 $Max0$ 取最大值，然后再让 $Max1 \gets Max0 + h \times m$，这个 $h$ 就是当前的第二维下标。

最后你会发现值域太大了存不下，这个比较简单，我们可以先把要用到的数值离散化存下来。具体地，对于敌军（$b_i > 0$），我们需要 $a_i$；对于友军（$b_i < 0$），我们需要 $a_i - 1$。另外还需要两个边界点 $0$ 和 $\infty$，即把 $0$ 和 $2 \times 10^9$ 加入离散化数组。

## 实现细节
建议大家先尝试自行实现，遇到困难了再来看这里哦。

总结一下，我们的线段树需要支持以下四种操作：
1. 区间加；
2. 单点修改取最大值；
3. 区间查询 $dp_{i, h}$ 的最大值；
4. 区间查询 $dp_{i, h} + h \times m$ 的最大值。

代码中我是这么写的：
1. `change(p, l, r, x, y, k, 0)` 表示区间 $[x, y]$ 加上 $k$；
2. `change(p, l, r, x, y, k, 1)`，因为调用时保证 $x = y$，所以这个函数表示点 $x$ 原本的值和 $k$ 取最大值；
3. `ask(p, l, r, x, y, 0)` 表示查询区间 $[x, y]$ 中 $dp_{i, h}$ 的最大值；
4. `ask(p, l, r, x, y, 1)` 表示查询区间 $[x, y]$ 中 $dp_{i, h} + h \times m$ 的最大值。

一些变量的说明：
- $D$：原题目中的 $m$；
- 数组 $c$：离散化数组；
- $m$：数组 $c$ 的长度；

一些细节：
- 初始时，除了点 $0$ 的 DP 值是 $0$ 之外，所有的点都是 $-\infty$；
- 转移的时候应该先查询原本的区间最大值，再做区间加，最后再做单点修改取最大值，也就是应该先转移第一条式子再转移第二条式子。
  - 应该先查询是因为先区间加会污染我们上一次的线段树；
  - 应该先区间加是因为如果先取最大值再加的话就会导致当前点 `now` 加了两次。

最后给出代码：
::::info[Code]
```cpp
// Problem: Luogu P11633
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P11633
// Memory Limit: 1024 MB
// Time Limit: 2000 ms

#include<bits/stdc++.h>
bool Mst;
#define H_dream return 0
#define ll long long
using namespace std;
const int N = 5e5 + 10;
const int inf = 1.5e9;
const ll INF = 0x3f3f3f3f3f3f3f3f;
int T, n, D;
int a[N], b[N];
int c[N], m;
struct Tree{
	struct Node{
		ll Max0, Max1, tag;
	}t[N<<2];
	void pushup(int p){
		t[p].Max0 = max(t[p<<1].Max0, t[p<<1|1].Max0);
		t[p].Max1 = max(t[p<<1].Max1, t[p<<1|1].Max1);
		return ;
	}
	void build(int p, int l, int r){
		t[p].tag = 0;
		if(l == r){
			t[p].Max0 = c[l] ? -INF : 0;
			t[p].Max1 = c[l] ? -INF : 0;
			return ;
		}
		int mid = (l + r) >> 1;
		build(p<<1, l, mid);
		build(p<<1|1, mid+1, r);
		pushup(p);
		return ;
	}
	void pushtag(int p, ll k){
		t[p].tag += k;
		t[p].Max0 += k;
		t[p].Max1 += k;
		return ;
	}
	void pushdown(int p){
		if(t[p].tag){
			pushtag(p<<1, t[p].tag);
			pushtag(p<<1|1, t[p].tag);
			t[p].tag = 0;
		}
		return ;
	}
	void change(int p, int l, int r, int x, int y, ll k, bool op){
		if(l >= x && r <= y){
			if(op){
				t[p].Max0 = max(t[p].Max0, k);
				t[p].Max1 = t[p].Max0 + 1ll * c[l] * D;
			}
			else pushtag(p, k);
			return ;
		}
		pushdown(p);
		int mid = (l + r) >> 1;
		if(x <= mid) change(p<<1, l, mid, x, y, k, op);
		if(y > mid) change(p<<1|1, mid+1, r, x, y, k, op);
		pushup(p);
		return ;
	}
	ll ask(int p, int l, int r, int x, int y, bool op){
		if(l >= x && r <= y)
			return op ? t[p].Max1 : t[p].Max0;
		pushdown(p);
		int mid = (l + r) >> 1;
		ll res = -INF;
		if(x <= mid) res = max(res, ask(p<<1, l, mid, x, y, op));
		if(y > mid) res = max(res, ask(p<<1|1, mid+1, r, x, y, op));
		return res;
	}
}tree;
int Find(int x){
	return lower_bound(c + 1, c + m + 1, x) - c;
}

bool Med;
int main(){
	cerr << "Memory is " << abs((&Med)-(&Mst))/1024.0/1024 << " MB\n";
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	cin >> T;
	while(T--){
		cin >> n >> D;
		m = 0;
		for(int i = 1; i <= n; ++i){
			cin >> a[i] >> b[i];
			c[++m] = a[i] - (b[i] < 0);
		}
		c[++m] = inf, c[++m] = 0;
		sort(c + 1, c + m + 1);
		m = unique(c + 1, c + m + 1) - c - 1;
		tree.build(1, 1, m);
		
		for(int i = 1; i <= n; ++i){
			int now; ll tmp;
			if(b[i] < 0){
				now = Find(a[i] - 1);
				tmp = tree.ask(1, 1, m, now + 1, m, 0);
			}
			else {
				now = Find(a[i]);
				tmp = tree.ask(1, 1, m, 1, now - 1, 1) - 1ll * a[i] * D + b[i];
			}
			//注意应该先加再取max，因为先取max会导致加两次
			tree.change(1, 1, m, Find(a[i]), m, b[i], 0);	//这里应该是加法
			tree.change(1, 1, m, now, now, tmp, 1);		//这里应该是取max
		}
		cout << tree.t[1].Max0 << '\n';
	}
	
	H_dream;
}
```
::::
