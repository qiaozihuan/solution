## 题意

[link](https://www.luogu.com.cn/problem/P7782)

## 题解

看到这种路径计数问题想到点分治。

要求一定要经过 $u$，分治的时候 $u$ 也就是重心，所以可以把统计距离的时候与 $u$ 的距离加入树状数组里，边算边查询区间 $[L-dis_y, R-dis_y]$。并且一个点的答案需要并入它父亲的答案。

然而会出现由于遍历顺序导致的问题，比如先遍历 $u$ 再遍历 $v$，只在 $v$ 中计算了 $u \rightarrow v$ 路径。所以对于一个节点 $x$，需要正反都遍历一遍儿子防止算漏。

特别地，只有跑第一遍的时候需要将答案加入 $ans_x$，且只有第一遍需要加上重心到 $u$，这样经过重心（即当前根）的路径，否则会算重。

清空树状数组应该会 T 飞，所以引入带时间戳的树状数组，只在当前时间戳上修改和查找以代替清空操作。

我个人调的时候加上了一些卡常。

一些重要部分代码注释里也有。

## Code

```cpp
#include <bits/stdc++.h>
#define ll long long
#define F(i, a, b) for (int i = (a); i <= (b); ++i)
#define D(i, a, b) for (int i = (a); i >= (b); --i)
using namespace std;
inline ll rd() {
	ll x = 0; bool f = 1; char ch = getchar();
	while (ch < '0' || ch > '9') {if (ch == '-') f = 0; ch = getchar();}
	while (ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch ^ 48), ch = getchar();
	return (f ? x : (-x));
}
const int N = 1e6 + 5;
int n, L, R, siz[N], SIZ, GM, root, d[N];
ll ans[N];
vector<int> g[N], vd;
bitset<N> del;
namespace BIT { // 带时间戳的树状数组
	int c[N], ct[N], tim = 0;
	inline int nw(int x) {
		return (ct[x] == tim ? c[x] : 0);
	}
	inline void Upd(int p, int x) {
		for (int i = p; i <= R; i += (i & -i)) c[i] = nw(i) + x, ct[i] = tim; 
	}
	inline ll Qry(int p) {
		ll res = 0;
		for (int i = p; i; i -= (i & -i)) res += nw(i);
		return res;
	}
}
using namespace BIT;
int Max(int x, int y) {
	return (x > y ? x : y);
}
void Getroot(int u, int p) {
	int gm = 0;
	siz[u] = 1;
	for (int v : g[u]) {
		if (del[v] || v == p) continue;
		Getroot(v, u), siz[u] += siz[v];
		gm = Max(gm, siz[v]);
	}
	gm = Max(gm, SIZ - siz[u]);
	if (gm < GM) GM = gm, root = u;
}
bool opt;
ll Getdis(int u, int p) { // opt: 是否加入 [重心->u] 这样的路径的贡献
	ll res = 0;
	vd.push_back(d[u]);
	if (R-d[u] >= 1) res += Qry(R-d[u]) - Qry(Max(0, L-d[u]-1)); // 加入树状数组中合法路径数
	if (opt && d[u] >= L && d[u] <= R) ++res; // 加入 [重心->u] 这样的路径的贡献
	for (int v : g[u]) {
		if (del[v] || v == p) continue;
		d[v] = d[u] + 1;
		res += Getdis(v, u); // 子树贡献并入父亲
	}
	ans[u] += res; // 更新 ans
	return res;
}
void Calc(int u) {
	++tim; // 相当于清空树状数组
	opt = 1;
	F(i, 0, g[u].size()-1) {
		int v = g[u][i];
		if (del[v]) continue;
		d[v] = 1, vd.clear();
		ans[u] += Getdis(v, u); // 子树贡献并入父亲
		for (int tmp : vd) Upd(tmp, 1);
	}
	++tim; // 相当于清空树状数组
	opt = 0;
	D(i, g[u].size()-1, 0) {
		int v = g[u][i];
		if (del[v]) continue;
		d[v] = 1, vd.clear();
		Getdis(v, u); // 不用加入 ans，因为前面加过一遍
		for (int tmp : vd) Upd(tmp, 1);
	}
}
void Solve(int u) {
	del[u] = 1;
	Calc(u);
	for (int v : g[u]) {
		if (del[v]) continue;
		GM = SIZ = siz[v], Getroot(v, u);
		Solve(root);
	}
}
int main() {
	n = rd(), L = rd(), R = rd();
	F(i, 2, n) {
		int x = rd();
		g[x].push_back(i), g[i].push_back(x);
	}
	SIZ = GM = n, Getroot(1, 0);
	Solve(root);
	F(i, 1, n) cout << ans[i] << '\n';
	return 0;
}
```
