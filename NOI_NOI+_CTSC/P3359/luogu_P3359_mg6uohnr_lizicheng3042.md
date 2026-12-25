## 题目概述  
给定一棵有边权的树，现在要求你按顺序删边，并求每次删边后有多少条异或和为 $0$ 的路径。  
## 思路分析  
首先，我们知道删边是一个很难实现的操作，而且很复杂，但是只是加边就很简单，所以考虑反向加边建树的离线做法。  
然后，我们考虑，每连一条边，事实上就是两棵树上的点互通有无。所以我们可以考虑在两棵树间找异或和为 $0$ 的路径。  
因此，我们可以每个位置建上一个 ```set```，然后考虑模拟树合并的过程，具体地：在这个过程中，我们要使用**并查集**来维护每棵树的根节点，然后再通过 LCA 来求出两树根节点之间路径的异或和，然后，再分别从两个树的路径集（就是 ```set```）里取出边来配对，再放到一个路径集里。    
此外，由于可能会出现数万节点的树与几个节点的树配对，所以应尽可能将小的路径集合并到大的路径集里，这个技巧也可以叫启发式合并，可以大大降低时间复杂度，最后让复杂度趋于 $O(n\log^2 n)$。  
但，其他大佬使用了更加先进的结论，代码非常简洁，可以先看他们的，如果觉得不理解（其实还是很好理解的）可以再来看这篇，但是这种方法多用了 LCA，复杂度高一点。  
```cpp
#include<cstdio>
#include<algorithm>
#include<set>
#include<vector>
using namespace std;
typedef long long ll;
int n,fir[200005],nxt[200005],to[200005],val[200005],tot,ci[100005],f[100005],t[100005],ne[100005],fa[100005][18],fax[100005][18];
set<pair<int,int> >s[100005];
int siz[100005],dep[100005],faa[100005];
ll ans[200005];
int find(int x)
{
	return faa[x]=faa[x]==x?x:find(faa[x]);
}
void add(int x,int y,int z)
{
	nxt[++tot]=fir[x];to[fir[x]=tot]=y;val[tot]=z;
	nxt[++tot]=fir[y];to[fir[y]=tot]=x;val[tot]=z;	
}
void dfs(int u)
{
	for(int a=1;a<=17;a++)
	{
		fa[u][a]=fa[fa[u][a-1]][a-1];
		fax[u][a]=fax[fa[u][a-1]][a-1]^fax[u][a-1];
	}
	for(int a=fir[u];a;a=nxt[a])
	{
		int v=to[a];
		if(v==fa[u][0])
			continue;
		fa[v][0]=u;
		dep[v]=dep[u]+1;
		fax[v][0]=val[a];
		dfs(v);
	}
}
int lca_xor(int x,int y)//注：因为没有考虑到到根节点异或和相同即可。
{//所以此处求了两点之间的异或和。
	int ret=0;
	if(dep[y]>dep[x])
		swap(x,y);
	int l=dep[x]-dep[y];
	for(int a=17;a>=0;a--)
	{
		if(l&(1<<a))
		{
			ret^=fax[x][a];
			x=fa[x][a];
		}
	}
	if(x==y)
		return ret;
	for(int a=17;a>=0;a--)
	{
		if(fa[x][a]!=fa[y][a])
		{
			ret^=fax[x][a];
			x=fa[x][a];
			ret^=fax[y][a];
			y=fa[y][a];			
		}
	}	
	return ret^fax[x][0]^fax[y][0];
}
int main()
{
	scanf("%d",&n);
	for(int a=1;a<n;a++)
	{
		scanf("%d%d%d",&f[a],&t[a],&ci[a]);
		add(f[a],t[a],ci[a]);
		siz[a]=1;
	}
	siz[n]=1;
	dep[1]=1;
	for(int a=1;a<n;a++)
		scanf("%d",&ne[n-a]);
	dfs(1);
	pair<int,int>d;
	d.first=0;d.second=1;
	for(int a=1;a<=n;a++)
	{
		s[a].insert(d);
		faa[a]=a;
	}
	pair<int,int>kl,kj,tc;
	for(int a=1;a<n;a++)
	{
		int fx=find(f[ne[a]]),fy=find(t[ne[a]]);
		if(s[fx].size()<s[fy].size())
			swap(fx,fy);
		faa[fy]=fx;
		siz[fx]+=siz[fy];
		int u=lca_xor(fx,fy);
		tc.first=tc.second=0;
		while(s[fy].size())
		{
			auto ka=s[fy].lower_bound(tc);
			kl.first=ka->first;
			kl.second=ka->second;
			tc=kl;
			if(ka->second==0)
				break;
			s[fy].erase(kl);
			kl.first^=u;
			auto kb=s[fx].lower_bound(make_pair(kl.first,0));
			kj.first=kb->first;
			kj.second=kb->second;
			if(kl.first!=kj.first)
				s[fx].insert(kl);
			else
			{
				ans[n-a]+=kj.second*kl.second;
				s[fx].erase(kj);
				kj.second+=kl.second;
				s[fx].insert(kj);
			}
		}
		ans[n-a]+=ans[n-a+1];
	}
	for(int a=1;a<=n;a++)
	{
		printf("%lld\n",ans[a]);
	}
	return 0;
}
```
