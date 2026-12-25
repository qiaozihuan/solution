## 题意

给定一个长为 $n$ 的序列以及 $m$ 个操作，初始序列中每个元素均为 0，每个操作形如 $(l,x,r,y),x\in[1,2],y\in[1,2]$ 表示将序列第 $l$ 个数修改为 $x$，第 $r$ 个数修改为 $y$，求最优顺序进行 $m$ 个操作使最终序列元素和最大值。

---

一个元素被赋值多次最终取到的只是对此元素最后一次操作的赋值，不妨考虑对每个元素只记录对其最后一次操作的赋值，也就是把操作顺序倒序来看，这样每个元素被赋值后就无法被覆盖。

看完题目很容易注意到 $x,y$ 的取值，于是可以考虑对操作的每一种 $x,y$ 分开讨论。

**注：以下操作序列均指原题目所求的操作序列的倒序。**

最终序列元素和最大就是尽量使最终序列中 1 的个数尽量少，即 2 的个数尽量多。

对于操作 $(l,x,r,y)$：

1. $x=2,y=2$，显然这种操作优先操作一定能保证 2 的个数尽量多。

2. $x=1,y=1$，显然这种操作最后操作一定能保证 1 的个数尽量少。

剩下两种情况 $x=1,y=2$ 与 $x=2,y=1$ 无法直接确定顺序，发现对于 $x=1,y=2$ 若 $x$ 已经被赋值，那么直接操作一定不劣，$x=2,y=1$ 同理。

这是发现对于一元素 $p$，若其被赋值，则会使所有操作形如 $(p,x,r,y)$ 随后执行，又会使所有操作形如 $(r,x,v,y)$ 随后执行，类似于连锁反应。到这里就容易想到建图了，对于操作 $(l,x,r,y),x=1,y=2$ 连一条 $(l,r)$ 的有向边，$x=2,y=1$ 交换 $l,r$ 同理，建完图发现对于一个强连通分量，只要其中有一个点被赋值，那么只要包含这个强连通分量中的元素的操作都可以随后执行。发现对入度为 0 的强连通分量只能通过包含此强连通分量内元素的 $x=2,y=2$ 的操作或是以最终序列中一个元素为 1 的代价任意进行一个包含强连通分量中包含元素的操作才能使所有包含此强连通分量中包含元素的操作进行"连锁反应"。而不包含入度为 0 的强连通分量包含元素的操作 $(l,x,r,y)$ 可以保证有操作执行过使 $l$ 被赋值过，那么直接在所有连向此强连通分量的强连通分量的所有操作执行完后执行即可。

总的来说，按以上方式建图后缩点对每个入度为 0 的强连通分量判断是否有包含此强连通分量内元素的 $x=2,y=2$ 的操作，如果没有就要以最终序列中一个元素为 1 的代任意进行一个包含强连通分量中包含元素的操作才能去进行之后的操作，最后将 $x=1,y=1$ 的操作全部执行，再将操作序列反转得到答案，最终序列元素最大值直接在所有操作结束后计算即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5;
#define mp make_pair
#define intz(x,a) memset(x,a,sizeof(x))
int head[N],cnt,rt[N],z[N],tp,dfn[N],low[N],ct,bl[N],tot,rd[N],fl[N];bool vis[N],in[N],as[N];
struct edge{int to,nxt;}e[N<<1];vector<pair<int,pair<int,int>>>q,g;vector<int>ass;vector<pair<int,int>>w[N];
void add(int u,int v){e[++cnt]={v,head[u]},head[u]=cnt;}
void dfs(int u){dfn[u]=low[u]=++ct,z[++tp]=u,in[u]=1;
	for(int i=head[u];i;i=e[i].nxt)
		if(!dfn[e[i].to])dfs(e[i].to),low[u]=min(low[u],low[e[i].to]);
		else if(in[e[i].to])low[u]=min(low[u],dfn[e[i].to]);
	if(dfn[u]==low[u]){rt[++tot]=u;do bl[z[tp]]=tot,in[z[tp]]=0;while(z[tp--]!=u);}
}
int main(){int T;cin>>T;
	while(T--){
		intz(head,0);intz(vis,0);intz(rd,0);intz(dfn,0);intz(fl,0);intz(as,0);intz(rt,0);intz(in,0);cnt=ct=0;q.clear(),g.clear(),ass.clear();
		int n,m,ans=0;cin>>n>>m;for(int i=1;i<=n;i++)w[i].clear();
		for(int i=1,u,v,x,y;i<=m;i++){cin>>u>>x>>v>>y;
			if(x==1&&y==2)add(u,v),w[u].push_back(mp(v,i));else if(x==2&&y==1)add(v,u),w[v].push_back(mp(u,i));
			else if(x==2&&y==2)q.push_back(mp(u,mp(v,i)));else g.push_back(mp(u,mp(v,i)));
		}
		for(int i=1;i<=n;i++)if(!dfn[i])dfs(i);
		for(int t=0;t<q.size();t++)vis[bl[q[t].first]]=vis[bl[q[t].second.first]]=1;
		for(int i=1;i<=n;i++)for(pair<int,int>t:w[i])if(bl[i]!=bl[t.first])++rd[bl[t.first]];queue<int>dl;
		for(int i=1;i<=tot;i++)if(!rd[i]&&!vis[i]&&w[rt[i]].size())fl[rt[i]]=in[rt[i]]=1,dl.push(rt[i]);
		for(pair<int,pair<int,int>>t:q){if(!fl[t.first])fl[t.first]=2;if(!fl[t.second.first])fl[t.second.first]=2;ass.push_back(t.second.second);
			if(!in[t.first])dl.push(t.first),in[t.first]=1;if(!in[t.second.first])dl.push(t.second.first),in[t.second.first]=1;
		}
		while(!dl.empty()){int u=dl.front();dl.pop();
			for(pair<int,int>t:w[u]){ass.push_back(t.second);if(!fl[t.first])fl[t.first]=2;
				if(!in[t.first])dl.push(t.first),in[t.first]=1;
			}
		}
		for(pair<int,pair<int,int>>t:g){if(!fl[t.first])fl[t.first]=1;if(!fl[t.second.first])fl[t.second.first]=1;ass.push_back(t.second.second);}
		for(int i=1;i<=n;i++)ans+=fl[i];cout<<ans<<endl;
		reverse(ass.begin(),ass.end());for(int i:ass)cout<<i<<' ';cout<<endl;
	}
	return 0;
}
```
