容易考虑一个拆点然后是一个匹配状物。但是每个学生有一个意向度排列。有一个想法是，若一个学生当前意向度最高的课程不是他的最终匹配，那你大可以把他往后放，直到他意向度最高的课程恰为他的匹配，就给他放上。

这样能构造方案当且仅当，没有两个点匹配出顺序交错的情况。直接调整并不好做，你考虑只关心每个时刻当前点 $x$ 意向最高的有余量的课程，若其的一个匹配点是 $y$，我们连边 $x\to y$，这样能得到一棵基环树，那么环上的点必然可以匹配上自己意向最高的点，就可以先把环上的点做掉，然后就是子问题。因此答案是可以直接取到最大匹配的，显然这是上界。

复杂度是 $O(n^3)$ 的，但数据实际上貌似保证了 $\sum n$。

```cpp
const int N=505;

int n,m,b[N],k[N],a[N][N],c[N],vis[N],don[N],nd[N];

vec<int> g[N],d[N];
vec<int> cr;
void dfs2(int x){
	vis[x]=2;cr.pub(x);
	for(auto y:g[x])if(vis[y]==1)dfs2(y);
}
void dfs(int x){
	vis[x]=1;
	for(auto y:g[x])
		if(!vis[y])dfs(y);
		else if(vis[y]==1)dfs2(y);
	vis[x]=2;
}

void INIT(){}
void MAIN(){
	read(n,m);
	dc.init(n+m+1);
	rep(i,1,n)dc.adde(0,i,1);
	rep(i,1,m)read(b[i]),dc.adde(n+i,n+m+1,b[i]);
	rep(i,1,n){
		read(k[i]);
		rep(j,1,k[i])read(a[i][j]),dc.adde(i,n+a[i][j],1);
	}
	int ans=dc.maxflow(0,n+m+1);
	put(ans);
	rep(i,1,n)c[i]=0;
	rep(i,1,n)for(int e=dc.hd[i];e;e=dc.ne[e])if(e&1^1&&dc.flow[e])c[i]=dc.to[e]-n,d[c[i]].pub(i);
	rep(i,1,n)don[i]=0;
	rep(I,1,ans){
		rep(x,1,n)g[x].clear();
		rep(x,1,n)if(!don[x]){
			rep(i,1,k[x])if(b[a[x][i]]){
				nd[x]=a[x][i];
				while(d[a[x][i]].size()&&(don[d[a[x][i]].back()]||c[d[a[x][i]].back()]!=a[x][i]))d[a[x][i]].pob();
				if(d[a[x][i]].empty())c[x]=a[x][i],d[a[x][i]].pub(x);
				g[x].pub(d[a[x][i]].back());
				break;
			}
		}
		rep(i,1,n)vis[i]=0;
		cr.clear();
		rep(x,1,n)if(!vis[x])dfs(x);
		for(auto x:cr)put(x,0),don[x]=1,--b[c[x]=nd[x]];
	}
	rep(i,1,n)if(!don[i])put(i,0);else --ans;
	assert(!ans);
	put("");
}
```
