这张无向图显然是一棵仙人掌，所以我们直接考虑建出圆方树后再在圆方树上求解。

但是我们发现在圆方树上直接进行 DP 似乎并不可行，所以我们首先记录一个 $val_{0/1,u}$ 表示圆方树上的节点 $u$ 必不选或者必选的权值，然后考虑如何在 dfs 的过程中维护 $val_{0/1,u}$。

不妨先特判一些特殊情况，对于圆方树上的叶子结点 $v$（注意这里一定是圆点），显然 $val_{0.v}=0,val_{1,v}=1$。

而我们知道圆方树上的一条边一定连接一个方点和圆点，接下来我们考虑如何从圆点转移到方点和如何从方点转移到圆点。

这里先讨论方点 $u$ 如何转移到这个方点的父亲 $fa$。

根据圆方树的定义，方点对应了一个点双，在这道题显然对应了一个简单环，由于要转移到 $fa$，所以我们可以钦定 $fa$ 是选还是不选，然后做一次环上的最大独立集的 DP 即可。注意这里拆环成链，并且不包含 $fa$ 这个点，当我们钦定 $fa$ 不选的时候，链的开头和链的结尾是可以一起选的，因为 $fa$ 隔开了链的开头和链的结尾，当我们钦定 $fa$ 必选的时候，链的开头和结尾是必须不选的。

那么这道题就写完了，注意做环上最大独立集的时候需要特判环长为 $2$ 的情况。

```c++
/*略去快读快写和缺省源*/
const int N=5e4+5,M=6e4+5,inf=0x3f3f3f3f;
int n,m,cnt_dcc,cnt_dfn,top,ans;
int dfn[N],low[N],st[N];
bool vis[N],flag[N];
struct Chain_forward_star{
	struct Edge{
		int v,nxt;
	}e[M<<1];
	int n,cnt_edge;
	int head[N];
	void AddEdge(int u,int v){
		e[++cnt_edge]={v,head[u]};
		head[u]=cnt_edge;
	}
}G;
struct Tree{
	int a[N],dp[2][N<<1],val[2][N<<1],pre[N]; 
	vector<int>e[N<<1];
	void AddEdge(int u,int v){
		e[u].push_back(v);
	}
	void solve(int idx,int Locked){
		int cnt=0,now=e[idx][0];
		while(now!=Locked){
			a[++cnt]=now;
			now=pre[now];
		}
		if(cnt==1){//环上只有两个点 
			val[1][Locked]+=val[0][a[1]];
			val[0][Locked]+=max(val[0][a[1]],val[1][a[1]]);
			return ;
		}
		if(cnt==2){
			val[1][Locked]+=val[0][a[1]]+val[0][a[2]];
			val[0][Locked]+=max({val[0][a[1]]+val[1][a[2]],val[1][a[1]]+val[0][a[2]],val[0][a[1]]+val[0][a[2]]});
			return ;
		}
		//如果要选割点，那么第一个点和最后一个点都不能选 
		dp[0][1]=val[0][a[1]];//不选第一个点的情况 
		dp[1][1]=-inf;//选第一个点的情况 
		for(int i=2;i<=cnt;i++){
			dp[0][i]=max(dp[0][i-1],dp[1][i-1])+val[0][a[i]];
			dp[1][i]=dp[0][i-1]+val[1][a[i]];
		} 
		val[1][Locked]+=dp[0][cnt];//最后一个点也不能选 
		//如果不选割点，那么就是一个正常的序列最大独立集问题 
		dp[0][1]=val[0][a[1]];
		dp[1][1]=val[1][a[1]]; 
		for(int i=2;i<=cnt;i++){
			dp[0][i]=max(dp[0][i-1],dp[1][i-1])+val[0][a[i]];
			dp[1][i]=dp[0][i-1]+val[1][a[i]];
		} 
		val[0][Locked]+=max(dp[0][cnt],dp[1][cnt]);
	}
	void dfs(int u,int fa){
		val[0][u]=0,val[1][u]=1;
		for(int v:e[u])
			dfs(v,u);
		if(u>n)solve(u,fa);
	}
}tree;
void Tarjan(int u){
	vis[u]=1;
	dfn[u]=low[u]=++cnt_dfn;
	st[++top]=u;
	for(int i=G.head[u],v;i;i=G.e[i].nxt){
		v=G.e[i].v;
		if(!vis[v]){
			tree.pre[v]=u;
			Tarjan(v);
			tomin(low[u],low[v]);
			if(low[v]>=dfn[u]){
				cnt_dcc++;
				do{
					tree.AddEdge(cnt_dcc+n,st[top]);					
				}while(st[top--]!=v);
				tree.AddEdge(u,cnt_dcc+n);
			}
		}else tomin(low[u],dfn[v]);
	}
}
signed main(){
	read(n),read(m);
	for(int i=1,u,v;i<=m;i++){
		read(u),read(v);
		G.AddEdge(u,v);
		G.AddEdge(v,u);
	}
	for(int i=1;i<=n;i++){
		if(vis[i])continue;
		top=0;
		Tarjan(i);
		tree.dfs(i,0);
		ans+=max(tree.val[0][i],tree.val[1][i]);
	}
	write(ans);
}
```
