模拟赛这题放 T1 直接给我搞破防了，我真的存在脑子吗。

题目意思是说要给每个点染色，让每个颜色相同的点构成的导出子图的每个点的度数均为奇数。

首先手玩一下发现无解当且仅当一个连通块是大小是奇数。

必要性是显然的，考虑导出子图中至少有一个有奇数个节点，这个图的度数之和也为奇数，这和度数之和等于 $2m$ 矛盾。

不妨猜测这个是充要条件，实际上确实是充要条件。

然后构造方案，考虑有建棵 dfs 树，我们在这个 dfs 树上求答案。

考虑经典方法删叶子，我们找到最深的叶子 $u$，其父节点为 $v$，我们对 $v$ 的儿子个数 $k$ 做分类讨论。

如果 $k$ 是奇数那么直接把 $v$ 这棵子树删掉，然后这棵子树全部染一样的颜色。

如果 $k$ 是偶数并且对于所有儿子 $u'$ 都不存在返祖边与其相连，那么我们把所有儿子节点删掉，标记 $u'$ 和 $v$ 染一样的颜色。

如果有返祖边连接，那么我们找到有返祖边的节点 $u_0$，将 $u_0$ 连到最深的一条返祖边上面即可。

最深的叶子结点用堆维护，时间复杂度 $O(m+n\log n)$。
```
const int N=1e5+5,inf=1e9+7;
int n,m,T;
vector<int> to[N],tr[N],ft[N];
void add(int a,int b){to[a].pb(b),to[b].pb(a);}
int fa[N],sz[N],dep[N],dsu[N];
bool vis[N];
int find(int x){
	if(x==dsu[x])return x;
	return dsu[x]=find(dsu[x]);
}
priority_queue<pii> q;
bool cmp(int u,int v){return dep[u]>dep[v];}
void dfs0(int u){
	sz[u]=1; vis[u]=1;
	q.push(mkp(dep[u],u));
	for(int v:to[u]){
		if(!vis[v])tr[u].pb(v),dep[v]=dep[u]+1,fa[v]=u,dfs0(v),sz[u]+=sz[v];
		else if(v!=fa[u] && dep[v]<dep[u])ft[u].pb(v);
	}
	sort(ft[u].begin(),ft[u].end(),cmp);
}
bool del[N];
void solve(){
	n=read(),m=read();
	for(int i=1;i<=n;i++)to[i].clear();
	for(int i=1;i<=n;i++)ft[i].clear();
	for(int i=1;i<=n;i++)tr[i].clear();
	for(int i=1;i<=n;i++)vis[i]=del[i]=fa[i]=0;
	while(m--)add(read(),read());
	bool flag=0;
	for(int i=1;i<=n;i++)dsu[i]=i;
	for(int rt=1;rt<=n;rt++)if(!vis[rt]){
		while(!q.empty())q.pop();
		dep[rt]=1,dfs0(rt);
		if(sz[rt]%2==1){flag=1; break;}
		while(!q.empty()){
			int _v=q.top().se,_d=q.top().fi; q.pop();
			if(del[_v]||(_d!=dep[_v]))continue;
			int u=fa[_v];
			if(!u)break;
			int k=0,ck=0;
			for(int v:tr[u])if(!del[v]){
				k++;
				if(!ft[v].empty())ck=1;
			}		
			if(k%2==1){
				for(int v:tr[u])if(!del[v])dsu[v]=u,del[v]=1;
				del[u]=1;
			}		
			else if(ck){
				for(int v:tr[u])if(!del[v])if(!ft[v].empty()){ 
					int _f=ft[v][0];
					fa[v]=_f,tr[_f].pb(v); dep[v]=dep[_f]+1;
					ft[v].erase(ft[v].begin());
					for(int _v:tr[u])if(!del[_v])if(_v!=v)del[_v]=1,dsu[_v]=u;
					del[u]=1; q.push(mkp(dep[v],v));
					break;
				}
			}
			else for(int v:tr[u])if(!del[v])dsu[v]=u,del[v]=1;
		}
	}				
	if(flag)printf("-1");
	else for(int i=1;i<=n;i++)printf("%d ",find(i));
	printf("\n");
}
int main(){
	freopen("xiaruize.in","r",stdin);
	freopen("xiaruize.out","w",stdout);
	T=read();
	while(T--)solve();
	return 0;
}
//  Think twice,code once
```
