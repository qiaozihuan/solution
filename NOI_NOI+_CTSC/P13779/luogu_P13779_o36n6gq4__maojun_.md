相当于构造一个黑白平分的染色方案使得不存在长为 $k$ 的同色链。

不考虑数量的情况下黑白染色是合法的，考虑在此基础上调整构造。

$k=1$ 一定无解。$k=2$ 无法调整，黑白染色数量不对就没救了。

否则感受一下 flip 一个连通块是比较优秀的，事实上这样最坏只会导致出现长度为 $3$ 的同色路径。

所以对于 $k>3$ 可以把点按某个喜欢的拓扑序排列，取一个前缀 flip。不妨设不 flip 时白不超过 $\frac n2$，则 flip 完时白不少于 $\frac n2$，每次多 flip 一个数变化是连续的，一定经过零点。

同时可以编一个暴力：$f_{u,i,c,j}$ 表示以 $u$ 为根子树选 $i$ 个黑点，$u$ 颜色为 $c$，以 $u$ 为端点的最长链长为 $j$ 是否合法。枚举所有东西暴力转移，复杂度 $O(n^2k^2)$。注意到 $k=3$ 时 $n\le10^3$，可以通过。构造就再跑一遍。

```cpp
inline void NO(){puts("xwx");}
inline void YES(){puts("Ciallo~");}
const int N=1e6+5;
int n,k;
const int E=N<<1;
int tot,hd[N],to[E],nxt[E];
inline void Add(int u,int v){to[++tot]=v;nxt[tot]=hd[u];hd[u]=tot;}
#define go(ck) for(int i=hd[u];i;i=nxt[i])if(int v=to[i];ck)

bool cl[N];
inline void rep(){
	vector<int>A,B;
	for(int i=1;i<=n;i++)(cl[i]?A:B).emplace_back(i);
	if(A.size()>B.size())swap(A,B);
	if(A.size()==(n>>1)){
		YES();
		for(int i=1;i<=n;i++)
			printf("%d ",i&1?B[i>>1]:A[i-1>>1]);
	}else NO();
}
namespace SLV1{		// k=2
	void dfs(int u,int f){
		go(v^f){cl[v]=!cl[u];dfs(v,u);}
	}
	inline void slv(){dfs(1,0);rep();}
}
namespace SLV2{		// k=3
	const int N=1e3+5;
	int sz[N];int f[N][2][N],g[N][2][N];vector<int>sn[N];
	void dfs1(int u,int fa){
		sz[u]=1;f[u][0][0]=f[u][1][1]=2;
		go(v^fa){
			dfs1(v,u);sn[u].emplace_back(v);
			for(int x=0;x<2;x++)for(int i=0;i<=sz[u];i++)for(int p=1;p<3;p++)if(f[u][x][i]>>p&1)
				for(int y=0;y<2;y++)for(int j=0;j<=sz[v];j++)for(int q=1;q<3;q++)if(f[v][y][j]>>q&1){
					if(x==y&&p+q<3)g[v][x][i+j]|=1<<max(p,q+1);
					if(x!=y)g[v][x][i+j]|=1<<p;
				}
			sz[u]+=sz[v];
			for(int x=0;x<2;x++)for(int i=0;i<=sz[u];i++)f[u][x][i]=g[v][x][i];
		}
	}
	void dfs2(int u,int _x,int _i,int _p){
		memset(f[u],0,sizeof*f);f[u][0][0]=f[u][1][1]=2;
		int z=sn[u].size();cl[u]=_x;
		for(int e=z-1;~e;e--){
			int v=sn[u][e];sz[u]-=sz[v];
			auto h=e?g[sn[u][e-1]]:f[u];
			for(int x=0;x<2;x++)for(int i=0;i<=sz[u];i++)for(int p=1;p<3;p++)if(h[x][i]>>p&1)
				for(int y=0;y<2;y++)for(int j=0;j<=sz[v];j++)for(int q=1;q<3;q++)if(f[v][y][j]>>q&1){
					if(x==y&&p+q<3&&_x==x&&_i==i+j&&_p==max(p,q+1)){
						dfs2(v,y,j,q);_x=x;_i=i;_p=p;goto out;
					}
					if(x!=y&&_x==x&&_i==i+j&&_p==p){
						dfs2(v,y,j,q);_x=x;_i=i;_p=p;goto out;
					}
				}
			out:;
		}
	}
	inline void slv(){
		if(n<3){
			YES();
			for(int i=1;i<=n;i++)printf("%d ",i);puts("");
			return;
		}
		dfs1(1,0);
		for(int x=0;x<2;x++)for(int p=1;p<3;p++)
			if(f[1][x][n/2]>>p&1){dfs2(1,x,n/2,p);return rep();}
		NO();
	}
}
namespace SLV3{		// k>3
	int dc,dn[N],bk[N];
	void dfs(int u,int f){
		bk[dn[u]=++dc]=u;go(v^f){cl[v]=!cl[u];dfs(v,u);}
	}
	inline void slv(){
		dfs(1,0);
		int x=count(cl+1,cl+n+1,0),y=n-x;
		if(min(x,y)==n/2)return rep();
		for(int i=1;i<=n;i++){
			int u=bk[i];
			x-=!cl[u];y-=cl[u];cl[u]^=1;x+=!cl[u];y+=cl[u];
			if(min(x,y)==n/2)return rep();
		}
	}
}
inline void main(){
	scanf("%d%d",&n,&k);
	for(int i=1,u,v;i<n;i++){scanf("%d%d",&u,&v);Add(u,v);Add(v,u);}
	if(k==1)return NO();
	if(k==2)return SLV1::slv();
	if(k==3)return SLV2::slv();
	SLV3::slv();
}
```
