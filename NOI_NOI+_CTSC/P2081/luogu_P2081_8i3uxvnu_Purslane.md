# Solution

这能黑？

考虑 $m=n-1$ 的时候怎么做，也就是树的情形。很显然使用换根 DP。设 $f_u$ 表示我们当前在 $u$，并且**钦定往下走**的期望长度是多少。假设我们建出以 $1$ 为根的有根树，得到：（$cnt_u$ 是 $u$ 的儿子个数。）

$$f_u = \frac{\sum_{v \in son_u} f_v+w(v,u)}{cnt_u}$$

然后设 $g_u$ 表示我们当前在 $u$，表示**钦定下一步往上走**（也就是之后可以拐下去）的期望长度是多少。考虑换根 DP，得到：

$$g_v = w(u,v) + \frac{g_u+\sum_{k \in son_u,k \neq v} f_v+w(v,u)}{\deg u -1}$$

可能在 $u=1$ 的时候有一些边界情况，不过不大重要。

考虑 $m=n$ 的时候怎么做。这时候是基环树，我们肯定要找到环，并且分别考虑每一个环上的点引导的树。我们发现，在这棵树上处理 $f$ 和树的情况是一模一样的。处理 $g$ 的递推式貌似是一模一样的，吗？

考虑当 $u$ 是环上节点的时候，如果在树上，它是根，在前一种情况下是哪都走不掉的（如果你想让他往上走）；但是如果 $u$ 在环上，他可以饶过环到另一棵树内。而且，一般的节点往上走只有一种方法；但是环上走有两个方向。于是，我们给每个节点记录 $facnt_u$ 和 $soncnt_u$，表示他们父亲和儿子的个数。这样转移变成了

$$g_v = w(u,v) + \frac{facnt_u \times g_u+\sum_{k \in son_u,k \neq v} f_v+w(v,u)}{facnt_u+soncnt_u -1}$$

而且有 $facnt_u+soncnt_u = \deg u$ 成立。

于是我们只需要计算 $g_u$，当 $u$ 在环上。

而这个是相当简单的，由于环上的节点特别少，所以我们可以直接模拟从 $u$ 出发在环上游走的过程。每次有一定的概率沿树边拐下去，也有一定的概率继续走下一条环边（注意，如果下一条环边又指向 $u$ 了我们就不能走了。）

可以做到 $O(n+k^2)$，$k$ 是环上节点的个数。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=100000+10;
int n,m,fa[MAXN],flg[MAXN],vis[MAXN],dep[MAXN],in[MAXN],faw[MAXN],facnt[MAXN],soncnt[MAXN];
vector<pair<int,int>> cir;
vector<pair<int,pair<int,int>>> G[MAXN]; 
long double dp1[MAXN],dp2[MAXN];
int tot,id[MAXN],len[MAXN];
int id_pre(int u) {
	if(u==1) return tot;
	return u-1;	
}
int id_nxt(int u) {
	if(u==tot) return 1;
	return u+1;	
}
void dfs(int u,int f) {
	fa[u]=f,dep[u]=dep[f]+1,vis[u]=1;
	for(auto pr:G[u]) {
		int v=pr.first,w=pr.second.first,id=pr.second.second;
		if(id==in[u]) continue ;
		if(vis[v]) {
			if(dep[v]<dep[u]) {
				int pos=u;
				while(pos!=v) cir.push_back({pos,faw[pos]}),pos=fa[pos];
				cir.push_back({v,w});
			}
		}
		else faw[v]=w,in[v]=id,dfs(v,u);
	}
	return ;
}
void dfs1(int u,int f) {
	int cnt=0;
	for(auto pr:G[u]) {
		int v=pr.first;
		if(v!=f&&!flg[v]) cnt++;
	}
	soncnt[u]=cnt;
	for(auto pr:G[u]) {
		int v=pr.first,w=pr.second.first;
		if(v==f||flg[v]) continue ;
		dfs1(v,u);
		dp1[u]=dp1[u]+1.0*(dp1[v]+w)/cnt;	
	}
	return ;
}
void dfs2(int u,int f) {
	for(auto pr:G[u]) {
		int v=pr.first,w=pr.second.first,id=pr.second.second;
		if(v==f||flg[v]) continue ;
		if(G[u].size()==1) dp2[v]=w;
		else dp2[v]=w+1.0*facnt[u]/(G[u].size()-1)*dp2[u]+1.0*(dp1[u]*soncnt[u]-dp1[v]-w)/(G[u].size()-1);
		dfs2(v,u);
	}
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	ffor(i,1,m) {
		int u,v,w;
		cin>>u>>v>>w;
		G[u].push_back({v,{w,i}});
		G[v].push_back({u,{w,i}});	
	}
	if(m==n) dfs(1,0);	
	else cir.push_back({1,0});
	for(auto pr:cir) flg[pr.first]=1;
	for(auto pr:cir) dfs1(pr.first,0);
	for(auto pr:cir) id[++tot]=pr.first,len[tot]=pr.second;
	ffor(i,1,tot) {
		long double p=0.5;
		int pos=id_pre(i),tlen=len[pos];
		while(pos!=i) {
			if(id_pre(pos)==i) dp2[id[i]]=dp2[id[i]]+(tlen+dp1[id[pos]])*p;
			else dp2[id[i]]=dp2[id[i]]+(tlen+dp1[id[pos]])*p*(G[id[pos]].size()-2)/(G[id[pos]].size()-1);
			p=p/(1.0*(G[id[pos]].size()-1));	
			pos=id_pre(pos),tlen=tlen+len[pos];
		}
		p=0.5,pos=id_nxt(i),tlen=len[i];
		while(pos!=i) {
			if(id_nxt(pos)==i) dp2[id[i]]=dp2[id[i]]+(tlen+dp1[id[pos]])*p;
			else dp2[id[i]]=dp2[id[i]]+(tlen+dp1[id[pos]])*p*(G[id[pos]].size()-2)/(G[id[pos]].size()-1);
			p=p/(1.0*(G[id[pos]].size()-1));	
			tlen=tlen+len[pos],pos=id_nxt(pos);	
		}
		if(tot-1) facnt[id[i]]=2;
	}
	ffor(i,1,n) if(!flg[i]) facnt[i]=1;
	ffor(i,1,tot) dfs2(id[i],0);
	long double ans=0;
	ffor(i,1,n) ans=ans+dp1[i]*soncnt[i]/(soncnt[i]+facnt[i])+dp2[i]*facnt[i]/(soncnt[i]+facnt[i]);	
	cout<<fixed<<setprecision(5)<<ans/n;
	return 0;
}
```
