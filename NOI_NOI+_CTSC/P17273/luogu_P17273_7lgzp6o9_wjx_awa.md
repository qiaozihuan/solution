> 本文中默认所有值域、下标从 $1$ 开始。

我们首先观察到的就是相邻两个点位置顺序不变，最多也只有重合。

所以说我们只需要考虑第一个点和最后一个点能走到一起，那么中间的点在路径上就顺带被合并了。

为了方便，我们让 $a_0 = a_1, a_{n + 1} = a_n$。

此时比较特殊的点就是顶部和底部（我们称如果满足以下条件之一的点为关键点）：
- 底部：$a_i < \min(a_{i - 1},a_{i + 1})$。
- 顶部：$a_i > \max(a_{i - 1},a_{i + 1})$。

那位偶们可以把整个序列划分成 $k$ 段和 $k - 1$ 个关键点组成。就像这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/lgv8v0fe.webp)

可以有我们的 $1,n$ 必须是关键点，并且关键点可以相邻。

我们首先先对于每一个点，处理出它的右侧和左侧第一个关键点 $R_i,L_i$。

基于这个图片，我们看到一个关键点，其必须只能由一个出边，而另外的一段（长方形）必须和左边和右边的关键点有连边。

所以连上边我们可能长成这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/oppnihij.webp)

然后由于是顶部和底部交错排列的关键点，所以说我们从第一个点到第二个点与从第二个点到第三个点需要一直进行的操作 ```min,max``` 一定是相反的。

> 我们发现只需要它们两个点 $x,y$ 只要其中一个点能通过任意操作到达另一个点原来的位置，那么就一定合法。
>
> 证明不难，因为我们可以继续重复一遍这个原操作 $S$ 一遍就一定可以重合。

我们考虑对于每一个点都找到其左侧和右侧的这个（如图）：

![](https://cdn.luogu.com.cn/upload/image_hosting/toexiscf.webp)

我们称这两个关键点位置分别在 $c2_i,c1_i$。

我们判断一个点是否可以到另外一个点原来的位置也就是判断 $c2_y \le x$ 或 $c1_x \ge y$。

否则只能让它们两个到中间的某个长方形中汇合（也有可能是一个关键点），这个地方必须在区间 $[c2_y,c1_x]$ 当中，显然这个区间必须有意义即 $c2_y \le c1_x$，否则一定不合法。

我们观察如果说 $x,y$ 通过一次 ```max/min``` 操作后变成的 $x',y'$ 要满足 $x' \ge x\ \land\ y' \le y$ 并且至少有一个点动了，那么就一定可以进行 ```S = max max max... min min min... max max max...... 或 min min min... max max max... min min min......``` 这样的操作使得合法。

最终我们也就需要看到一次操作两个点同时往一个方向动怎么办呢？

那我们找到每一个节点右侧第一个和左侧第一个的这个成为 $d1_i,d2_i$（如图）：

![](https://cdn.luogu.com.cn/upload/image_hosting/toexiscf.webp)

那么就可以看到每个节点最多往同一个方向走多远就不可能再回来了。

那我们对于点 $x$，如果走到一个无论怎么走都不可能回去的关键点（就像上面的左图一般），再来看 $y$ 此时是否出去了 $d1_y$，如果没有就合法。

对于点 $y$ 同理。如果我们对于以上所有判断都没有结果，那么可得一定不能汇合。

这个时候输出无解就行。

:::success[]
```cpp
#include<bits/stdc++.h>
using namespace std;

void initialize(vector <int> x);
int exists_program2(vector <int> x);
bool exists_program(vector <int> x);
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	freopen("my.in","r",stdin);
	freopen("sb.out","w",stdout);
	int n,Q; cin >> n >> Q;
	vector <int> p(n);
	for (auto &x : p) cin >> x;
	initialize(p);
	while (Q--){
		int k; cin >> k;
		vector <int> qr(k);
		for (auto &x : qr) cin >> x;
		cout << exists_program(qr) << '\n';
	}
}

bool crit[200005];
int n,cto[200005];
int L[200005],R[200005],a[200005];
int c1[200005],c2[200005],pre[200005];
int d1[200005],d2[200005];

void initialize(vector <int> A){
	n = A.size();
	for (int i = 1;i <= n;++i)
		a[i] = A[i - 1];
	a[0] = a[1]; a[n + 1] = a[n];
	for (int i = 1;i <= n;++i)
		if (a[i] <= min(a[i - 1],a[i + 1])){
			crit[i] = 1;
			cto[i] = (a[i - 1] > a[i + 1] ? -1 : 1);
		} else if (a[i] >= max(a[i - 1],a[i + 1])){
			crit[i] = 1;
			cto[i] = (a[i - 1] < a[i + 1] ? -1 : 1);
		}
	for (int i = n;i >= 1;--i){
		R[i] = R[i + 1];
		if (crit[i]) R[i] = i;
	} for (int i = 1;i <= n;++i){
		L[i] = L[i - 1];
		if (crit[i]) L[i] = i;
	} for (int i = n;i >= 1;--i){
		c1[i] = c1[i + 1];
		d1[i] = d1[i + 1];
		if (cto[i] == -1) c1[i] = i, d1[i] = 0;
		if (cto[i] == 1) d1[i] = i;
	} for (int i = 1;i <= n;++i){
		c2[i] = c2[i - 1];
		d2[i] = d2[i - 1];
		if (cto[i] == 1) c2[i] = i, d2[i] = 0;
		if (cto[i] == -1) d2[i] = i;
		pre[i] = pre[i - 1] + crit[i];
	}
//	for (int i = 1;i <= n;++i) cout << crit[i]; cout << '\n';
//	for (int i = 1;i <= n;++i) cout << cto[i] << ' '; cout << '\n';
//	for (int i = 1;i <= n;++i) cout << L[i] << ' '; cout << '\n';
//	for (int i = 1;i <= n;++i) cout << R[i] << ' '; cout << '\n';
//	for (int i = 1;i <= n;++i) cout << d1[i] << ' '; cout << '\n';
//	for (int i = 1;i <= n;++i) cout << d2[i] << ' '; cout << '\n';
//	for (int i = 1;i <= n;++i) cout << c1[i] << ' '; cout << '\n';
//	for (int i = 1;i <= n;++i) cout << c2[i] << ' '; cout << '\n';
}

bool exists_program(vector <int> QRYX){
	int x = QRYX[0],y = QRYX.back();
	++x; ++y;
	if (L[x] == L[y] && R[x] == R[y]) return 1;
	if (c2[y] <= x || c1[x] >= y) return 2;
	if (c1[x] < c2[y]) return 0;
	if (pre[y] - pre[x - 1] & 1) return 3;
	if (!d2[x] || !d1[y]) return 4;
	if (x - d2[x] > y - L[y]) return 5;
	if (d1[y] - y > R[x] - x) return 6;
	return 0;
}

/*
6 1
5 3 1 2 0 4 
2 0 3

*/


```
:::
