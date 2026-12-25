前置芝士：树链剖分 矩阵乘法 线段树

如果去掉修改操作这道题是简单的，所以我们先考虑静态问题，再尝试带上修改。

为方便描述，我们约定 $w_i$ 表示 $i$ 号节点的权值，$\text{subtree}_i$ 表示以 $i$ 为根的子树，$\text{Fa}_i$ 表示 $i$ 号节点的父亲节点，$\text{son}_i$ 表示对树进行重链剖分后 $i$ 号节点的重儿子，$\text{Top}_i$ 表示 $i$号节点所在的重链的顶端，$\text{End}_i$ 表示 $i$ 号节点所在的重链的底端。

容易看出，静态的问题可以用树形 dp 解决。设 $f_{i,0}$ 和 $f_{i,1}$ 分别表示不选/选 $i$ 号点时 $\text{subtree}_i$ 的最大权独立集的权值，那么容易发现：

$$\left\{\begin{matrix}
 f_{i,0}=\displaystyle\sum_{\text{Fa}_j=i}\max(f_{j,0},f_{j,1})\\
f_{i,1}=\displaystyle\sum_{\text{Fa}_j=i}f_{j,0}+w_i
\end{matrix}\right.$$

现在考虑修改操作如何完成。

我们可以将 dp 式子改写一下：

$$\left\{\begin{matrix}
 f_{i,0}=\displaystyle \max(f_{\text{son}_i,0},f_{\text{son}_i,1})+\sum_{\text{Fa}_j=i,j\neq\text{son}_i}\max(f_{j,0},f_{j,1})\\
f_{i,1}=\displaystyle f_{\text{son}_i,0}+\sum_{\text{Fa}_j=i,j\neq\text{son}_i}f_{j,0}+w_i
\end{matrix}\right.$$

令

$$\left\{\begin{matrix}
a_{i,0}=\displaystyle\sum_{\text{Fa}_j=i,j\neq\text{son}_i}f_{j,0}+w_i\\
a_{i,1}=\displaystyle\sum_{\text{Fa}_j=i,j\neq\text{son}_i}\max(f_{j,0},f_{j,1})
\end{matrix}\right.$$

于是

$$\left\{\begin{matrix}
 f_{i,0}=\displaystyle \max(f_{\text{son}_i,0},f_{\text{son}_i,1})+a_{i,1}\\
f_{i,1}=\displaystyle f_{\text{son}_i,0}+a_{i,0}
\end{matrix}\right.$$

考虑将这个式子改写成矩阵乘法的形式。首先，我们需要了解 max + 矩阵乘法。

假设这里有一个 $x\times y$ 的矩阵 $A$ 和一个 $y\times z$ 的矩阵 $B$，设 $C=A\oplus B$，则

$$c_{i,j}=\max_{k=1}^n \{a_{i,k}+b_{k,j}\}(i\in\left[1,x\right],j\in\left[1,z\right])$$

其中 $\oplus$ 表示 max + 矩阵乘法。max + 矩阵乘法满足结合律，即 $(A\oplus B)\oplus C=A\oplus(B\oplus C)$。然而它**并不满足交换律**。

接下来我们可以改写式子了：

$$\begin{bmatrix}
 f_{i,0}\\
f_{i,1}
\end{bmatrix}=
\begin{bmatrix}
 a_{i,1} & a_{i,1}\\
 a_{i,0} & -\infty
\end{bmatrix}\oplus\begin{bmatrix}
 f_{\text{son}_i,0}\\
f_{\text{son}_i,1}
\end{bmatrix}$$

证明是容易的，将上述式子按 max + 矩阵乘法的定义展开即可。

令

$$G_i=\begin{bmatrix}
 a_{i,1} & a_{i,1}\\
 a_{i,0} & -\infty
\end{bmatrix}$$

$$F_i=\begin{bmatrix}
 f_{i,0}\\
f_{i,1}
\end{bmatrix}$$

则

$$\begin{aligned}F_i&=G_i\oplus F_{\text{son}_i}\\&=G_i\oplus G_{son_i}\oplus F_{\text{son}_{\text{son}_i}}\\&=G_i\oplus G_{\text{son}_i}\oplus G_{\text{son}_{\text{son}_i}}\oplus\dots\oplus G_{\text{End}_i}\oplus  F_{\text{son}_{\text{End}_i}}\end{aligned}$$

由于 $\text{End}_i$ 没有儿子，所以

$$F_i=G_i\oplus G_{\text{son}_i}\oplus G_{\text{son}_{\text{son}_i}}\oplus\dots\oplus G_{\text{End}_i}\oplus \begin{bmatrix}
0\\
0
\end{bmatrix}$$

所以如果我们能快速求出 $G_i\oplus G_{\text{son}_i}\oplus G_{\text{son}_{\text{son}_i}}\oplus\dots\oplus G_{\text{End}_i}$，那么我们就可以快速求出任意一个点的 $F_i$。

由于一条重链中所有点的 dfn 序连续，所以可以用线段树维护 $G_i$ 的积。修改也是简单的。假设需要修改 $x$ 点的 $w_x$，则我们需要线段树上修改 $G_x$。同时，$\text{Top}_x$ 也是 $\text{Fa}_{\text{Top}_x}$ 的轻儿子（除非 $\text{Top}_x$ 是根节点），所以 $f_{\text{Top}_x,0}$ 和 $f_{\text{Top}_x,1}$ 发生改变之后 $G_{\text{Fa}_{\text{Top}_x}}$ 也会改变。因此修改时我们需要沿重链不断向上跳并不断进行修改。这样就做完了，时间复杂度 $O(m\log^2n)$（修改时需要向上跳 $O(\log n)$ 次，每跳一次都要进行一次线段树单点修改）。

注意：由于 $\oplus$ 不具有交换律，所以如果根据我的做法来写代码，线段树上合并的时候必须用左子区间的矩阵积乘上右子区间的矩阵积。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=3e5+10;
struct matrix{
	long long a[3][3];
	matrix (){
		a[1][1]=a[1][2]=a[2][1]=a[2][2]=-1e18;
	}
	matrix operator*(matrix x)const{//矩阵乘法
		matrix ans;
		for(int i=1;i<=2;i++)
			for(int j=1;j<=2;j++)
					ans.a[i][j]=-1e18;
		for(int i=1;i<=2;i++)
			for(int j=1;j<=2;j++)
				for(int k=1;k<=2;k++)
					ans.a[i][j]=max(ans.a[i][j],a[i][k]+x.a[k][j]);
		return ans;
	}
};
int w[maxn];
long long a[maxn][3],f[maxn][3];
struct node{
	int l,r;
	matrix mat;
}t[maxn<<2];//线段树
int n,root,q;
int tot,dfn[maxn],tp[maxn],fa[maxn],son[maxn],df[maxn],End[maxn],vis[maxn];
vector<int> v[maxn];
void dfs(int u,int fat){
	vis[u]=1;
	int maxs=-1;
	fa[u]=fat;
	for(auto i:v[u]){
		if(i!=fat){
			dfs(i,u);
			End[u]+=End[i];
			if(End[i]>maxs) son[u]=i,maxs=End[i];
		}
	}
	End[u]++;
}
void dfs1(int u,int t){//树剖+树形 dp
	tp[u]=t;
	dfn[u]=++tot;
	df[tot]=u;
	if(son[u]) dfs1(son[u],t),End[u]=End[son[u]];
	else{
		End[u]=u;
		f[u][1]=w[u];
		a[u][0]=w[u];
		return;
	}
	a[u][0]=w[u];
	for(auto i:v[u])
		if(i!=son[u]&&i!=fa[u]) dfs1(i,i),a[u][0]+=f[i][0],a[u][1]+=max(f[i][0],f[i][1]);
	f[u][1]=max(f[u][1],f[son[u]][0]+a[u][0]);
	f[u][0]=max(f[u][0],max(f[son[u]][0],f[son[u]][1])+a[u][1]);
}
void build(int p,int l,int r){//建树
	t[p].l=l,t[p].r=r;
	if(l==r){
		t[p].mat.a[1][1]=a[df[l]][1];
		t[p].mat.a[1][2]=a[df[l]][1];
		t[p].mat.a[2][1]=a[df[l]][0];
		t[p].mat.a[2][2]=-1e18;
		return;
	}
	int mid=l+r>>1;
	build(p<<1,l,mid),build(p<<1|1,mid+1,r);
	t[p].mat=t[p<<1].mat*t[p<<1|1].mat;//左子区间乘上右子区间
}
void change(int p,int x,matrix ma){//单点修改
	if(t[p].l==t[p].r){
		t[p].mat=ma;
		return;
	}
	int mid=t[p].l+t[p].r>>1;
	if(x<=mid) change(p<<1,x,ma);
	else change(p<<1|1,x,ma);
	t[p].mat=t[p<<1].mat*t[p<<1|1].mat;//左子区间乘上右子区间
}
matrix query(int p,int l,int r){//查询
	if(t[p].l>=l&&t[p].r<=r) return t[p].mat;
	int mid=t[p].l+t[p].r>>1;
	if(r<=mid) return query(p<<1,l,r);
	if(l>mid) return query(p<<1|1,l,r);
	return query(p<<1,l,r)*query(p<<1|1,l,r);//左子区间乘上右子区间
}
void changeit(int x,long long k){//修改
	a[x][0]-=w[x];
	w[x]=k;
	a[x][0]+=w[x];
	matrix ma;
	ma.a[1][1]=a[x][1];
	ma.a[1][2]=a[x][1];
	ma.a[2][1]=a[x][0];
	ma.a[2][2]=-1e18;
	change(1,dfn[x],ma);
	while(x){//要跳到根节点
		ma=query(1,dfn[tp[x]],dfn[End[x]]);
		if(fa[tp[x]]) a[fa[tp[x]]][1]-=max(f[tp[x]][0],f[tp[x]][1]),a[fa[tp[x]]][0]-=f[tp[x]][0];
		f[tp[x]][0]=max(ma.a[1][1],ma.a[1][2]);
		f[tp[x]][1]=max(ma.a[2][1],ma.a[2][2]);
		if(fa[tp[x]]) a[fa[tp[x]]][1]+=max(f[tp[x]][0],f[tp[x]][1]),a[fa[tp[x]]][0]+=f[tp[x]][0];//修改链顶的父亲节点的 a 数组
		x=fa[tp[x]];
		if(x){//修改链顶的父亲节点的 G 矩阵
			ma.a[1][1]=a[x][1];
			ma.a[1][2]=a[x][1];
			ma.a[2][1]=a[x][0];
			ma.a[2][2]=-1e18;
			change(1,dfn[x],ma);
		}
	}
}
int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++) cin>>w[i];
	for(int i=1;i<n;i++){
		int x,y;
		cin>>x>>y;
		v[x].emplace_back(y),v[y].emplace_back(x);
	}
	root=1;
	dfs(root,0),dfs1(root,root);//重链剖分
	build(1,1,n);
	for(int i=1;i<=q;i++){
		int x;
		long long k;
		cin>>x>>k;
		changeit(x,k);
		matrix ma=query(1,1,dfn[End[root]]);
		f[root][0]=max(ma.a[1][1],ma.a[1][2]);
		f[root][1]=max(ma.a[2][1],ma.a[2][2]);
		cout<<max(f[root][0],f[root][1])<<'\n';
	}
}
```
