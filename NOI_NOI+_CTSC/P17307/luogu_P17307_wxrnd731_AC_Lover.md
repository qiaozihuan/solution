这不水题？称 $1\to u$ 的链为主链，手玩一下发现，可以在主链上某个点跳到一个最近的白点，然后从这个点继续沿主链向下。因此记 $f_u,g_u$ 分别表示 $1\to u$ 的最小代价、在点 $u$ 拐到一个最近的白点所需的最小代价，令 $mn_u$ 表示点 $u$ 向下最近的白色点在哪里。从上往下 dfs，维护点 $u$ 祖先的信息。

对于 $f_u$ 的转移：

- 从深度 $dep_v\ge dep_u-K$ 的 $f_v$ 转移，把 $f_v$ 挂在 $dep_u-K$ 上查后缀 max 即可。
- 从满足 $mn_v+dep_u-dep_v\le K$ 的 $g_v$ 转移，移项得 $dep_v-mn_v\ge dep_u-K$。

对于 $g_u$ 的转移：

- 可以从满足 $dep_u-dep_v+mn_u\le K$ 的 $f_v$ 转过来，即 $dep_v\ge dep_u+mn_u-K$。
- 可以从 $dep_u-dep_v+mn_u+mn_v\le K$ 的 $g_v$ 转移过来，即 $dep_v-mn_v\ge dep_u+mn_u-K$。

不难发现可以用一棵支持单点修改、查询后缀 max 的树状数组解决所有查询。注意在 dfs 时需要支持撤销单点修改，类似可撤销并查集，我们用一个栈来维护树状数组上值的修改即可，详见代码。时间复杂度 $O(n\log n)$。

:::success[代码]
```cpp
#include <bits/stdc++.h>
#define psb push_back

using namespace std;

template<class T>void Min(T &x,T y) { if (y<x) x=y; }
const int N=500010,INF=1e9;
int n,K; int col[N]; int h[N],e[N<<1],ne[N<<1],idx;
void add(int u,int v) { e[idx]=v,ne[idx]=h[u],h[u]=idx++; }

int dep[N], mnd[N];
void Dfs(int u,int fat)
{
	dep[u]=dep[fat]+1; mnd[u]=(col[u] ? 0 : INF);
	for (int i=h[u];~i;i=ne[i])
	{
		int v=e[i];
		if (v==fat) continue;
		Dfs(v,u), Min(mnd[u],mnd[v]+1);
	}
}

int tr[N]; vector<pair<int,int>> stk;
inline int lowbit(int x) { return x & (-x); }
inline void upd(int x,int val) 
{ 
	if (x<1 || x>n) return; 
	for (;x;x-=lowbit(x)) if (val<tr[x]) stk.psb({x,tr[x]}), tr[x]=val; 
}
inline int ask(int x) 
{ 
	x=max(x,1); int res=INF; 
	for (;x<=n;x+=lowbit(x)) Min(res,tr[x]);
	return res;
}
void undo(int top)
{
	while (stk.size() > top)
	{
		auto [x,v]=stk.back(); tr[x]=v;
		stk.pop_back();
	}
}

int f[N];
void dfs(int u,int fat)
{
	f[u]=(!fat ? 0 : INF);
	Min(f[u],ask(dep[u]-K)+(!col[u])); 
	int g=ask(dep[u]+mnd[u]-K); int ptop=stk.size();
	upd(dep[u],f[u]); upd(dep[u]-mnd[u],g);
	for (int i=h[u];~i;i=ne[i]) if (e[i]!=fat) dfs(e[i],u);
	undo(ptop);
}

void solve()
{
	cin >> n >> K; string str; cin >> str;
	for (int i=1;i<=n;i++) col[i]=str[i-1]-'0';
	memset(h,-1,sizeof(int)*(n+1)), idx=0;
	for (int i=1;i<n;i++)
	{
		int u,v; cin >> u >> v;
		add(u,v), add(v,u);
	}
	Dfs(1,0); memset(tr,0x3f,sizeof(int)*(n+1)); stk.clear();
	dfs(1,0); for (int i=2;i<=n;i++) cout << f[i] << " "; cout << "\n";
}

int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	int T; cin >> T; while (T--) solve();
	
	return 0;
}
```
:::
