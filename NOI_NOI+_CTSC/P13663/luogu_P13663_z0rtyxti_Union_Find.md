赛时十分激动的过了这题，疑似最后一个通过的。

首先我们不难发现，$f_u$ 就是 $u$ 的子树内距离 $u$ 最远点的距离。于是我们就有了 $O(n^2)$ 的做法，就是每次加入点之后枚举祖先，暴力修改。

但是这还是太简陋了。我们先预处理出树，然后考虑树链剖分。我们发现在靠近 $u$ 的一段祖先会在加入 $u$ 之后导致 $f_i$ 加 $1$。于是我们可以树链剖分和线段树二分找到这个分界点，然后区间加，计算贡献。这样就是 $O(n\log^2n)$。然后我赛时通过神秘卡常得到了 $O(n\log n)$ 的一档分。

但是上面的做法不能避免的要使用数据结构，还是做不到 $O(n)$。于是我们考虑回到题目本身。

随着时间推移，一个点的贡献是越来越大的。于是我们可以枚举每个点，然后考虑其在时间轴上的贡献。因为是一段后缀，所以我们差分，只要存产生贡献的那个时间节点即可。

考虑点 $f_i$ 什么时候变成 $j$，实际上就是 $i$ 的子树内第一个距离为 $j$ 的点的编号。于是我们设 $f_{i,j}$ 表示 $i$ 的子树内最小的，与点 $i$ 距离 $j$ 的编号。然后我们可以直接对这个时间点加上 $dis_i$，$dis_i$ 表示 $i$ 到根节点的权值之和。但是由于 $i$ 在某个祖先的时候可能就不再是最小的编号，我们要在枚举到这个祖先的时候减去 $dis_u$，类似于一个差分的效果。

剩下的就是维护 $f_{i,j}$ 了。直接做是 $O(n^2)$ 的，但是我们可以长链剖分，这样就是 $O(n)$ 的。

代码是赛时代码，为了方便，我把距离都加 $1$，然后输出的时候减回来了。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define il inline
#define N 10000005
il int rd(){
	int s = 0, w = 1;
	char ch = getchar();
	for (;ch < '0' || ch > '9'; ch = getchar()) if (ch == '-') w = -1;
	for (;ch >= '0' && ch <= '9'; ch = getchar()) s = ((s << 1) + (s << 3) + ch - '0');
	return s * w;
}
const int P = 1e9 + 7;
int n, a[N], dis[N], dep[N], mxd[N], son[N], d[N];
int *f[N], buf[N], *now = buf;
vector <int> e[N];
void dfs1(int u, int fa){
	dis[u] = (dis[fa] + a[u]) % P;
	for (int v : e[u]) if (v != fa){
		dfs1(v, u);
		if (dep[son[u]] < dep[v]) son[u] = v;
	}
	dep[u] = dep[son[u]] + 1;
}
void dfs(int u, int fa){
	f[u][0] = u, d[u] = (d[u] + dis[u]) % P;
	if (son[u]) f[son[u]] = f[u] + 1, dfs(son[u], u);
	for (int v : e[u]) if (v != fa && v != son[u]){
		f[v] = now, now += dep[v] + 1;
		dfs(v, u);
		for (int i = 0; i <= dep[v]; i++){
			if (f[v][i] < f[u][i + 1]) d[f[u][i + 1]] = (d[f[u][i + 1]] - dis[u] + P) % P, f[u][i + 1] = f[v][i];// 如果发现不是编号最小的，就减去，类似于差分
			else d[f[v][i]] = (d[f[v][i]] - dis[u] + P) % P;// 同上
		}
	}
}
signed main(){
	n = rd() + 1, a[1] = rd();
	for (int i = 2, f; i <= n; i++) f = rd(), a[i] = rd(), e[f].push_back(i);
	dfs1(1, 0);// 预处理长链
	for (int j = 0; j <= n + n; j++) buf[j] = n + 1;
	f[1] = now, now += dep[1] + 1;// 分配内存
	dfs(1, 0);
	for (int i = 1; i <= n; i++) d[i] = (d[i] + d[i - 1]) % P, d[i] = (d[i] - a[i] + P) % P;// 这里前缀和，因为我把距离加 1，所以减回来
	for (int i = 2; i <= n; i++) printf ("%d\n", d[i]);
	return 0;
}

```
