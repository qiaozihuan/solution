### 题意
* 对于每个 $k \in [1,n]$，你要选择 $k$ 个带权点，以最大化带权重心的数量，你需要求出这个数量。

有一个刻画是，选 $\frac k 2$ 条端点互异的路径，使得路径交最大。

$k$ 是奇数的话，就是多选一个点，所以只能有一个带权重心。

考虑一个点有两颗子树大小 $\ge \frac k 2$，就一定能构造出路径集合，使其在重心链上。

如果以原树重心为根（一个点的最大子树包含重心），那么我们只用判定一个点的子树大小。

那么倒序枚举 $k$，子树大小 $\ge \frac k 2$ 的点构成了包含根的连通块，这个连通块的直径就是最长的重心链。

动态维护连通块直径即可。

精细实现 $O(n)$，我采用的是 $O(n\log n)$。

:::info[code]
```cpp
#include <bits/stdc++.h>
#define fi first
#define se second 
#define all(x) x.begin(),x.end()
#define lb(x) (x&-x)
using namespace std;
using ll=long long;
using pii=pair<int,int>;
using ull=unsigned long long;
using uint=unsigned int;
template<typename T> void chkmin(T &x,T y){ if(y<x) x=y; }
template<typename T> void chkmax(T &x,T y){ if(x<y) x=y; }
typedef vector<ll> poly;
const int N=2e5+5;
int n,sz[N],rt,st[N][20],dfn[N],tim,dep[N],ans[N];
vector<int>e[N],t[N];
void dfs0(int u,int fa){
	int mxp=0; sz[u]=1;
	for(int v:e[u]) if(v^fa)
		dfs0(v,u),sz[u]+=sz[v],chkmax(mxp,sz[v]);
	if(max(mxp,n-sz[u])<=n/2) rt=u;
}
void dfs1(int u,int fa){
	st[dfn[u]=++tim][0]=fa,dep[u]=dep[fa]+1,sz[u]=1;
	for(int v:e[u]) if(v^fa) dfs1(v,u),sz[u]+=sz[v];
	t[sz[u]].emplace_back(u);
}
inline int cmp(int x,int y){ return dep[x]<dep[y]?x:y; }
int lca(int x,int y){
	if(x==y) return x; if((x=dfn[x])>(y=dfn[y])) swap(x,y);
	int k=__lg(y-x++); return cmp(st[x][k],st[y-(1<<k)+1][k]);
}
inline int dis(int x,int y){ return dep[x]+dep[y]-2*dep[lca(x,y)]; }
void Meguru(){
	scanf("%d",&n);
	for(int i=1,u,v;i<n;i++)
		scanf("%d%d",&u,&v),
		e[u].emplace_back(v),
		e[v].emplace_back(u);
	dfs0(1,0),dfs1(rt,0);
	for(int j=1;j<20;j++) for(int i=1;i+(1<<j)-1<=n;i++)
		st[i][j]=cmp(st[i][j-1],st[i+(1<<j-1)][j-1]);
	int p=rt,q=rt,d=0;
	for(int i=n,j=n/2;i;i--){
		if(j>=i/2){
			for(int k:t[j]){
				int ndq=dis(p,k),ndp=dis(k,q);
				if(d>=ndq&&d>=ndp) continue;
				if(ndq>d&&ndq>ndp) d=ndq,q=k;
				else d=ndp,p=k;
			} --j;
		} ans[i]=d+1;
	}
	for(int i=1;i<=n;i++)
		printf("%d\n",i&1?1:ans[i]);
}
int main(){
	int T=1;
	while(T--) Meguru();
	return 0;
}
```

:::
