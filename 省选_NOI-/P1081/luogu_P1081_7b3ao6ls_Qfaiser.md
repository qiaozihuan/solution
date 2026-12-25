## solution

一道麻烦的倍增优化 dp，在算法竞赛进阶指南里作为倍增优化 dp 的例题。

### 分析

题目说，小 A 和小 B 轮流走，其中小 A 先走，每次走到与当前城市次近的城市，小 B 每次走到与当前城市最近的城市，所以只要起点固定，路线就一定固定。

再看一下设问。
* 第一问是给定总里程 $X$ 求能使小 A 和小 B 路程比最小的起点 $S$。
* 第二问是给 $m$ 组起点 $S$ 和总里程 $X$，求两人各自走过的距离。

对于第一问我们枚举起点就好了。这样两个问题就都变成了起点为 $S$ 里程 $X$ 时小 $A$ 和小 $B$ 分别走过的距离。

由于每个 $S$ 都有唯一的路线，路线是好预处理的，所以我们只要对 $X$ 处理一下降低复杂度，问题就可以做了。

对于这个 $X$ 我们可以二进制拆分。假设我们知道路线，也就是走 $2^i$ 步到哪个城市，并且知道走了 $2^i$ 步两人各自走过的距离。对于每组 $S$ 和 $X$，只要行驶路程没到 $X$ 且不到边界，也就是保证合法，那两人的路程一直加就好，同时更新起点。这样就可以以 $\log$ 级别的复杂度解决单词询问。

总结一下我们要用到的数组。

* $GA_i$ 表示从城市 $i$ 出发，小 A 会走到的城市，即当前城市的次近城市。
* $GB_i$ 表示从城市 $i$ 出发，小 B 会走到的城市，即当前城市的最近城市。
* $f_{i, j, k}$ 表示 $k$ 先出发，从城市 $j$ 走 $2^i$ 后到达的城市编号，$k=0/1$ 表示小 A 或小 B。
* $DA_{i, j, k}$ 表示 $k$ 先出发，从城市 $j$ 走 $2^i$ 步后，小 A 走过的总距离。
* $DB_{i, j, k}$ 表示 $k$ 先出发，从城市 $j$ 走 $2^i$ 步后，小 B 走过的总距离。

难点在想到倍增，和预处理这些数组。下面详细讲解预处理部分。

### 预处理 $GA$ 和 $GB$

这个过程可以看成[邻值查找](https://www.luogu.com.cn/problem/P10466)问题，要在一个有序数列中求出和 $i$ 最接近和次接近的值。

![](https://cdn.luogu.com.cn/upload/image_hosting/apa1s2hx.png)

若 $a<b<c<d$，且 $b$ 是最大的小于等于 $i$ 的值，$c$ 是最小的大于等于 $i$ 的值，那么最接近 $i$ 的一定是 $b$ 或 $c$。
* 当 $b$ 最接近 $i$ 时，同理与 $i$ 次接近的就应是与 $b$ 相邻的 $a$ 或 $c$。
* 当 $c$ 最接近 $i$ 时，同理与 $i$ 次接近的就应是与 $c$ 相邻的 $b$ 或 $d$。

所以我们知道，不管是哪种情况，与 $i$ 最近和次近的值一定在这四个里，所以我们可以找到这四个点，然后遍历一遍找最近和次近。

对于实现，可以用一个 ```set``` 维护该城市的高度和编号，记作 $S$。因为要从前往后走，所以我们从后往前预处理，每次处理完当前，就把当前点加入 $S$。找四个点，可以先找最大的小于等于 $i$ 的，然后相邻的几个就是了。

$S$ 最开始要加进去两个极小值和两个极大值，避免第一次找的时候出问题。

### 预处理 $f$

初始化 $f_{0, j, 0}=ga_j$，也就是小 A 从城市 $j$ 走了 $1$ 步后到达的城市。那么类似的，小 B 从城市 $j$ 走了 $1$ 步后到达的城市就是 $gb_j$，即 $f_{0, j, 1}=gb_j$。

考虑转移，经典的倍增。
* $i=1$ 时，即 $k$ 从城市 $j$ 开始走 $2$ 步，就相当于 $k$ 从城市 $j$ 开始先走 $1$ 步，到达城市 $f_{0, j, k}$，此时应该换下一个人 $1-k$ 走了，$1-k$ 从 $f_{0, j, k}$ 出发再走 $1$ 步，那么也就走到了 $f_{0, f_{0, j, k}, 1-k}$。所以转移就是，$f_{1, j, k}=f_{0, f_{0, j, k}, 1-k}$。
* $i>1$ 时，即从城市 $j$ 开始走 $2^i$ 步，就相当于从城市 $j$ 开始先走 $2^{i-1}$ 步，到达城市 $f_{i-1, j, k}$，此时 $2^{i-1}$ 一定是偶数，由于两人是一人走一次这么轮着走的，那么走了偶数步后就相当于还是同一个人，从 $f_{i-1, j, k}$ 出发再走 $2^{i-1}$ 步，那么就走到了 $f_{i-1, f_{i-1, j, k}, k}$。所以转移就是，$f_{i, j, k}=f_{i-1, f_{i-1, j, k}, k}$。

为了方便观看，整理了一下转移。

* 当 $i=0$ 时，$f_{0, j, 0/1}=GA_j/GB_j$。

* 当 $i=1$ 时，$f_{1, j, k}=f_{0, f_{0, j, k}, 1-k}$。

* 当 $i>1$ 时，$f_{i, j, k}=f_{i-1, f_{i-1, j, k}, k}$。

### 预处理 $DA$ 和 $DB$

初始化和转移类似前面 $f$ 的处理，这里就不再赘述了。核心就是走 $2^i$ 就相当于先走 $2^{i-1}$ 步，再走 $2^{i-1}$ 步。

我们记 $dis(i, j)$ 表示城市 $i$ 和 $j$ 的距离。

* 当 $i=0$ 时的初始化：
  * $DA_{0, j, 0}=dis(j, GA_j)$。
  * $DA_{0, j, 1}=0$。
  * $DB_{0, j, 0}=0$。
  * $DB_{0, j, 1}=dis(j, GB_j)$。

* 当 $i=1$ 时的转移（此时要注意 $k$ 的变化）：
  * $DA_{1, j, k}=DA_{0, j, k}+DA_{0, f_{0, j, k}, 1-k}$。
  * $DB_{1, j, k}=DB_{0, j, k}+DB_{0, f_{0, j, k}, 1-k}$。

* 当 $i>1$ 时的转移： 
  *  $DA_{i, j, k}=DA_{i-1, j, k}+DA_{i-1, f_{i-1, j, k}, k}$。
  *  $DB_{i, j, k}=DB_{i-1, j, k}+DB_{i-1, f_{i-1, j, k}, k}$。

## code

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
const int N=1e5+5;
const ll INF=1e12;
int n, m, h[N], ga[N], gb[N], f[20][N][2];
ll da[20][N][2], db[20][N][2];
void iint_g () {
	set<pair<ll, int>> s;
	s.insert({INF, 0}), s.insert({INF+1, 0});
	s.insert({-INF, 0}), s.insert({-INF-1, 0});
	for (int i=n; i; --i) {
		auto j=s.lower_bound({h[i], i});
		j++;
		vector<pair<ll, int>> v;
		for (int i=0; i<4; ++i, --j)
			v.push_back(*j);
		ll d1=INF, d2=INF;
		int p1=0, p2=0;
		for (int k=3; k>=0; k--) {
			ll d=abs(h[i]-v[k].first);
			if (d<d1)
				d2=d1, p2=p1, d1=d, p1=v[k].second;
			else if (d<d2)
				d2=d, p2=v[k].second;
		}
		ga[i]=p2, gb[i]=p1;
		s.insert({h[i], i});
	}
}
void iint_f () {
	for (int j=1; j<=n; ++j)
		f[0][j][0]=ga[j], f[0][j][1]=gb[j];
	for (int i=1; i<18; ++i) 
		for (int j=1; j<=n; ++j) 
			for (int k=0; k<2; ++k)
				if (i==1) 
					f[1][j][k]=f[0][f[0][j][k]][1-k];
				else 
					f[i][j][k]=f[i-1][f[i-1][j][k]][k];
}
void iint_d () {
	for (int j=1; j<=n; ++j)
		da[0][j][0]=abs(h[j]-h[ga[j]]), da[0][j][1]=0,
		db[0][j][0]=0, db[0][j][1]=abs(h[j]-h[gb[j]]);
	for (int i=1; i<18; ++i) 
		for (int j=1; j<=n; ++j) 
			for (int k=0; k<2; ++k)
				if (i==1) 
					da[1][j][k]=da[0][j][k]+da[0][f[0][j][k]][1-k],
					db[1][j][k]=db[0][j][k]+db[0][f[0][j][k]][1-k];
				else 
					da[i][j][k]=da[i-1][j][k]+da[i-1][f[i-1][j][k]][k],
					db[i][j][k]=db[i-1][j][k]+db[i-1][f[i-1][j][k]][k];
}
void calc (int s, int x, int &la, int &lb) {
	la=lb=0;
	for (int i=17; i>=0; --i) 
		if (f[i][s][0]&&la+lb+da[i][s][0]+db[i][s][0]<=x) 
			la+=da[i][s][0], 
			lb+=db[i][s][0],
			s=f[i][s][0];
}
int main () {
	cin >> n;
	for (int i=1; i<=n; ++i)
		cin >> h[i];
	iint_g(); iint_f(); iint_d();
	int s, x, res=0, mx=0, la=0, lb=0;
	double mi=INF;
	cin >> x;
	for (int i=1; i<=n; ++i) {
		calc(i, x, la, lb);
		double t=(lb?(double)la/lb:INF);
		if (t<mi||(t==mi&&h[i]>mx))
			mi=t, mx=h[i], res=i;
	}
	cout << res << '\n';
	for (cin >> m; m--; ) 
		cin >> s >> x,
		calc(s, x, la, lb),
		cout << la << ' ' << lb << '\n';
	return 0;
}
```
