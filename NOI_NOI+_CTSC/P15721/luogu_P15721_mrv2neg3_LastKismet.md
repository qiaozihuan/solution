考虑判定，你发现操作形态必然形如值域上从两边到中间逐步操作直到相遇。但你发现一个局面的可行操作方案不是唯一的，直接做可能会算重。

你考虑钦定从 $1$ 一头能拓展就拓展，直到拓展不了然后再从右侧拓展过来。充分性显然，考虑必要性，若此时不合法，要么右侧拓展不过来，否则左右两段没有连边，右侧也无法再往左侧拓展，故而必然不合法。

考虑枚举最后一步合并时的那一条边，分别做其分出的两个连通块。考虑一个连通块，假如起点一定令作根，就是要求从根到叶子的所有路径不降，可以直接树形 DP 每次合并子树序列做。结果与合并顺序无关，故而是可撤销的，于是可以换根 DP 得到所有点为根的答案。

考虑如何不算重，不符合钦定条件仅当钦定的断边连接的两个端点都是各自序列上的最后一个，你发现可以直接在 DP 上开一维 $0/1$ 表示钦定点是否在最后，转移是容易的。

```cpp
const int N=2005;

mint fc[N],iv[N];
il mint C(int n,int m){if(n<0||m<0||n<m)return 0;return fc[n]*iv[m]*iv[n-m];}
void INIT(){
	int n=2000;
	fc[0]=1;rep(i,1,n)fc[i]=fc[i-1]*i;
	iv[n]=1/fc[n];per(i,n,1)iv[i-1]=iv[i]*i;
}

int n;
vec<int> G[N];
pii es[N];

int sz[N],tsz[N];
mint f[N][2],g[N][2];
mint tf[N][2];
void dfs0(int x,int fa){
	f[x][0]=f[x][1]=g[x][0]=g[x][1]=0;
	sz[x]=0;f[x][0]=1;
	for(auto y:G[x])if(y!=fa){
		dfs0(y,x);
		f[x][0]*=f[y][0]*C(sz[x]+sz[y],sz[y]);
		sz[x]+=sz[y];
	}
	++sz[x];
}
void dfs1(int x,int fa){
	--sz[x];
	g[x][1]=f[x][0]*f[fa][1]*C(sz[x]+sz[fa]-1,sz[x]);
	g[x][0]=f[x][0]*(f[fa][0]*C(sz[x]+sz[fa],sz[x])+f[fa][1]*C(sz[x]+sz[fa]-1,sz[fa]));
	++sz[x];
	for(auto y:G[x])if(y!=fa){
		tf[x][0]=f[x][0],tf[x][1]=f[x][1],tsz[x]=sz[x];
		f[x][0]/=f[y][0]*C(sz[x]-1,sz[y]);
		sz[x]-=sz[y],--sz[x];
		f[x][1]=f[x][0]*f[fa][1]*C(sz[x]+sz[fa]-1,sz[x]);
		f[x][0]*=f[fa][0]*C(sz[x]+sz[fa],sz[x])+f[fa][1]*C(sz[x]+sz[fa]-1,sz[fa]);
		sz[x]+=sz[fa],++sz[x];
		dfs1(y,x);
		f[x][0]=tf[x][0],f[x][1]=tf[x][1],sz[x]=tsz[x];
		g[x][0]+=g[y][0],g[x][1]+=g[y][1];
	}
}
void solve(int x,int fa){
	int ss=G[x].size();if(fa)--ss;
	f[x][0]=f[x][1]=g[x][0]=g[x][1]=0;
	if(!ss)return g[x][1]=1,void();
	dfs0(x,fa);
	g[x][0]=f[x][0];
	if(ss==1){
		f[x][0]=0,f[x][1]=1;sz[x]=1;
		for(auto y:G[x])if(y!=fa){
			dfs1(y,x);
			g[x][0]+=g[y][0],g[x][1]+=g[y][1];
		}
	}else{
		for(auto y:G[x])if(y!=fa){
			tf[x][0]=f[x][0],tf[x][1]=f[x][1],tsz[x]=sz[x];
			f[x][0]/=f[y][0]*C(sz[x]-1,sz[y]),sz[x]-=sz[y];
			dfs1(y,x);
			f[x][0]=tf[x][0],f[x][1]=tf[x][1],sz[x]=tsz[x];
			g[x][0]+=g[y][0],g[x][1]+=g[y][1];
		}
	}
}

mint ans;
void MAIN(){
	read(n);
	rep(i,2,n){int a,b;read(a,b);G[a].pub(b),G[b].pub(a);es[i]={a,b};}
	solve(1,0);ans+=g[1][0]+g[1][1];
	rep(e,2,n){
		auto [a,b]=es[e];
		solve(a,b),solve(b,a);
		ans+=g[a][0]*g[b][0]*2+g[a][0]*g[b][1]+g[a][1]*g[b][0];
	}put(ans);
}
```
