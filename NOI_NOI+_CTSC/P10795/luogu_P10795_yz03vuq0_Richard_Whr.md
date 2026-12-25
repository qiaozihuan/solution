看到路径上最小权是关键，想到 Kruskal 重构树。

重定义边权： $w(u,v)=\min(t_u,t_v)$。

从大到小对边权排序后建重构树，这样问题转化为了在 lca 上统计不同子树之间的贡献了。

具体而言，对于当前节点 $u$，统计这样的对数 $(x,y)$，记为 $g_u$：

- $x,y$ 在 $u$ 的不同子树；
- $v_x \le v_u \le v_y \vee v_y \le v_u \le v_x$

$u$ 节点的贡献就是 $u \times g_u$

显然可以线段树合并或树上启发式合并。

复杂度根据实现可以是 $O(n \log n)$ 或者 $O(n \log^2n)$。

如果不建重构树，排序后直接用并查集在合并的时候算贡献应该也行。

放一个树上启发式合并的代码： 


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e5+10;
int t[N],w[N],id[N],val[N];
int dfn[N],L[N],R[N],sz[N],seq[N],son[N],ts;
vector<int> e[N];
int p[N];
struct edge
{
	int a,b,c;
	bool operator<(const edge &B)const
	{
		return c>B.c;
	}
}E[N];
int n,m,res;
vector<int> nums;
struct Bit
{
	int tr[N];
	int lowbit(int x)
	{
		return x&-x;
	} 
	void add(int x,int c)
	{
		for(int i=x;i<=m;i+=lowbit(i)) tr[i]+=c;
	}
	int sum(int x)
	{
		int res=0;
		for(int i=x;i;i-=lowbit(i)) res+=tr[i];
		return res;
	}
	int sum(int l,int r)
	{
		return sum(r)-sum(l-1);
	}
}Bit;

int find(int x)
{
	if(p[x]!=x) return p[x]=find(p[x]);
	return p[x];
}

void dfs(int u)
{
	if(u<=n) L[u]=R[u]=++ts,sz[u]=1,seq[ts]=u;
	else L[u]=n+1,R[u]=0,sz[u]=0;
	for(auto v:e[u])
	{
		dfs(v);
		L[u]=min(L[u],L[v]),R[u]=max(R[u],R[v]);
		if(sz[v]>sz[son[u]]) son[u]=v;
		sz[u]+=sz[v];
	}
}

void Dfs(int u,int c)
{
	for(auto v:e[u])
	{
		if(v==son[u]) continue;
		Dfs(v,0);
	}
	if(son[u]) Dfs(son[u],1);
	int P=val[u];
	for(auto v:e[u])
	{
		if(v==son[u]) continue;
		for(int i=L[v];i<=R[v];i++)
		{
			int x=seq[i];			
			if(w[x]>w[P]) res+=P*Bit.sum(1,w[P]);
			else if(w[x]<w[P]) res+=P*Bit.sum(w[P],m);
			else res+=P*Bit.sum(1,m)+P*Bit.sum(w[P],w[P]);
		}
		for(int i=L[v];i<=R[v];i++)
		{
			int x=seq[i];
			Bit.add(w[x],1);
		}
	}
	if(u<=n) Bit.add(w[u],1),res+=u;
	if(!c)
	{
		for(int i=L[u];i<=R[u];i++)
		{
			int x=seq[i];
			Bit.add(w[x],-1); 
		}
	}
}

signed main()
{
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	
	cin>>n;
	for(int i=1;i<=n;i++) cin>>t[i],nums.push_back(t[i]);
	sort(nums.begin(),nums.end());
	nums.erase(unique(nums.begin(),nums.end()),nums.end());
	for(int i=1;i<=n;i++) t[i]=lower_bound(nums.begin(),nums.end(),t[i])-nums.begin()+1; 
	
	nums.clear();
	for(int i=1;i<=n;i++) cin>>w[i],nums.push_back(w[i]);
	sort(nums.begin(),nums.end());
	nums.erase(unique(nums.begin(),nums.end()),nums.end());
	m=nums.size();
	for(int i=1;i<=n;i++) w[i]=lower_bound(nums.begin(),nums.end(),w[i])-nums.begin()+1;
	for(int i=1;i<=n;i++) id[t[i]]=i;
	
	for(int i=1,a,b;i<n;i++)
	{
		cin>>a>>b;
		E[i]={a,b,min(t[a],t[b])};
	}
	
	sort(E+1,E+n);
	for(int i=1;i<=n*2;i++) p[i]=i;
	
	int tot=n;
	for(int i=1;i<n;i++)
	{
		int a=E[i].a,b=E[i].b,c=E[i].c;
		val[++tot]=id[c];
		a=find(a),b=find(b);
		e[tot].push_back(a),e[tot].push_back(b);
		p[a]=tot,p[b]=tot;
	}	
	
	dfs(tot);
	
	Dfs(tot,1);
	
	cout<<res<<"\n";
	
	return 0;
}
```
