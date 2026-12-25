不简单也不难的题。做了两个小时。

因为只断两条边，分类讨论：

+ 切下一段前缀/后缀。
+ 前缀后缀各切下一段。

考虑切前缀或后缀的条件。其实就是这段前缀或后缀连向外部的边数不超过 $2$，换句话说只有不超过 $1$ 条额外边。可以用 `set` 维护连向外部的边数。

接下来就是前缀后缀各切下一段。那么切下来的前缀和后缀可能是一个连通块也可能是两个连通块。

如果是两个连通块意味着什么，意味着前缀与后缀都不向外部连边。什么时候最优呢？设三段分别为 $u,v,w$，贡献为 $4uw+2uv+2vw$，枚举 $u$，当 $u$ 固定时，若 $w$ 增大 $1$，$v$ 减小 $1$，变成 $4u(w+1)+2u(v-1)+2(v-1)(w+1)=4uw+4u+2uv-2u+2vw-2w+2v-2=4uw+2u+2uv+2vw+2v-2w-2$，增量为 $2(u+v-w-1)$，增量 $\ge 0$ 时即为 $u+v-w-1\ge 0$，得到 $w+1 \le u+v$。由于式子关于 $u$ 和 $w$ 对称，最大时应当 $u=w$，那么得到 $v\ge 1$，所以保证 $v$ 不为 $0$ 时 $w$ 尽可能大是对的。

剩下的就是前缀后缀在一个连通块里的情况。对于每段后缀求出连向外部最右点的边，这样就可以对前缀求出合法后缀。当然还有个约束是前缀不能连向后缀外。先不加前缀不能连向后缀外的条件，把待选后缀丢入 `set`，然后找出和前缀加起来大小离 $\dfrac{n}{2}$ 最近的，再查最小合法后缀和最大合法后缀。

接下来我们证明这样最优：

+ 如果 $\dfrac{n}{2}$ 在这两个位置之间，肯定能找到最优解。
+ 如果在最小合法后缀左边，最小合法后缀一定是最近的。
+ 如果在最大合法后缀右边，最大合法后缀一定是最近的。

因此一定能取到最优解。为了保证正确可以前后多取一两项。只不过看起来有点像潘德理写出来的东西。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
long long findEdges(int N, vector<int> A, vector<int> B);
#define int long long
int calc(int u, int v, int w){
	if (!v)
		return 0;
	return u * (v + 2 * w) + v * (u + w) + w * (2 * u + v);
}
int n, m, deg[500005], ml[500005], res;
vector<int> G[500005], vec[500005], bpre, bsuf;
multiset<int> S, S2;
long long findEdges(signed N, vector<signed> A, vector<signed> B){
	n = N, m = A.size();
	for (int i = 1; i <= n; i++)
		deg[i] = 1 + (i != 1 && i != n);
	for (int i = 0; i < m; i++){
		int u, v;
		u = A[i], v = B[i];
		if (u > v)
			swap(u, v);
		G[u].emplace_back(v);
		G[v].emplace_back(u);
		deg[u]++;
		deg[v]++;
	}
	for (int i = 1; i <= n; i++){
		for (auto v : G[i])
			if (v > i)
				S.insert(v);
		while (!S.empty() && *S.begin() <= i)
			S.erase(S.begin());
		if (S.size() <= 1)
			res = max(res, 2 * i * (n - i));
		if (S.size() == 0)
			bpre.emplace_back(i);
	}
	S.clear();
	for (int i = n; i; i--){
		for (auto v : G[i])
			if (v < i)
				S.insert(v);
		while (!S.empty() && *prev(S.end()) >= i)
			S.erase(prev(S.end()));
		if (S.size() <= 1)
			res = max(res, 2 * (i - 1) * (n - i + 1));
		if (S.size() == 0)
			bsuf.emplace_back(i);
		ml[i] = (S.empty() ? 0 : *prev(S.end()));
		vec[ml[i]].emplace_back(i);
	}
 	reverse(bsuf.begin(), bsuf.end());
	for (auto u : bpre){
		auto it = upper_bound(bsuf.begin(), bsuf.end(), u + 1);
		if (it != bsuf.end()){
			int v = (n - *it + 1);
			res = max(res, calc(u, (n - u - v), v));
		}
		if (it != bsuf.end() && next(it) != bsuf.end()){
			int v = (n - *next(it) + 1);
			res = max(res, calc(u, (n - u - v), v));
		}
	}
	S.clear();
	for (auto u : vec[0])
		S2.insert(u);
	for (int i = 1; i <= n; i++){
		for (auto u : G[i]){
			if (u > i)
				S.insert(u); 
		}
		while (!S.empty() && *S.begin() <= i)
			S.erase(S.begin());
		for (auto u : vec[i])
			S2.insert(u);
		int cil = *S.begin();
		auto it = S2.lower_bound(n + i + 1 - (n + 1) / 2);
		if (it != S2.end()){
			int pos = *it;
			if (pos <= cil && pos > i + 1){
				int siz = i + (n - pos + 1);
				res = max(res, 2 * siz * (n - siz));
			}
		}
		if (it != S2.begin()){
			int pos = *prev(it);
			if (pos <= cil && pos > i + 1){
				int siz = i + (n - pos + 1);
				res = max(res, 2 * siz * (n - siz));
			}
		}
		if (it != S2.begin() && prev(it) != S2.begin()){
			int pos = *prev(prev(it));
			if (pos <= cil && pos > i + 1){
				int siz = i + (n - pos + 1);
				res = max(res, 2 * siz * (n - siz));
			}
		}
		if (it != S2.end() && next(it) != S2.end()){
			int pos = *next(it);
			if (pos <= cil && pos > i + 1){
				int siz = i + (n - pos + 1);
				res = max(res, 2 * siz * (n - siz));
			}
		}
		it = S2.upper_bound(i + 1);
		if (it != S2.end()){
			int pos = *it;
			if (pos <= cil && pos > i + 1){
				int siz = i + (n - pos + 1);
				res = max(res, 2 * siz * (n - siz));
			}
		}
		it = S2.upper_bound(cil);
		if (it != S2.begin()){
			int pos = *prev(it);
			if (pos <= cil && pos > i + 1){
				int siz = i + (n - pos + 1);
				res = max(res, 2 * siz * (n - siz));
			}
		}
	}
	return res;
}
```
