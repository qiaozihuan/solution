## [题目链接](https://www.luogu.com.cn/problem/P9886)

我们可以将冗长的题目简化，对于原图的每一条边，断掉它后的新图，算对于每一个连通块内点的答案的众数的数量之和。

发现断边这个东西不好做，所以优先考虑断边怎么解决。容易发现，有两种情况，一种是断掉没有影响，一种是将原图的一个连通块变成了两个。这两种情况的分界点也很好找，显然是割边，所以我们的第一步就清晰了，做缩点。

接着考虑缩完点后该如何计算每条边的贡献。看数据范围，容易想出时间复杂度为单 $\log$ 的启发式合并，显然我们需要维护的众数是很模板的。我们考虑分开计算子树内的答案和子树外的答案，子树内的不必多说，子树外的情况提一下，我们考虑先加入所有轻儿子的状态，然后计算重儿子的答案，接着枚举每个轻儿子，先删除它子树内的所有状态再边计算边加回来，时间复杂度显然正确。最终时间复杂度 $O(n \log n)$，代码实现时有一点点痛苦，但是没什么细节，就是要注意一下多测清空哦。

*Code*，这边建议仅参考，因为我的代码是分成 $4$ 天完成的（零散时间码的），所以很不适合看，望原谅。


```cpp
#include<bits/stdc++.h>
#define int long long
#define pb push_back
#define pii pair<int,int>
#define fs first
#define sc second
#define il inline
#define re register 
using namespace std;
int read()
{
	int x=0;
	int ff=1;
	char c=getchar();
	while(c<'0'||c>'9'){
		if(c=='-')
			ff=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9'){
		x=x*10+c-'0';
		c=getchar(); 
	}
	return x*ff;
}
const int N=1e5+6;
struct edge{
	int v,next,bh;
};
edge e[2*N];
int t_,n,m,a[N],k,head[N],qwq,awa[N],awa_[N];
int dfn[N],q[N],cnt,top,low[N],t[N];
int son[N],sz[N],mx,b[N],vis[N];
vector<pii> mp[N];
vector<int> d[N];
void init()
{
	k=mx=qwq=cnt=top=0;
	for(int i=0;i<=max(n,m);i++){
		head[i]=b[i]=0;
		son[i]=vis[i]=0;
		sz[i]=t[i]=q[i]=0;
		dfn[i]=low[i]=0;
		awa[i]=awa_[i]=0;
		mp[i].clear();
		d[i].clear();
	}
	return;
}
void tarjan(int u,int fa)
{
	dfn[u]=low[u]=++cnt;
	q[++top]=u,vis[u]=1;
	for(auto x:mp[u]){
		int v=x.fs;
		int bh=x.sc;
		if(bh==fa)
			continue;
		if(!dfn[v]){
			tarjan(v,bh);
			low[u]=min(low[u],low[v]);
		}
		else if(vis[v])
			low[u]=min(low[u],dfn[v]);
	}
	if(low[u]==dfn[u]){
		qwq++;
		while(q[top+1]!=u)
			d[qwq].pb(q[top]),t[q[top]]=qwq,vis[q[top--]]=0;
	}
	return;
}
void add_(int u,int v,int bh)
{
	e[++k].v=v;
	e[k].bh=bh;
	e[k].next=head[u];
	head[u]=k;
	return;
}
void get_son(int u,int fa)
{
	sz[u]=d[u].size();
	for(int i=head[u];i;i=e[i].next){
		int v=e[i].v;
		if(v==fa)
			continue;
		get_son(v,u);
		sz[u]+=sz[v];
		if(sz[v]>sz[son[u]])
			son[u]=v;
	}
	return;
}
void insert(int u,int z)
{
	for(auto x:d[u]){
		vis[b[a[x]]]--;
		if(mx==b[a[x]]&&!vis[b[a[x]]])
			mx=0;
		b[a[x]]+=z;
		mx=max(mx,b[a[x]]);
		vis[b[a[x]]]++;
	}
	return;
}
void add(int u,int fa,int z)
{
	insert(u,z);
	for(int i=head[u];i;i=e[i].next){
		int v=e[i].v;
		if(v==fa)
			continue;
		add(v,u,z);
	}
	return;
}
void dfz_son(int u,int fa,int flag,int x)
{
//	printf("%lld-%lld-%lld-%lld\n",u,fa,flag,x);
	t[x]=top;
	for(int i=head[u];i;i=e[i].next){
		int v=e[i].v;
		if(v==fa||v==son[u])
			continue;
		int bh=e[i].bh;
		dfz_son(v,u,0,bh);
	}
	for(int i=head[u];i;i=e[i].next){
		int v=e[i].v;
		int bh=e[i].bh;
		if(v==son[u])
			dfz_son(v,u,1,bh);
	}
	for(int i=head[u];i;i=e[i].next){
		int v=e[i].v;
		if(v!=son[u]&&v!=fa)
			add(v,u,1);
	}
	insert(u,1);
	awa[x]+=mx;
	if(!flag)
		add(u,fa,-1);
	return;
}
void dfz_fa(int u,int fa,int flag,int x)
{
	awa[x]+=mx;
	insert(u,1);
	for(int i=head[u];i;i=e[i].next){
		int v=e[i].v;
		if(v!=fa&&v!=son[u])
			add(v,u,1);
	}
	for(int i=head[u];i;i=e[i].next){
		int v=e[i].v;
		int bh=e[i].bh;
		if(v==son[u])
			dfz_fa(v,u,1,bh);
	}
	for(int i=head[u];i;i=e[i].next){
		int v=e[i].v;
		int bh=e[i].bh;
		if(v!=fa&&v!=son[u]){
			add(v,u,-1);
			dfz_fa(v,u,1,bh);
		}
	}
	if(!flag)
		add(u,fa,-1);
	return;
}
signed main()
{
	t_=read();
	for(;t_;t_--){
		n=read();
		m=read();
		for(int i=1;i<=n;i++)
			a[i]=read();
		for(int i=1;i<=m;i++){
			int u,v;
			u=read();
			v=read();
			mp[u].pb({v,i});
			mp[v].pb({u,i});
		}
		for(int i=1;i<=n;i++){
			if(dfn[i])
				continue;
			top=0;
			tarjan(i,0);
		}
		for(int i=1;i<=n;i++)
			for(auto x:mp[i])
				if(t[x.fs]!=t[i])
					add_(t[i],t[x.fs],x.sc);
		top=0;
		for(int i=1;i<=qwq;i++){
			if(sz[i])
				continue;
			top++;
			get_son(i,0);
			dfz_son(i,0,0,0);
			dfz_fa(i,0,0,0);
			awa_[top]=awa[0];
			awa[0]=0;
		}
		for(int i=1;i<=qwq;i++)
			awa[0]+=awa_[i];
		if(!awa[1])
			printf("%lld",awa[0]);
		else
			printf("%lld",awa[0]-awa_[t[1]]+awa[1]);
		for(int i=2;i<=m;i++){
			if(!awa[i])
				printf(" %lld",awa[0]);
			else
				printf(" %lld",awa[0]-awa_[t[i]]+awa[i]);
		}
		printf("\n");
		init();
	}
	return 0;
}
```
