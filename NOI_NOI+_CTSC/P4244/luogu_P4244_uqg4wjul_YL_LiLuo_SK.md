很板的一道题，所以看题解的应该是新手，所以首先你需要对圆方树以及点双足够理解。

这道题需要你求一个仙人掌的直径，对于仙人掌第一反应直接点双，这样就可以把无向图转化为环与树的结合来考虑。对于一般树的直径，考虑到环的存在，于是我们选择用 dp 的方式来求直径，于是设 $dp_u$ 表示 $u$ 这个节点子树内以 $u$ 为一个端点的最长路径长。我们用圆方树最常见的方式找到环 ``u->v->...->u`` 后（这里认为读者已经会圆方树了，具体详见代码），考虑怎么转移状态，容易得出对于一组合法的 $(i,j)$ 满足 $j<i$，有 $awa=max(f[i]+f[j]+i-j)$ 的贡献，那怎么快速知道一对 $(i,j)$ 是否合法呢？考虑使用环的惯用套路，将环复制一遍，然后保证 $i-j \leq size-(i-j)$ 的一组 $(i,j)$ 就是合法的了，对于贡献的式子容易用单调队列维护，单调队列里存 $f[j]-j$ 即可。这道题关键的部分就做完了，细节还请读者自己细想，不懂的可以借鉴代码的丑陋做法。

***Code:***

```cpp
#include<bits/stdc++.h>
#define pb push_back
#define pii pair<int,int>
#define fs first
#define sc second
#define il inline
#define re register
using namespace std;
il int read()
{
	re int x=0;
	re char c=getchar();
	while(c<'0'||c>'9')
		c=getchar();
	while(c>='0'&&c<='9'){
		x=x*10+c-'0';
		c=getchar();
	}
	return x;
}
const int N=5e4+6;
struct edge{
	int v,next;
};
edge e[N<<3];
int n,m,k,head[N],f[N],fa[N],awa,dfn[N],low[N],top;
il void add(re int u,re int v)
{
	e[++k].v=v;
	e[k].next=head[u];
	head[u]=k;
	return;
}
il void get(re int u,re int v)
{
	vector<int> V;priority_queue<pii,vector<pii>,less<pii> >q;
	V.pb(u);for(re int i=v;i!=u;i=fa[i])V.pb(i);
	re int sz=V.size();
	V.pb(u);for(re int i=v;i!=u;i=fa[i])V.pb(i);
	for(re int i=0;i<sz*2;i++){
		while(!q.empty()&&q.top().sc<i-sz/2)q.pop();
		if(!q.empty())awa=max(awa,q.top().fs+f[V[i]]+i);
		while(!q.empty()&&q.top().fs<=f[V[i]]-i)q.pop();
		q.push({f[V[i]]-i,i});
	}for(re int i=1;i<sz;i++)
	f[u]=max(f[u],f[V[i]]+min(i,sz-i));
	return;
}
il void tarjan(re int u,re int fa_)
{
	dfn[u]=low[u]=++top;
	for(re int i=head[u];i;i=e[i].next){
		re int v=e[i].v;
		if(v==fa_)
			continue;
		if(!dfn[v]){
			fa[v]=u,tarjan(v,u);
			low[u]=min(low[u],low[v]);
			if(low[v]>dfn[u])awa=max(awa,f[u]+f[v]+1),f[u]=max(f[u],f[v]+1);
		}
		else if(v^fa_)
			low[u]=min(low[u],dfn[v]);
	}
	for(re int i=head[u];i;i=e[i].next){
		re int v=e[i].v;
		if(dfn[v]>dfn[u]&&fa[v]^u)
			get(u,v);
	}awa=max(awa,f[u]);
	return;
}
signed main()
{
	n=read();
	m=read();
	for(re int i=1;i<=m;i++){
		re int k=read(),lt=0;
		for(re int j=1;j<=k;j++){
			re int u=read();
			if(lt)add(lt,u),add(u,lt);
			lt=u;}
	}
	tarjan(1,0);
	printf("%d\n",awa);
	return 0;
}
```
