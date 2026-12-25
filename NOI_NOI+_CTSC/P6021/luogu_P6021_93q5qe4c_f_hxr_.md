~~萌新刚学 DDP 正好发一下题解~~

## 题意

给定一颗以 $1$ 号结点为根的有根树。每个点都有一个权值 $val_i$。删去一个点的代价也是 $val_i$。每次询问给出一个 $u$，问你：在 $u$ 的子树内删去若干点使得 $u$ 的子树内的每一个叶子都无法到达 $u$，求最小代价是多少。

**允许把 $u$ 和叶子结点删掉。**

**修改是将点权增加而不是重新设置。**

## 分析

我们定义 $f_u$ 为：删除 $u$ 子树内的若干结点，使得 $u$ 的每个叶子无法到达 $u$ 的最小代价。

则：

$$ f_u = \min(val_u,\sum_{v \in son_u}f_v) $$

特别地，当 $u$ 为叶子结点时，令 $f_u = val_u$。

题目中要求修改，考虑 DDP。~~我太蒟蒻了不会线段树二分~~

将式子的 $\sum$ 部分展开成轻儿子和重儿子两部分：

$$ f_u = \min(val_u,\sum_{v \in lingtson_u}f_v + f_{heavyson}) $$

然后令 $g_u = \sum_{v \in lingtson_u}f_v$，就有：

$$ f_u = \min(val_u,g_u + f_{heavyson}) $$

尝试将其改为矩阵乘法的形式，定义广义矩阵乘法 $C=A*B$ 为：

$$C_{i,j}=\min_{k}(A_{i,k}+B_{k,j})$$

将刚才的式子改写广义矩阵乘法的形式，就有：

$$ \begin{bmatrix} 
 g_u & val_u\\
   0 &     0 
\end{bmatrix}

*

\begin{bmatrix}
f_{heavyson}\\
0
\end{bmatrix}

=

\begin{bmatrix}
f_u\\
0
\end{bmatrix}

$$

最后再用线段树维护下矩阵连乘积就行了。

还有一个需要注意的是，程序实现上叶子结点存的矩阵是 $2 \times 2$ 而不是 $ 2 \times 1 $ 的，叶子结点 $u$ 的矩阵的**左上角**一定要是 $f_u$，即 $val_u$。至于其地方我没怎么试。~~不过至少右上角可以是 $114514$。~~

就像这样：

$$
\begin{bmatrix}
f_{leaf}& 114514\\
0 & 0
\end{bmatrix}
$$

为了方便修改，我在线段树外也用了一个额外的数组存每个结点的转移矩阵，详情看[代码](https://www.luogu.com.cn/record/141592014)。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const LL maxn=3e5+7;
const LL inf=1e9+7;
LL N,Q,f[maxn];
struct Matrix{
	LL dat[2][2];
	Matrix(){dat[0][0]=dat[0][1]=dat[1][0]=dat[1][1]=0;}
	void Set(LL aa,LL bb,LL cc,LL dd){dat[0][0]=aa;dat[0][1]=bb;dat[1][0]=cc;dat[1][1]=dd;}
	void PRT(){//DeBug
    	putchar('\n');
    	cout<<dat[0][0]<<' '<<dat[0][1]<<endl;
    	cout<<dat[1][0]<<' '<<dat[1][1]<<endl;
	}
}M[maxn];
Matrix operator*(const Matrix &A,const Matrix &B){
	Matrix ret;
	ret.dat[0][0]=min(A.dat[0][0]+B.dat[0][0],A.dat[0][1]+B.dat[1][0]);
	ret.dat[0][1]=min(A.dat[0][0]+B.dat[0][1],A.dat[0][1]+B.dat[1][1]);	
	ret.dat[1][0]=min(A.dat[1][0]+B.dat[0][0],A.dat[1][1]+B.dat[1][0]);	
	ret.dat[1][1]=min(A.dat[1][0]+B.dat[0][1],A.dat[1][1]+B.dat[1][1]);	
return ret;}
struct SegmentTree{
	LL ls[maxn<<1],rs[maxn<<1],root=1,tot=1;
	Matrix DAT[maxn<<1];
	void pushup(LL p){DAT[p]=DAT[ls[p]]*DAT[rs[p]];}
	void pushdown(LL p){if(!ls[p])ls[p]=++tot;if(!rs[p])rs[p]=++tot;}
	void ModifyPoint(LL p,LL L,LL R,LL inx,LL aa,LL bb,LL cc,LL dd){
		if(L>=R){
			DAT[p].dat[0][0]=aa;DAT[p].dat[0][1]=bb;
			DAT[p].dat[1][0]=cc;DAT[p].dat[1][1]=dd;
		return;}
		pushdown(p);LL mid=(L+R)>>1;
		if(inx<=mid)ModifyPoint(ls[p],L,mid,inx,aa,bb,cc,dd);
		else ModifyPoint(rs[p],mid+1,R,inx,aa,bb,cc,dd);
	pushup(p);}
	void ModifyPoint(LL inx,LL aa,LL bb,LL cc,LL dd){ModifyPoint(root,1,N,inx,aa,bb,cc,dd);}
	Matrix QueryRange(LL p,LL L,LL R,LL ql,LL qr){
		if(ql<=L&&R<=qr)return DAT[p];
		pushdown(p);LL mid=(L+R)>>1;
		if(qr<=mid)return QueryRange(ls[p],L,mid,ql,qr);
		if(ql>=mid+1)return QueryRange(rs[p],mid+1,R,ql,qr);
		return QueryRange(ls[p],L,mid,ql,qr)*QueryRange(rs[p],mid+1,R,ql,qr);
		
	}
	Matrix QueryRange(LL ql,LL qr){return QueryRange(root,1,N,ql,qr);}
};
struct ZLPF{
	LL head[maxn<<1],nxt[maxn<<1],to[maxn<<1],cnt_edge;
	LL dep[maxn],Fa[maxn],size[maxn],dfn[maxn],Hson[maxn],Hd[maxn],End[maxn],dfs_clock;
	LL A[maxn];
	SegmentTree SEG;
	void AddEdge(LL u,LL v){
		nxt[++cnt_edge]=head[u];to[cnt_edge]=v;head[u]=cnt_edge;
		nxt[++cnt_edge]=head[v];to[cnt_edge]=u;head[v]=cnt_edge;
	}
	void dfs1(LL u,LL v){
		Fa[u]=v;dep[u]=dep[v]+1;size[u]=1;
		for(LL i=head[u];i;i=nxt[i]){
			if(to[i]==v)continue;
			dfs1(to[i],u);size[u]+=size[to[i]];
			if(size[to[i]]>size[Hson[u]])Hson[u]=to[i];
		}
	}
	void dfs2(LL u,LL top){
		dfn[u]=++dfs_clock;Hd[u]=top;End[top]=dfn[u];
		M[u].dat[0][1]=A[u];
		if(!Hson[u]){f[u]=M[u].dat[0][0]=A[u];M[u].dat[0][1]=114514;return;}dfs2(Hson[u],top);
		for(LL i=head[u];i;i=nxt[i]){
			if(to[i]==Fa[u]||to[i]==Hson[u])continue;
			dfs2(to[i],to[i]);
			M[u].dat[0][0]+=f[to[i]];
		}
		f[u]=min(A[u],f[Hson[u]]+M[u].dat[0][0]);
	}
	void init(){
		scanf("%lld",&N);
		for(LL i=1;i<=N;i++)scanf("%lld",&A[i]);
		for(LL i=1;i<N;i++){LL a,b;scanf("%lld %lld",&a,&b);AddEdge(a,b);}
		dfs1(1,0);dfs2(1,1);
		for(int i=1;i<=N;i++)
			SEG.ModifyPoint(dfn[i],M[i].dat[0][0],M[i].dat[0][1],M[i].dat[1][0],M[i].dat[1][1]);
	}
	LL QueryOnTree(LL u){
		Matrix qwq=SEG.QueryRange(dfn[u],End[Hd[u]]);
		return qwq.dat[0][0];
	}
	void ModifyOnTree(LL u,LL xx){
		if(size[u]==1)M[u].dat[0][0]+=xx;
		M[u].dat[0][1]+=xx;A[u]+=xx;
		Matrix BFS,AFO;
		while(u){
			BFS=SEG.QueryRange(dfn[Hd[u]],End[Hd[u]]);
			SEG.ModifyPoint(dfn[u],M[u].dat[0][0],M[u].dat[0][1],M[u].dat[1][0],M[u].dat[1][1]);
			AFO=SEG.QueryRange(dfn[Hd[u]],End[Hd[u]]);
			u=Fa[Hd[u]];if(!u)break;
			M[u].dat[0][0]+=AFO.dat[0][0]-BFS.dat[0][0];
		}
	}
	void solve(){
		scanf("%lld",&Q);
		while(Q--){
			char op;LL u,xx;
			scanf(" %c",&op);
			if(op=='C'){scanf(" %lld %lld",&u,&xx);
				ModifyOnTree(u,xx);
			}else if(op=='Q'){scanf(" %lld",&u);
				printf("%lld\n",QueryOnTree(u));	
			}
		}
	}
}Tree;
int main(){ 
	Tree.init();
	Tree.solve();
	return 0;
}
```
