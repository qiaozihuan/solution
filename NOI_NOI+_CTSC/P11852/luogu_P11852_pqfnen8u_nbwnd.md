### P11852 [TOIP 2023] 公路

考虑无解就是两个点不在同一个边双内部。

考虑到这个最小瓶颈路相关，我们想到 MST，先建出来，然后一个一个加入剩下的边，我们就变成了动态维护边双。

但显然我们可以直接使用并查集即可。

并且这玩意暴力就是对的，我们发现其实一个点最多被向上合并 $O(n)$ 次，所以我们暴力跳路径然后合并并查集。

然后考虑求答案，可以直接开一个 vector 维护并查集内的点，然后在暴力合并 vector 时合并，也可以考虑我们把并查集建出来，合并时新建一个点，并将点权设为该边边权，然后答案就是两点的 $lca$。

我觉得第二个做法好写的多。

貌似还是可以优化的，不过 $O(m \log m + n^2\alpha(n)+q\log n)$ 或者 $O(m \log m + n^2\alpha(n)+q)$ 都足以通过。

::::info[code]
```cpp
const int N=2e6+15;

int h[N],to[N],ne[N],idx=0;
vector<int> mp[N];
struct line
{
	int u,v,w;
}li[N];
int fa[N],fa1[N],fa2[N][21];
int dep[N];
int val[N];
int n,m,q,cnt;
bool tag[N];

bool cmp(line x,line y)
{
	return x.w<y.w;
}

void add(int u,int v)
{
	to[++idx]=v;
	ne[idx]=h[u];
	h[u]=idx;
}

int find(int x)
{
	if(x==fa[x]) return x;
	return fa[x]=find(fa[x]);
}

void dfs1(int u,int f)
{
	fa1[u]=f;
	dep[u]=dep[f]+1;
	for(int i=h[u];i!=-1;i=ne[i])
	{
		int v=to[i];
		if(v==f) continue;
		dfs1(v,u);
	}
}

void merge(int u,int v,int rt,int w)
{
	val[rt]=w;
	mp[rt].push_back(u);
	mp[rt].push_back(v);
	fa2[u][0]=rt;
	fa2[v][0]=rt;
	fa[u]=rt;
	fa[v]=rt;
	fa[rt]=rt;
}

void push(int u,int v,int rt,int w)
{
	if(dep[v]>dep[u]) swap(u,v);
	while(dep[u]>dep[v]) 
	{
		if(find(u)!=find(rt))
			merge(find(u),find(rt),++cnt,w);
		u=fa1[u];
	}
	while(u!=v) 
	{
		if(find(u)!=find(rt))
			merge(find(u),find(rt),++cnt,w);
		if(find(v)!=find(rt))
			merge(find(v),find(rt),++cnt,w);
		u=fa1[u];
		v=fa1[v];
	}
	if(find(u)!=find(rt))
		merge(find(u),find(rt),++cnt,w);
}

void dfs2(int u)
{
	for(int i=1;i<=20;i++)
		fa2[u][i]=fa2[fa2[u][i-1]][i-1];
	dep[u]=dep[fa2[u][0]]+1;
	for(auto v:mp[u]) dfs2(v);
}

int get_lca(int u,int v)
{
	if(dep[v]>dep[u]) swap(u,v);
	for(int i=20;i>=0;i--)
		if(dep[fa2[u][i]]>=dep[v])
			u=fa2[u][i];
	if(u==v) return u;
	for(int i=20;i>=0;i--)
		if(fa2[u][i]!=fa2[v][i])
			u=fa2[u][i],v=fa2[v][i];
	return fa2[u][0];
}

signed main()
{
	memset(h,-1,sizeof h);
	cin>>n>>m;
	cnt=n;
	for(int i=1;i<=m;i++)
		cin>>li[i].u>>li[i].v>>li[i].w;
	sort(li+1,li+m+1,cmp);
	for(int i=1;i<=n;i++) fa[i]=i;
	for(int i=1;i<=m;i++)
	{
		int u=li[i].u;
		int v=li[i].v;
		if(find(u)==find(v)) continue;
		tag[i]=1;
		fa[find(v)]=find(u);
		add(u,v),add(v,u);
	}
	dfs1(1,0);
	for(int i=1;i<=n;i++) fa[i]=i;
	for(int i=1;i<=m;i++)
	{
		if(tag[i]) continue;
		int u=li[i].u;
		int v=li[i].v;
		int w=li[i].w;
		if(find(u)==find(v)) continue;
		push(u,v,find(u),w);
	}
	for(int i=1;i<=cnt;i++)
		if(!fa2[i][0]) dfs2(i);
	cin>>q;
	while(q--)
	{
		int u,v;
		cin>>u>>v;
		if(find(u)!=find(v)) cout<<-1<<endl;
		else cout<<val[get_lca(u,v)]<<endl;
	}
	return 0;
}
```
::::
