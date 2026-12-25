## solution

树的重心，LCA。

题意：给定一颗树，第 $i$ 次询问将树上 $i$ 个点赋值为 $1$，其他的赋 $0$，求可能的带权重心的数量最大值。

---

带权重心：若删去点 $u$，剩下的每个联通分量权值和都不超过原树权值和的一半， 则 $u$ 是重心。

重心有个重要性质：可以作为带权重心的点一定组成一条链，然后链两端各挂一个 $\dfrac{i}{2}$ 的子树，链上再挂一些为 $0$ 的子树。

根据这条性质，发现 $i$ 为奇数时答案为 $1$。

证明：若存在两个相邻的重心 $(u,v)$，当删除它们之间的边时，根据定义他们两边的子树大小都应 $\le \dfrac{i}{2}$，由于 $i$ 是奇数所以子树大小应 $\le \lfloor \dfrac{i}{2} \rfloor$，那么总大小 $\le \lfloor \dfrac{i}{2} \rfloor+\lfloor \dfrac{i}{2} \rfloor = i-1 <i$，与题意矛盾，得证。

那么我们要做的就是当 $i$ 为偶数时，求带权重心所组成链的最大长度，实际就是求链两端点 $(u,v)$ 的最大距离。

---

* 什么样的点能作为端点。
  * 根据上面的性质，端点会挂一个大小为 $\dfrac{i}{2}$ 的子树。

对于这点，考虑以空树重心为根，这样任意非根节点子树大小 $\le \dfrac{n}{2}$，而端点 $u$ 为了能挂 $\dfrac{i}{2}$ 的子树，其子树大小应 $\ge \dfrac{i}{2}$。

就是说我们需要尽可能多的子树大的点，这样我们只需要考虑子树大小，由此得出做法：
* 倒序排序非根节点的子树大小。
* 维护一个初始只有空树重心的联通块，由于倒序，所以祖先一定比后代先加进来，所以块一直联通。
* 倒序遍历，每次将子树 $\ge\dfrac{i}{2}$ 的点加进来，更新联通块的最长链即直径节点数。

直径长用 LCA，更新直径用直径的性质：当前直径 $(u,v)$，加入点 $x$，则新直径一定在 $u,v,x$ 三个点间产生。

这样就做完了。复杂度取决于 LCA 怎么求，理论可以做到线性，我写的 $O(n\log n)$。

## code
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=2e5+5;
int n, sz[N], rt, dep[N], f[N][25], siz[N], ans[N];
vector<int> e[N];
void dfs (int u, int fa) {
	int mx=0; sz[u]=1;
	for (int v:e[u]) if (v!=fa)
		dfs(v, u), sz[u]+=sz[v], mx=max(mx, sz[v]);
	mx=max(mx, n-sz[u]);
	if (mx<=n/2) rt=u;
}
void dfs2 (int u, int fa) {
    f[u][0]=fa, dep[u]=dep[fa]+1, siz[u]=1;
    for (int v:e[u]) if (v!=fa)
        dfs2(v, u), siz[u]+=siz[v];
}
int lca (int u, int v) {
	if (dep[u]<dep[v]) swap(u, v);
	for (int j=18; j>=0; --j)
		if (dep[f[u][j]]>=dep[v])
			u=f[u][j];
	if (u==v) return u;
	for (int j=18; j>=0; --j)
		if (f[u][j]!=f[v][j])
			u=f[u][j], v=f[v][j];
	return f[u][0];
}
int dis (int u, int v) {
    return dep[u]+dep[v]-2*dep[lca(u, v)];
}
int main () {
    cin >> n;
    for (int i=1, u, v; i<n; ++i)
        cin >> u >> v,
        e[u].push_back(v),
        e[v].push_back(u);
    dfs(1, 0);// 找重心
    dfs2(rt, 0);// 以重心为根重新计算
    for (int j=1; j<=18; ++j)
    	for (int i=1; i<=n; ++i)
    		f[i][j]=f[f[i][j-1]][j-1];
    vector<pair<int, int>> a;// 收集非重心节点并按子树大小降序排序
    for (int i=1; i<=n; ++i) 
        if (i!=rt) a.push_back({-siz[i], i});
    sort(a.begin(), a.end());
    for (int i=n, j=0, d=0, u=rt, v=rt; i>=1; --i) // 倒序处理i，动态维护直径
    	if (i%2) ans[i]=1;
    	else {
    		while (j<(int)a.size()&&-a[j].first >= i/2) {
    			int x=a[j++].second, d1=dis(x, u), d2=dis(x, v);
    			if (d1>d) d=d1, v=x; 
                if (d2>d) d=d2, u=x;
			}
			ans[i]=d+1;
		}
	for (int i=1; i<=n; ++i) cout << ans[i] << '\n';
    return 0;
}
```
