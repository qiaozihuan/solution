## 分析

诡异的 kruskal 重构树板子。

考虑直接对图建立重构树，边权为连接两个点的高度 $\max$。这里的重构树与正常的有一点区别，在于它的叶子有点权，为点自身的高度。我们考虑一个点 $u$，令 $nxt_{u,k}$ 表示从节点 $u$ 执行跳高 $2^k$ 次能跳到的最浅节点，不难发现 $k\ge 1$ 都是可以递推处理的，考虑处理 $k=0$ 的 $nxt$ 值。我们发现可以倍增，于是直接不断跳 $2^p$ 级祖先到点权不超过 $val_u+l$ 的最浅节点作为 $k=0$ 的 $nxt$ 值，于是这部分总复杂度是 $O(n\log n)$。

考虑回答询问，这部分也与普通的重构树有区别。我们在跳的时候经常会跳到 $val$ 值大过目标 $val$ 值（两个点在重构树上的 $\operatorname{lca}$ 的 $val$），所以这种时候不能跳过去，这就会出现一个问题，就是可能到最后也跳不到目标 $val$ 值。这时候我们把所有这种可能一次就超过目标 $val$ 值的点的答案全部记录下来。比如说当前我在节点 $x$，已经跳了 $r$ 步，并且有 $val_{nxt_{x,i}}\ge val_{\operatorname{lca}(u,v)}$（$u,v$ 是询问的两个点），那么此时再跳 $2^i$ 步立刻就能符合题意了，于是答案要对 $2^i+r$ 取 $\min$。考虑最终我们还是有可能可以刚好到达目标值的，所有设最终我们实际跳了 $r'$ 步，那么答案也要对 $r'$ 取 $\min$。我们发现对于上述情况中的 $i$，符合条件的总是一段后缀，即如果 $i_0\le i_1$ 且 $i_0$ 符合上面的条件，那么 $i_1$ 必定符合，原因显然。并且考虑到这个 $x$ 一直在向上走，所以对于从下往上跳到的每一个 $x$，都有它的最小的满足条件的 $i_0$ 递减，于是在倍增 $x$ 的时候一并处理掉就好了，这部分是 $O(q\log n)$。

最后总时间复杂度 $O((n+q)\log n)$。

## AC Code
```cpp
#include <bits/stdc++.h>
using namespace std;
#define id(i,j) (i-1)*w+j
#define int long long
const int N=3e5+10;
int h,w,l,q;
vector<int> a[N],G[N];
struct edge
{
	int u,v,w;
}e[N<<2];
inline bool check(int i,int j)
{
	return i>0&&i<=h&&j>0&&j<=w;
}
int val[N<<1],nxt[N<<1][20],fa[N<<1],f[N<<1][20],dep[N<<1];
int find(int x)
{
	if(fa[x]==x) return x;
	fa[x]=find(fa[x]);
	return fa[x];
}
inline int lca(int u,int v)
{
	if(dep[u]<dep[v]) swap(u,v);
	for(int i=19;~i;i--) if(dep[f[u][i]]>=dep[v]) u=f[u][i];
	if(u==v) return u;
	for(int i=19;~i;i--) if(f[u][i]!=f[v][i]) u=f[u][i],v=f[v][i];
	return f[u][0]; 
}
signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>h>>w>>l;
	for(int i=1;i<=h;i++)
	{
		a[i].resize(w+1);
		for(int j=1;j<=w;j++) cin>>a[i][j];
	}
	int ecnt=0;
	for(int i=1;i<=h;i++)
	for(int j=1;j<=w;j++)
	{
		if(check(i+1,j)) e[++ecnt]={id(i,j),id(i+1,j),max(a[i][j],a[i+1][j])};
		if(check(i,j+1)) e[++ecnt]={id(i,j),id(i,j+1),max(a[i][j],a[i][j+1])};
		val[id(i,j)]=a[i][j];
	}
	int ncnt=id(h,w);
	sort(e+1,e+ecnt+1,[](edge x,edge y){return x.w<y.w;});
	for(int i=1;i<=id(h,w)<<1;i++) fa[i]=i;
	for(int i=1;i<=ecnt;i++)
	{
		int u=e[i].u,v=e[i].v,w=e[i].w;
		int fu=find(u),fv=find(v);
		if(fu==fv) continue;
		ncnt++;
		val[ncnt]=w;
		fa[fu]=fa[fv]=ncnt; 
		f[fu][0]=f[fv][0]=ncnt;
	}
	f[ncnt][0]=ncnt;
	for(int i=ncnt;i;i--)
	{
		for(int j=1;j<20;j++) f[i][j]=f[f[i][j-1]][j-1];
		dep[i]=dep[f[i][0]]+1;
		int u=i;
		for(int j=19;~j;j--) if(val[f[u][j]]<=val[i]+l) u=f[u][j];
		nxt[i][0]=u;
		for(int j=1;j<20;j++) nxt[i][j]=nxt[nxt[i][j-1]][j-1];
	}
	cin>>q;
	while(q--)
	{
		int x,y,s,t;
		cin>>x>>y>>s>>t;
		int u=id(x,y),v=id(s,t);
		int lc=lca(u,v);
		int ans=0,mn=1e9;
		for(int i=19;~i;i--)
		{
			if(val[nxt[u][i]]<val[lc]) ans+=1<<i,u=nxt[u][i];
			else mn=min(mn,ans+(1<<i));
		}
		if(val[u]>=val[lc]) mn=min(mn,ans);
		cout<<(mn==1e9?-1:max(mn,1ll))<<'\n';
	}
}
