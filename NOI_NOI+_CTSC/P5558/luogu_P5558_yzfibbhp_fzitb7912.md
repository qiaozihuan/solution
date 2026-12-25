## 分析

考虑暴力。

这体面有点不好看，实际上就是在求 $s$ 到 $t$ 路径上的最长不下降子序列长度。注意到 $leaf_i \le 5$，考虑直接定义 $f_{i,j}$ 表示从 $s$ 走到 $i$，子序列结尾的值为 $j$ 时的最长长度。我们进行树剖，那么对于一个区间，有：$f_{i,j}=f_{i-1,j},f_{i,a_i}=\max(f_{i-1,a_i},(f_{i-1,j}+1)[j \le a_i])$。注意到 $f_i$ 转移的不同情况只与 $a_i$ 有关，写成矩阵的形式：

$$\begin{bmatrix} f_{n-1,1}& f_{n-1,2} &  f_{n-1,3}&f_{n-1,4}&f_{n-1,5}\end{bmatrix}\begin{bmatrix}[a_n=1]& [a_n=2]& [a_n=3] &[a_n=4]&[a_n=5]\\ -inf & [a_n=2]& [a_n=3]&[a_n=4]&[a_n=5]\\ -inf & -inf& [a_n=3]&[a_n=4]&[a_n=5]\\ -inf&-inf&-inf&[a_n=4]&[a_n=5]\\ -inf&-inf&-inf &-inf&[a_n=5]\end{bmatrix}=\begin{bmatrix}  f_{n,1}&f_{n,2}&f_{n,3}&f_{n,4}&f_{n,5}\end{bmatrix}$$

然后这是个 $(max,+)$ 的矩阵，就做完了。时间复杂度 $O(a^3m\log^2 n),a=5$。优化成 $O(a^2m\log^2 n)$ 应该就行了。

## 代码

```cpp
const int N=1e5+10,p=998244353;
int n,m,val[N];
vector<pii> e[N];
int dep[N],siz[N],mson[N],f[N];
int top[N],dfn[N],id[N],cnt;
struct Tree{
	int l,r;
	int c[2][5][5];
}tr[N<<2];

il void up(Tree &u,Tree x,Tree y,int k){
	if(k==0){
		for(re int i=0;i<5;++i)
		for(re int j=0;j<5;++j) 
			u.c[k][i][j]=max({ 
				x.c[k][i][0]+y.c[k][0][j],
				x.c[k][i][1]+y.c[k][1][j],
				x.c[k][i][2]+y.c[k][2][j],
				x.c[k][i][3]+y.c[k][3][j],
				x.c[k][i][4]+y.c[k][4][j]});
	}
	else{
		for(re int i=0;i<5;++i)
		for(re int j=0;j<5;++j) 
			u.c[k][i][j]=max({ 
				y.c[k][i][0]+x.c[k][0][j],
				y.c[k][i][1]+x.c[k][1][j],
				y.c[k][i][2]+x.c[k][2][j],
				y.c[k][i][3]+x.c[k][3][j],
				y.c[k][i][4]+x.c[k][4][j]});		
	}
	return ;
}
il void build(int u,int l,int r){
	tr[u].l=l,tr[u].r=r;
	if(l==r){
		memset(tr[u].c,-0x3f,sizeof(tr[u].c));
		for(re int k=0;k<2;++k)
		for(re int i=0;i<5;++i)
		for(re int j=0;j<5;++j)
		if(val[id[l]]==i+1&&j<=i) tr[u].c[k][j][i]=1;
		else if(j==i) tr[u].c[k][j][i]=0;
		return ;
	} 
	int mid=l+r>>1;
	build(ls(u),l,mid),build(rs(u),mid+1,r);
	return up(tr[u],tr[ls(u)],tr[rs(u)],0),up(tr[u],tr[ls(u)],tr[rs(u)],1),void(0);
}
il Tree query(int u,int l,int r){
	if(tr[u].l>=l&&tr[u].r<=r) return tr[u];
	int mid=tr[u].l+tr[u].r>>1;
	if(l<=mid&&mid< r){
		Tree ans;
		memset(&ans,-0x3f,sizeof(ans));
		Tree x=query(ls(u),l,r),y=query(rs(u),l,r);
		up(ans,x,y,0),up(ans,x,y,1);
		return ans;
	}
	if(l<=mid) return query(ls(u),l,r);
	if(mid< r) return query(rs(u),l,r); 
}
il void dfs1(int u,int fa){
	f[u]=fa,dep[u]=dep[fa]+1,siz[u]=1;
	for(auto v:e[u])
	if(v.x!=fa){
		dfs1(v.x,u),siz[u]+=siz[v.x],val[v.x]=v.y;
		if(siz[v.x]>mson[u]) mson[u]=v.x;
	}
	return ;
} 
il void dfs2(int u,int tp){
	top[u]=tp,dfn[u]=++cnt,id[cnt]=u;
	if(mson[u]) dfs2(mson[u],tp);
	for(auto v:e[u])
	if(v.x!=f[u]&&v.x!=mson[u]) dfs2(v.x,v.x);
	return ;
}
il int Query(int x,int y){
	Tree res1,res2;
	memset(&res1,-0x3f,sizeof(res1)),
	memset(&res2,-0x3f,sizeof(res2));
	for(re int k=0;k<2;++k)
	for(re int i=0;i<5;++i) res1.c[k][i][i]=res2.c[k][i][i]=0;
	while(top[x]!=top[y]){
		if(dep[top[x]]>=dep[top[y]]){
			Tree res=query(1,dfn[top[x]],dfn[x]);x=f[top[x]];
			Tree res_=res1;
			up(res1,res,res_,0),
			up(res1,res,res_,1);
		}
		else{
			Tree res=query(1,dfn[top[y]],dfn[y]);y=f[top[y]];
			Tree res_=res2;
			up(res2,res,res_,0),
			up(res2,res,res_,1);			
		}
	}
	if(dep[x]> dep[y]){
		Tree res=query(1,dfn[y]+1,dfn[x]);
		Tree res_=res1;
		up(res1,res,res_,0),
		up(res1,res,res_,1);
	}
	if(dep[y]> dep[x]){
		Tree res=query(1,dfn[x]+1,dfn[y]);
		Tree res_=res2;
		up(res2,res,res_,0),
		up(res2,res,res_,1);
		
	}
	
	for(re int i=0;i<5;++i)
	for(re int j=0;j<5;++j) swap(res1.c[0][i][j],res1.c[1][i][j]);
	up(res1,res1,res2,0);
	int Max=0;
	for(re int i=0;i<5;++i)
	for(re int j=0;j<5;++j) Max=max(Max,res1.c[0][i][j]);
	return Max;	
}

il void solve(){
	n=rd;
	for(re int i=1;i< n;++i){
		int u=rd,v=rd,w=rd;
		e[u].push_back({v,w}),
		e[v].push_back({u,w});
	}
	m=rd,dfs1(1,0),dfs2(1,1),build(1,1,n);
	while(m--){
		int u=rd,v=rd;
		printf("%lld\n",Query(u,v));
	}
    return ;
}
```
