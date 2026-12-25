注意到大可钦定先统一往上跳再往下走，因为需要代价因此可以把一次睡觉和一次跳跃合并到一起，以 $2$ 的代价往上跳 $b_k-1$ 步。显然叶子不准跳。

首先每个点往上跳的过程是本质相同的，考虑先处理出 $f(i)$ 表示往上跳 $i$ 步的最小代价，然而注意到跳的时候必须保证祖先存在，不过其实不影响，只要保证树高不小于每一步 $b$，超出的部分可以视作预先睡到下面再开跳，这样只要终点在树内就可以。先只考虑往上跳，然后从高往地取后缀 $\min$ 状物即可。往上跳步长和不超过 $2$ 倍树高即可，否则因为每步不超过树高故不优。

那么 $u\to v$ 的代价即为 $f(\mathrm{dep}(u)-\mathrm{dep}(\mathrm{lca}(u,v)))+\mathrm{dep}(v)-\mathrm{dep}(\mathrm{lca}(u,v))$，吗，并不是，因为题目给出了一组树链剖分，跳出这条链就回不来了，所以不能直接这么做。不过我们关心 $\mathrm{lca}(u,v)$ 所在链链头，将求 $f$ 的过程中的上界改为链头高度，跑出来的 $f$ 就是对的了，所有链总长为 $n$ 所以大可对每条链求一遍 $f$。

那么我们枚举 $u$ 然后大力跳链，跳到一条链就处理终点在这条链上的贡献，题目条件天然带长剖性质，因此每个点最多跳 $O(\sqrt n)$ 次。最终复杂度 $O(nm+n\sqrt n)$。

```cpp
const int N=2e5+5,M=105;

int n,m;
int fa[N];
vec<int> g[N];
int b[M],son[N];

int ht[N],tp[N];
vec<ll> f[N],s[N];
void dfs(int x,int top){
	tp[x]=top;ht[x]=0;
	if(~son[x])dfs(son[x],top),ht[x]=ht[son[x]]+1;
	for(auto y:g[x])if(y!=son[x])dfs(y,y);
	if(top==x){
		f[x].assign(ht[x]*2+1,inf);f[x][0]=0;
		rep(i,0,ht[x])rep(j,1,m)if(b[j]<=ht[x]&&i+b[j]-1<=ht[x]*2)chmin(f[x][i+b[j]-1],f[x][i]+2);
		per(i,ht[x]*2,1)chmin(f[x][i-1],f[x][i]+1);
		s[x].assign(ht[x]+2,0);per(i,ht[x],0)s[x][i]=s[x][i+1]+(f[x][i]==inf?0:f[x][i]);
	}
}

ll ans;

void INIT(){}
void MAIN(){
	read(n,m);
	rep(i,1,n)g[i].clear();
	rep(i,2,n)read(fa[i]),g[fa[i]].pub(i);
	rep(i,1,n)read(son[i]);
	rep(i,1,m)read(b[i]);
	dfs(1,1);
	ans=0;
	rep(u,1,n)if(~son[u]){
		for(int x=u;x;x=fa[tp[x]]){
			if(f[tp[x]][ht[x]-ht[u]]<inf)ans+=f[tp[x]][ht[x]-ht[u]]*(ht[x]+1)+1ll*ht[x]*(ht[x]+1)/2;
			ans+=s[tp[x]][ht[x]+1-ht[u]]-s[tp[x]][ht[tp[x]]+1-ht[u]];
		}
	}
	put(ans);
}
```
