## 分析

考虑 DP。定义状态函数 $f_{i,0/1}$ 表示走到点 $i$，且现在没有或有船时的最小代价。记 $v$ 为上一步的点，$u$ 为当前点。那么有：

$$
f_{u,0}=\min(f_{v,0},f_{v,1})+w1_{v,u}\\
f_{u,1}=\min(f_{v,1}+w2_{v,u},f_{v,0}+L+w2_{v,u})
$$

其中 $w1_{u,v}=a_i,w2_{u,v}=a_i +z_i(a_i-z_i)$。

边权转点权。

$$
f_{u,0}=\min(f_{v,0},f_{v,1})+w1_{u}\\
f_{u,1}=\min(f_{v,1}+w2_{u},f_{v,0}+L+w2_{u})
$$

我们树剖维护，写成矩阵的形式：

$$
\begin{bmatrix} f_{n-1,0} & f_{n-1,1} \end{bmatrix}
\begin{bmatrix} w1_u & w2_u+L \\ w1_u & w2_u \end{bmatrix}
=
\begin{bmatrix} f_{n,0} & f_{n,1} \end{bmatrix}
$$

这是个 $(\min,+)$ 矩阵。做完了，时间复杂度 $O(n\log^2 n)$。

## 代码

```cpp
const int N=2e5+10;
int n,L,m;
int w1[N],w2[N],w3[N];
struct node{int y,a,z,type;};
vector<node> e[N];
struct Tree{
	int l,r;
	int c[2][2][2];
}tr[N<<2];
int dep[N],siz[N],mson[N],f[N];
int top[N],dfn[N],id[N],cnt;

il void dfs1(int u,int fa){
	f[u]=fa,dep[u]=dep[fa]+1,siz[u]=1;
	for(auto v:e[u])
	if(v.y!=fa){
		dfs1(v.y,u);
		siz[u]+=siz[v.y];
		if(siz[mson[u]]<siz[v.y]) mson[u]=v.y;
		w1[v.y]=v.a;
		w2[v.y]=v.a+(v.type==0?(-1):1)*v.z;//从v到u 
		w3[v.y]=v.a+(v.type==1?(-1):1)*v.z;//从u到v 
	}
	return ;
}
il void dfs2(int u,int tp){
	top[u]=tp,dfn[u]=++cnt,id[cnt]=u;
	if(mson[u]) dfs2(mson[u],tp);
	for(auto v:e[u])
	if(v.y!=f[u]&&v.y!=mson[u]) dfs2(v.y,v.y);
	return ;
}
il void up(Tree &u,Tree x,Tree y){
	for(re int i=0;i<2;++i)
	for(re int j=0;j<2;++j)
		u.c[0][i][j]=min(y.c[0][i][0]+x.c[0][0][j],y.c[0][i][1]+x.c[0][1][j]);
	for(re int i=0;i<2;++i)
	for(re int j=0;j<2;++j)
		u.c[1][i][j]=min(x.c[1][i][0]+y.c[1][0][j],x.c[1][i][1]+y.c[1][1][j]);	
	return ;
}
il void build(int u,int l,int r){
	tr[u].l=l,tr[u].r=r;
	if(l==r){
		int x=id[l];
		memset(tr[u].c,0x3f,sizeof(tr[u].c));
		tr[u].c[0][0][0]=tr[u].c[0][1][0]=w1[x];
		tr[u].c[0][0][1]=w2[x]+L,tr[u].c[0][1][1]=w2[x];
		tr[u].c[1][0][0]=tr[u].c[1][1][0]=w1[x];
		tr[u].c[1][0][1]=w3[x]+L,tr[u].c[1][1][1]=w3[x];
		return ;		
	}
	int mid=l+r>>1;
	build(ls(u),l,mid),build(rs(u),mid+1,r);
	return up(tr[u],tr[ls(u)],tr[rs(u)]),void(0);
}
il Tree query(int u,int l,int r){
	if(tr[u].l>=l&&tr[u].r<=r) return tr[u];
	int mid=tr[u].l+tr[u].r>>1;
	if(l<=mid&&mid< r){
		Tree res;
		memset(&res,0x3f,sizeof(res));
		up(res,query(ls(u),l,r),query(rs(u),l,r));
		return res;
	}
	if(l<=mid) return query(ls(u),l,r);
	if(mid< r) return query(rs(u),l,r);
}
il int Query(int x,int y){
	Tree A,B,V;
	memset(&A,0x3f,sizeof(A));
	memset(&B,0x3f,sizeof(B));
	memset(&V,0x3f,sizeof(V));
	for(re int k=0;k<2;++k)
	for(re int i=0;i<2;++i)
		A.c[k][i][i]=B.c[k][i][i]=0;
	while(top[x]!=top[y]){
		if(dep[top[x]]>=dep[top[y]]){
			Tree U=query(1,dfn[top[x]],dfn[x]);
			x=f[top[x]],up(A,U,A);
		}
		else{
			Tree U=query(1,dfn[top[y]],dfn[y]);
			y=f[top[y]],up(B,U,B);
		}
	}
	if(dep[x]>dep[y]){
		Tree U=query(1,dfn[y]+1,dfn[x]);
		up(A,U,A);
	}
	if(dep[y]>dep[x]){
		Tree U=query(1,dfn[x]+1,dfn[y]);
		up(B,U,B);		
	}
	for(re int i=0;i<2;++i)
	for(re int j=0;j<2;++j) swap(A.c[0][i][j],A.c[1][i][j]);
	up(A,A,B),V.c[1][0][0]=0,up(V,V,A);
	return min(V.c[1][0][0],V.c[1][0][1]);
}

il void solve(){
	n=rd,L=rd,m=rd;
	for(re int i=1;i< n;++i){
		int u=rd,v=rd,a=rd,z=rd,type=rd;
		e[u].push_back({v,a,z,type}),
		e[v].push_back({u,a,z,type^1});
	}
	dfs1(1,0),dfs2(1,1),build(1,1,n);
	while(m--){
		int x=rd,y=rd;
		printf("%lld\n",Query(x,y));
	}
    return ;
}
```
