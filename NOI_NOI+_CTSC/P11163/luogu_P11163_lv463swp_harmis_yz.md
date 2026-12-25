## 分析

有转移方程：

1. $f_{u}=2\max(f_{lson_u},f_{rson_u})$。$u$ 不是叶子。
2. $f_{u}=w_u$。$u$ 是叶子。

现在有修改操作和询问操作，修改一个叶子的 $w$，查询 $f_s$。

发现其实 $f_{u}$ 就是 $\max \limits_{v\in T(u) }^{}2^{dep_v-dep_u}\times w_v$。其中 $v$ 是 $u$ 子树中的叶子。

然后就很简单了，查询 $\frac{1}{2^{dep_u}}\times \max\limits_{v\in T(u)}^{}2^{dep_v}\times w_v$。这里对 $2$ 取对数找最大值就行了。拍到 DFS 数上线段树维护区间最值时间复杂度 $O(n\log n+(n+q)\log V)$。

## 代码

```cpp
const int N=4e5+10,p=998244353;
int n,q;
struct Tree{
	int l,r;
	double mx;
	int id;
}tr[N<<2];
int dfn[N],id[N],cnt;
double w[N],val[N];
int dep[N],siz[N];
vector<int> e[N];

il void up(int u){
	tr[u].mx=max(tr[ls(u)].mx,tr[rs(u)].mx);
	tr[u].id=(tr[ls(u)].mx==tr[u].mx?tr[ls(u)].id:tr[rs(u)].id);
	return ;
}
il void build(int u,int l,int r){
	tr[u].l=l,tr[u].r=r;
	if(l==r){
		tr[u].mx=w[id[l]];
		tr[u].id=id[l];
		return ;
	}
	int mid=l+r>>1;
	build(ls(u),l,mid),build(rs(u),mid+1,r);
	return up(u),void(0);
}
il void M(int u,int x){
	if(tr[u].l==tr[u].r){
		tr[u].mx=w[id[x]];
		tr[u].id=id[x];
		return ;		
	}
	int mid=tr[u].l+tr[u].r>>1;
	M((x<=mid)?ls(u):rs(u),x); 
	return up(u),void(0);
}
il PII Q(int u,int l,int r){
	if(tr[u].l>=l&&tr[u].r<=r) return PII{tr[u].mx,tr[u].id};
	int mid=tr[u].l+tr[u].r>>1;
	if(l<=mid&&mid< r){
		PII x=Q(ls(u),l,r);
		PII y=Q(rs(u),l,r);
		if(x.x<y.x) x=y;
		return x;
	}
	return Q((l<=mid)?ls(u):rs(u),l,r);
}
il void dfs(int u,int fa){
	dfn[u]=++cnt,id[cnt]=u;
	dep[u]=dep[fa]+1,siz[u]=1;
	for(auto v:e[u]) if(v!=fa){
		dfs(v,u);
		siz[u]+=siz[v];
	}
	return ;
}

il void solve(){
	n=rd,q=rd;
	for(re int i=1;i<=n;++i)
	for(re int j=1;j<=2;++j){
		char c; cin>>c;
		int x=rd;
		if(c=='S'){
			e[i].push_back(x);
			e[x].push_back(i);
		}
		else{
			e[i].push_back(x+n);
			e[x+n].push_back(i);
		}
	}
	for(re int i=1;i<=n+1;++i) val[i+n]=rd;
	dfs(1,0);
	for(re int i=1;i<=n;++i) w[i]=-10.0;
	for(re int i=n+1;i<=2*n+1;++i) w[i]=dep[i]+log2(val[i]*1.0);
	build(1,1,2*n+1);
	while(q--){
		int op=rd;
		if(op==1){
			int k=rd,ww=rd;
			val[k+n]=ww;
			w[k+n]=dep[k+n]+log2(val[k+n]*1.0);
			M(1,dfn[k+n]);
		}
		else{
			int s=rd;
			PII x=Q(1,dfn[s],dfn[s]+siz[s]-1); int u=x.y;
			printf("%lld\n",qmi(qmi(2,dep[s],p),p-2,p)*qmi(2,dep[u],p)%p*(int)val[u]%p);
		}
	}
	return ;
}
```
