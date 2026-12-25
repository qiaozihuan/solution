Kruskal 重构树做法实现相对复杂？

---

先确定删边顺序。

删第 $i$ 条边对点权和的贡献是 $2|V_L||V_R|c_{e_i}$，组合意义是被分开的点对数量乘上 $c_{e_i}$，也就是每个 $u\ne v$ 的点对都在分开它们的边处贡献。上界为所有路径最大值之和，从大往小删即可取到（只考虑 $c_{e_i}$ 序列的）严格最大值，不用管疲惫度，字典序就加入编号排序。

把删边倒着看成加边，得到一个 Kruskal 重构树。则每一刻的每个连通块都在重构树上是一个区间，只需区间加单点修改全局和，可以树状数组维护。

```cpp
typedef long long ll;
const int N=1e5+5,Z=N+N;
int n,eu[N],ev[N],ew[N],od[N];

ll S,tr[N];
inline void U(int l,int r,ll k){
	S+=(r-l+1)*k;for(l--;r>l;r&=r-1)tr[r]+=k;for(;l>r;l&=l-1)tr[l]-=k;
}
inline ll Q(int p){ll x=0;for(;p<=n;p+=p&-p)x+=tr[p];return x;}
int fa[Z],lc[Z],rc[Z];
inline int fd(int x){for(;x^fa[x];x=fa[x]=fa[fa[x]]);return x;}
int dc,L[Z],R[Z];
void dfs(int u){
	L[u]=dc+1;if(u<=n)dc++;else{dfs(lc[u]);dfs(rc[u]);}R[u]=dc;
}
inline void main(){
	scanf("%d",&n);
	for(int i=1;i<n;i++)scanf("%d%d%d",&eu[i],&ev[i],&ew[i]);
	iota(od+1,od+n,1);stable_sort(od+1,od+n,[&](int x,int y){return ew[x]>ew[y];});
	iota(fa+1,fa+n+n,1);
	for(int i=n-1;i;i--)
		fa[lc[n+i]=fd(eu[od[i]])]=fa[rc[n+i]=fd(ev[od[i]])]=n+i;
	dfs(n+1);
	ll x=0,y=0,u,k;
	for(int i=1;i<n;i++){
		U(L[lc[n+i]],R[lc[n+i]],(ll)ew[od[i]]*(R[rc[n+i]]-R[lc[n+i]]));
		U(L[rc[n+i]],R[rc[n+i]],(ll)ew[od[i]]*(L[rc[n+i]]-L[lc[n+i]]));
		scanf("%lld%lld",&u,&k);u^=x;k^=x;
		U(L[u],L[u],k-Q(L[u]));y^=x=S;
	}
	printf("%lld\n",y);
}
```
