分析题意，要求的是最小覆盖集就等价于全集减去最大独立集。直接求解最大独立集即可。

首先是不带修改版本，$f_{u,0/1}$ 分别表示选或者不选 $u$ 点。

$$f_{u,0}=\sum\limits_{v} \max\{f_{v,0},f_{v,1}\}$$
$$f_{u,1}=\sum f_{v,0}+a_u$$
 
对于强制选择/不选，就是将点权设置为 $\infty$ 或者 $-\infty$。


我们发现对于每次修改一个点改的只是一条链上面的结果，于是我们可以采用重链剖分。如果能快速在重链上面转移，那么只需要跳 $\log$ 次重链就可以修改出结果了。

考虑使用支持快速对于重链修改的方程，增加一个表示 $g_{u,0/1}$ 分别表示**轻儿子**可选可不选或者全部不选。

$$f_{u,0}=g_{u,0}+\max(f_{son,0},f_{son,1})$$
$$f_{u,1}=g_{u,1}+a_u+f_{son,0}$$

令 $g_{u,1} \gets g_{u,1}+a_u$，于是有 $f_{u,1}=g_{u,1}+f_{son,0}$。
$$\begin{bmatrix}g_{u,0}&g_{u,0}
\\g_{u,1}&-\infty
\end{bmatrix}\begin{bmatrix}f_{son,0}
\\f_{son,1}
\end{bmatrix}=\begin{bmatrix} f_{u,0}
\\f_{u,1}
\end{bmatrix}$$

这是一个方便在重链上转移的方程，对于重链上某点其 $f$ 数组只需要链末尾到该点一路上 $g$ 数组的乘积，乘以链末尾的 $f$ 数组就行了。轻重链交界处，我们需要单独修改一次 $g$ 就行了，这种情况只会出现 $\log$ 次。

矩阵具有结合律，因此可以直接用线段树维护区间矩阵积就行了。

同时，我们发现重链链尾也就是叶子节点上 $f$ 与 $g$ 相等，所以后续维护不需要维护 $f$ 了， 直接用 $g$ 往上乘就行了。


使用树剖，时间复杂度 $O(n\log^2 n)$。

上述算法常数很大。可以使用全局平衡二叉树更快，全局平衡二叉树就是 LCT 的静态版本。

使用重链剖分之后，对于每个重链开一个平衡树来维护。

对于每条重链建立 BST 的过程就是你设一个点的权值为轻子树大小之和，每次找到带权中间分裂开建立左右儿子就行了。

处理链信息的时候比树剖快，这个是单 $\log$ 的。

树链剖分版本。


```cpp
//矩阵转移部分 
struct Matrix{
	int mat[2][2];
	void init(){ memset(mat,INF,sizeof(mat)); }
	void init1(){ memset(mat,0,sizeof(mat)); }
	Matrix operator * (const Matrix &rhs) const {
		Matrix res; res.init();
		for(int i=0;i<2;i++)
			for(int j=0;j<2;j++)
				for(int k=0;k<2;k++) chm(res.mat[i][j],mat[i][k]+rhs.mat[k][j]);
		return res;
	}
	void prework(int i,int x){
		init(); f[i][0]=0; f[i][1]=x;
		mat[0][0]=mat[0][1]=0; mat[1][0]=x; 
	}
	void update(int u,int v,int t){
		f[u][0]+=max(f[v][0],f[v][1]);
		f[u][1]+=f[v][0];
		if(!t) return ; mat[1][0]+=f[v][0];
		mat[0][0]+=max(f[v][0],f[v][1]); mat[0][1]+=max(f[v][0],f[v][1]);
	}
}M[maxn];

//线段树 
struct SegmentTree{
	struct Tree{
		int l,r; Matrix mat;
		#define l(x) tree[x].l
		#define r(x) tree[x].r
		#define mat(x) tree[x].mat
	}tree[maxn<<2];
	void build(int p,int l,int r){
		l(p)=l; r(p)=r;
		if(l==r){ mat(p)=M[id[l]]; return ; }
		int mid=(l+r)>>1;
		build(lc,l,mid); build(rc,mid+1,r);
		mat(p)=mat(lc)*mat(rc); 
	}
	Matrix query(int p,int ql,int qr){
		if(ql<=l(p)&&r(p)<=qr) return mat(p);
		int mid=(l(p)+r(p))>>1;
		if(qr<=mid) return query(lc,ql,qr);
		else if(ql>mid) return query(rc,ql,qr);
		else return query(lc,ql,qr)*query(rc,ql,qr);
	}
	void update(int p,int pos){
		if(l(p)==r(p)){ mat(p)=	M[id[pos]]; return ; }
		int mid=(l(p)+r(p))>>1;
		if(pos<=mid) update(lc,pos);
		else update(rc,pos);
		mat(p)=mat(lc)*mat(rc);
	}
}Seg;

//重链剖分 
struct chain_part{
	int son[maxn],dfn[maxn],fa[maxn];
	int top[maxn],lst[maxn],tot;
	void dfs1(int u,int father){
		sz[u]=1; fa[u]=father; son[u]=0;
		for(auto v:G[u]){
			if(v==fa[u]) continue;
			dfs1(v,u); sz[u]+=sz[v];
			if(sz[v]>sz[son[u]]) son[u]=v;
		}
	}
	void dfs2(int u,int Top){
		dfn[u]=++tot; id[tot]=u; top[u]=Top; lst[Top]=tot;
		if(son[u]){ dfs2(son[u],Top); M[u].update(u,son[u],0); }
		for(auto v:G[u]){
			if(v==fa[u]||v==son[u]) continue;
			dfs2(v,v); M[u].update(u,v,1);
		}
	}
	void update(int u,int x){
		M[u].mat[1][0]+=x-a[u]; a[u]=x;
		while(u){
			Matrix old=Seg.query(1,dfn[top[u]],lst[top[u]]);
			Seg.update(1,dfn[u]); 
			Matrix New=Seg.query(1,dfn[top[u]],lst[top[u]]);
			u=fa[top[u]];
			M[u].mat[1][0]+=New.mat[0][0]-old.mat[0][0];
			M[u].mat[0][0]+=max(New.mat[0][0],New.mat[1][0])-max(old.mat[0][0],old.mat[1][0]);
			M[u].mat[0][1]=M[u].mat[0][0];
		}
	}
	void init(){ sz[tot=0]=0; dfs1(1,0); dfs2(1,1); }
}chain;
```

全局平衡二叉树版本。


```cpp
//矩阵转移部分 
struct Matrix{
	int mat[2][2];
	void init(){ memset(mat,INF,sizeof(mat)); }
	void init1(){ memset(mat,INF,sizeof(mat)); mat[0][0]=mat[1][1]=0; }
	inline Matrix operator * (const Matrix &rhs) const {
		Matrix res; res.init();
		for(int i=0;i<2;i++)
			for(int j=0;j<2;j++)
				for(int k=0;k<2;k++) chm(res.mat[i][j],mat[i][k]+rhs.mat[k][j]);
		return res;
	}
	void prework(int i,int x){
		init(); f[i][0]=0; f[i][1]=x;
		mat[0][0]=mat[0][1]=0; mat[1][0]=x; 
	}
	void update(int u,int v,int t){
		f[u][0]+=max(f[v][0],f[v][1]); f[u][1]+=f[v][0];
		if(!t) return ;
		mat[0][0]+=max(f[v][0],f[v][1]); mat[0][1]+=max(f[v][0],f[v][1]); mat[1][0]+=f[v][0];
	}
}M[maxn],mul[maxn];

//重链剖分 
struct chain_part{
	int son[maxn],dfn[maxn],fa[maxn];
	int lst[maxn],tot;
	void dfs1(int u,int father){
		sz[u]=1; fa[u]=father; son[u]=0;
		for(auto v:G[u]){
			if(v==fa[u]) continue;
			dfs1(v,u); sz[u]+=sz[v];
			if(sz[v]>sz[son[u]]) son[u]=v;
		}
	}
	void dfs2(int u,int Top){
		dfn[u]=++tot; id[tot]=u; top[u]=Top; 
		lst[Top]=tot; sum[tot]=sz[u]-sz[son[u]];
		if(son[u]){ dfs2(son[u],Top); M[u].update(u,son[u],0); }
		for(auto v:G[u]){
			if(v==fa[u]||v==son[u]) continue;
			dfs2(v,v); M[u].update(u,v,1);
		}
	}
	void init(){
		sz[tot=0]=0; mul[0].init1();
		dfs1(1,0); dfs2(1,1); 
	}
}chain;

//平衡树 
struct BST{
	int fa[maxn],ls[maxn],rs[maxn];
	void pushup(int u){ mul[u]=mul[ls[u]]*M[u]*mul[rs[u]]; }
	int build(int l,int r){
		if(l>r) return 0;
		if(l==r){ mul[id[l]]=M[id[l]]; return id[l]; }
		int u=lower_bound(sum+l,sum+r+1,(sum[l-1]+sum[r]+1)>>1)-sum; int x=id[u];
		ls[x]=build(l,u-1); rs[x]=build(u+1,r);
		fa[ls[x]]=x; fa[rs[x]]=x; pushup(x);
		return x;
	}
	void update(int &u,int val){
		M[u].mat[1][0]+=val-a[u]; a[u]=val; pushup(u);
		while(fa[u]){
			if(u==ls[fa[u]]||u==rs[fa[u]]) pushup(u=fa[u]);
			else{
				M[fa[u]].mat[0][0]-=max(f[top[u]][0],f[top[u]][1]); M[fa[u]].mat[1][0]-=f[top[u]][0];
				f[top[u]][0]=max(mul[u].mat[0][0],mul[u].mat[0][1]); f[top[u]][1]=max(mul[u].mat[1][0],mul[u].mat[1][1]);
				M[fa[u]].mat[0][0]+=max(f[top[u]][0],f[top[u]][1]); M[fa[u]].mat[1][0]+=f[top[u]][0];
				M[fa[u]].mat[0][1]=M[fa[u]].mat[0][0];
				pushup(u=fa[u]);
			}
		}
	}
}bst;
```
