模拟赛出了这道题，写部分分还没有没有调试出来，故写题解纪念。   
愿能体会到这题观察的奇妙和结论的简洁。

---

:::info[观察 1]
注意到，同一层的必须排在一起。   
思考同一层的情况。
:::

:::info[观察 2]
注意到，无论同一层内如何排布，总会走过任意两点的最近公共祖先。也就是说对于每一层，如果满足要求，那么 $k$ 至少是任意两个节点到最近公共祖先的距离 $d_0$ 的两倍。   
思考相邻两层情况。
:::

:::info[观察 3]
考虑相邻两层，设 $u$ 为上一层对应序列最后一个元素，$v$ 为当前层第一个元素，$d_0$ 为上一层任意两个节点到最近公共祖先的距离。根据观察 2，$k \ge 2d_0$。   
发现当 $k \ge 2d_0$ 时，则从 $u$ 必然能走到所有 $u$ 所在层的节点，所以只要再走一步就可以到达 $v$ 所在层的所有节点。所以当 $k > 2d_0$ 时，则对 $u,v$ 没有任何限制。   
笔者就是没有看出这个性质，这启示着我们以后做题要多多观察。   
总结一下当前的几个观察。
:::

::::info[总结和简单化]
发现 $k$ 大小和每一层的 $d_0$ 相关。   
由观察 2，设 $K=\max 2d_0$，则若 $k < K$ 答案为 $0$。   
由观察 3，若 $k>K$，设每一层有 $cnt_d$ 个元素，则答案为 $\sum cnt_d!$。   
所以只用考虑 $k = K$ 的情况。$Q$ 的限制没有了意义。以下讨论的都是 $k=K$ 的情况。   
显然直接考虑所有 $2d_0 = k$ 的层，但是我们发现相邻两层的限制依旧难以去除。。
:::info[又一个观察]
注意到，设第 $dep$ 层所有节点的最近公共祖先为 $l$，考虑 $l$ 的任意两个儿子 $u,v$，则有如果第 $dep$ 层的 $d_0$ 满足 $2d_0 = k$，那么第 $dep + 1$ 层的节点不会同时出现在 $u,v$ 的子树中（即 $l$ 只有一个儿子的子树内有 $dep + 1$ 层的儿子）。   
反证法容易证明，假如存在，则 $dep + 1$ 层的 $d_{dep+1,0} \ge d_{dep,0} + 1 = \frac{k}{2} + 1$，这与 $2d_{dep+1,0} \le K = k$ 矛盾。   
由这个观察，进一步又有：设 $x$ 为 $l$ 唯一拥有第 $dep+1$ 层的儿子，$u$ 为 $dep$ 层对应序列最后一个元素，$v$ 为 $dep+1$ 层第一个元素，则 $u,v$ 均在 $x$ 的子树内，并且满足在子树内的任意 $(u,v)$ 均合法。于是限制被解决了。
:::
思考如何求答案。
::::

:::info[求解]
仍然设第 $dep$ 层所有节点的最近公共祖先为 $l$，$x$ 为 $l$ 唯一拥有第 $dep+1$ 层的儿子，$u$ 为 $dep$ 层对应序列最后一个元素，$v$ 为 $dep+1$ 层第一个元素。   
则设 $dep$ 层属于 $x$ 子树的节点个数为 $c$，$dep$ 层方案数为 $c \times (cnt_{dep}-1)! = \frac{c}{cnt_{dep}} \times cnt_{dep}!$。   
至于求 $c$，我是把每一层所有节点按照 dfn 序存入动态数组中，可以 $\log n$ 地查找到属于 $x$ 子树的节点个数。   
当然，也可以把所有节点按照 $dep$ 排序，以指针扫描，总复杂度是线性的。至于 $x$，应当是 $l$ 所有子树中深度最大的那个。
:::
:::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;

typedef long long ll;
constexpr int N = 5e5 + 5,INF = 1e9;
constexpr ll mod = 1e9 + 7,maxn = 5e5;

ll fac[N];
inline ll fast_pow(ll x,ll n)
{
    ll t = 1; x = (x + mod) % mod;
    while(n)
    {
        if(n & 1) t = t * x % mod;
        x = x * x % mod; n >>= 1;
    }
    return t;
}

int n,q;
vector<int> G[N],Q;

int dep[N],dep2[N],f[N],siz[N],son[N];
void dfs1(int x,int fa)
{
	f[x] = fa; siz[x] = 1; dep[x] = dep[fa] + 1; dep2[x] = son[x] = 0;
	for(int u : G[x]) if(u != fa)
	{
		dfs1(u,x); siz[x] += siz[u]; dep2[x] = max(dep2[x],dep2[u]);
		if(siz[u] > siz[son[x]]) son[x] = u;
	}
	dep2[x]++;
}
int top[N],dfn[N],rdfn[N],DFN = 0;
void dfs2(int x,int t)
{
	top[x] = t; dfn[x] = ++DFN,rdfn[DFN] = x;
	if(!son[x]) return; dfs2(son[x],t);
	for(int u : G[x]) if(u != f[x] && u != son[x]) dfs2(u,u);
}
int LCA(int u,int v)
{
	while(top[u] != top[v])
	{
		if(dep[top[u]] > dep[top[v]]) swap(u,v);
		v = f[top[v]];
	}
	if(dep[u] > dep[v]) swap(u,v);
	return u;
}

vector<int> lis[N];
int Find(vector<int> &g,int p)
{
	if(dfn[g.back()] < p) return g.size();
	int l = 0,r = g.size() - 1,mid;
	while(l < r)
	{
		mid = (l + r) >> 1;
		if(dfn[g[mid]] < p) l = mid + 1;
		else r = mid;
	}
	return l; 
}
int query(int x,int d)
{
	if(d <= 0 || lis[d].empty()) return 0;
	int l = dfn[x],r = dfn[x] + siz[x] - 1;
	int pl = Find(lis[d],l),pr = Find(lis[d],r);
	if(pr < lis[d].size() && dfn[lis[d][pr]] == r)  pr++;
	return pr - pl;
}

int d[N],l[N];


void solve()
{
	cin >> n >> q;
	for(int i = 1; i <= n; i++) G[i].clear();
	for(int i = 1,u,v; i < n; i++)
		cin >> u >> v,G[u].push_back(v),G[v].push_back(u);
	Q.clear();
	for(int i = 1,k; i <= q; i++) cin >> k,Q.push_back(k); 
	
	dfs1(1,0); DFN = 0; dfs2(1,1);
	for(int i = 1; i <= n + 1; i++) lis[i].clear();
	for(int i = 1; i <= n; i++)
		lis[dep[i]].push_back(i);
	for(int i = 1; i <= n; i++) if(!lis[i].empty())
		sort(lis[i].begin(),lis[i].end(),[](int x,int y) { return dfn[x] < dfn[y]; });

	int K = 0; fill(d + 1,d + n + 1,0); fill(l + 1,l + n + 1,0);
	for(int i = 1; i <= n; i++)
	{
        if(lis[i].empty()) break;
        if(lis[i].size() == 1) continue;
        int lca = LCA(lis[i][0],lis[i][1]);
        for(int j = 2; j < lis[i].size(); j++)
            lca = LCA(lca,lis[i][j]);
        d[i] = dep[lis[i][0]] - dep[lca]; l[i] = lca; K = max(K,2 * d[i]);
	}
    ll sum = 1,ansk = 1;
    for(int i = 1; i <= n; i++)
    {
        if(lis[i].empty()) break;
        sum = sum * fac[lis[i].size()] % mod;
        if(2 * d[i] != K || lis[i + 1].empty()) continue;
        for(int u : G[l[i]])
            if(u != f[l[i]] && query(u,i + 1)) 
            {
                ansk = ansk * query(u,i) % mod;
                break;
            }
        ansk = ansk * fast_pow(lis[i].size(),mod - 2) % mod;
    }
    ansk = ansk * sum % mod;
	
	for(int k : Q)
	{
		if(k < K) cout << 0 << " ";
        else if(k > K) cout << sum << " ";
		else cout << ansk << " ";
	}
	cout << "\n";
}

int main()
{
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	fac[0] = 1; for(ll i = 1; i <= maxn; i++) fac[i] = fac[i - 1] * i % mod; 
	int T; cin >> T;
	while(T--) solve();
	return 0;
}
```
:::
