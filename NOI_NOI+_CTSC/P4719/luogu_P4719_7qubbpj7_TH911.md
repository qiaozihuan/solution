> [题目传送门](https://www.luogu.com.cn/problem/P4719)
>
> 受相关规范限制，本文以本题为主，[此处](https://cnblogs.com/TH911/p/-/DDP)可能会有更好的阅读学习体验，一些内容也会有细微不同。
>
> 如果没有特殊声明，本文中**所有的矩阵乘法均为广义矩阵乘法**，请不要混淆。
>
> ***
>
> DDP（动态 DP）可用于解决一类**带修改操作**的 DP 问题。一般用来解决树上带有点（边）权修改的 DP 问题。
> 
> ***
>
> $2025/8/4$ 更新：修正一处笔误。

# 朴素 DP

显然需要 DP 求解。不妨钦定 $1$ 为根节点。

设 $f_{x,1},f_{x,0}$ 分别表示是否选择 $x$ 时的 $x$ 子树内的最大权独立集的权值大小。

记 $v_x$ 表示 $x$ 的子节点集，则有：

$$
\begin{aligned}
f_{x,0}&=\sum_{y\in v_x}\max(f_{y,0},f_{y,1})\\
f_{x,1}&=a_x+\sum_{y\in v_x}f_{y,0}
\end{aligned}
$$

答案即 $\max(f_{1,0},f_{1,1})$。

如果不考虑修改，这些东西都可以通过一次 $\mathcal O(n)$ 树形 DP 求出来。

***

容易发现，更新一个点 $i$ 的点权 $a_i$，受到影响的 $f_{x,0},f_{x,1}$ 的 $x$ **必须是 $i$ 的祖先**。

最坏情况下，整棵树为一条链，修改的复杂度便是 $\mathcal O(n)$。总时间复杂度 $\mathcal O(nm)$ 的，我们需要优化这个朴素 DP。

# 广义矩阵乘法

DDP 所利用的，便是矩阵乘法，但是是扩展后的**广义矩阵乘法**。

矩阵乘法能够成立，是因为**乘法具有关于加法的分配律**。即 $a(b+c)=ab+ac$。

注意到加法关于 $\max$ 和 $\min$ **也具有分配律**，即：

$$
\begin{aligned}
a+\max(b,c)&=\max(a+b,a+c)\\
a+\min(b,c)&=\min(a+b,a+c)\\
\end{aligned}
$$

设 $n_A\times m_A$ 的矩阵 $A$，$n_B\times m_B$ 的矩阵 $B$。对于矩阵$A,B$，定义广义矩阵乘法 $A\times B=C$ 为：

$$
C_{i,j}=\max_{k=1}^{m_A}(A_{i,k}+B_{k,j})
$$

广义矩阵乘法同样**满足结合律**。

~~太好了，洛谷有折叠框了。~~

:::info[证明]

设 $n_C\times m_C$ 的矩阵 $C$，令 $m_A=n_B,m_B=n_C$，作广义矩阵乘法 $A\times B\times C$。令：

$$
\begin{aligned}
D&=A\times B\\
E&=D\times C\\
F&=B\times C\\
G&=A\times F\\
\end{aligned}
$$

则有：

$$
\begin{aligned}
D_{i,j}&=\max_{k=1}^{m_A}(A_{i,k}+B_{k,j})\\
E_{i,j}&=\max_{k=1}^{m_B}(D_{i,k}+C_{k,j})\\
&=\max_{k=1}^{m_B}\left(\max_{t=1}^{m_A}(A_{i,t}+B_{t,k})+C_{k,j}\right)\\
&=\max_{k=1}^{m_B}\max_{t=1}^{m_A}(A_{i,t}+B_{t,k}+C_{k,j})\\
F_{i,j}&=\max_{k=1}^{m_B}(B_{i,k}+C_{k,j})\\
G_{i,j}&=\max_{k=1}^{m_A}(A_{i,k}+F_{k,j})\\
&=\max_{k=1}^{m_A}\left(A_{i,k}+\max_{t=1}^{m_B}(B_{k,t}+C_{t,j})\right)\\
&=\max_{k=1}^{m_A}\max_{t=1}^{m_B}(A_{i,k}+B_{k,t}+C_{t,j})\\
&=\max_{t=1}^{m_B}\max_{k=1}^{m_A}(A_{i,k}+B_{k,t}+C_{t,j})\\
\end{aligned}
$$

注意到：

$$
\begin{aligned}
E_{i,j}&=\max_{k=1}^{m_B}\max_{t=1}^{m_A}(A_{i,t}+B_{t,k}+C_{k,j})\\
G_{i,j}&=\max_{t=1}^{m_B}\max_{k=1}^{m_A}(A_{i,k}+B_{k,t}+C_{t,j})\\
\end{aligned}
$$

显然，$E_{i,j}=G_{i,j}$，故 $(AB)C=A(BC)$，即广义矩阵乘法**满足乘法结合律**。

:::

事实上，广义矩阵乘法可以推广到**任意**两种满足分配律的运算，且广义矩阵乘法满足结合律，因此可以用于加速 DP。

## 广义矩阵乘法下的单位矩阵

在广义矩阵乘法下，单位矩阵不像普通矩阵乘法那样，即主对角线均为 $1$，其余为 $0$，而是需要根据实际定义的运算来构造。需要两个特殊值来保证正确性。

例如在关于 $\max$ 和加法的广义矩阵乘法中，单位矩阵为：

$$
\begin{bmatrix}
0&-\infty&\cdots&-\infty\\
-\infty&0&\cdots&-\infty\\
\vdots&\vdots&\ddots&\vdots\\
-\infty&-\infty&\cdots&0
\end{bmatrix}
$$

令单位矩阵为 $I$。

则有：

$$
A_{i,j}=\max_{k=1}^{m_A}(A_{i,k}+I_{k,j})
$$

当 $k=j$ 时，$I_{k,j}=0$ 对于 $\max$ 是**没有影响**的，因此取 $I_{j,j}=0$。

否则，$k\neq j$ 时的答案是不应当被计算的，因此取 $I_{k,j}=-\infty$，**确保**不会取到其他值。

## 代码实现

:::success[参考代码]

```cpp
struct Matrix{
	int n,m;
	int a[2][2];//这里的上限可以自己设置
	Matrix(int nn=0,int mm=-1){//构造函数
		if(mm==-1){
			mm=nn;
		}
		n=nn,m=mm;
	}
	void unit(){//这是单位矩阵,也可以不要
		for(int i=0;i<n;i++){
			for(int j=0;j<m;j++){
				a[i][j]=-inf;
			}
			a[i][i]=0;
		}
	}
	void print(){//用于调试的输出函数，也可以不要
		for(int i=0;i<n;i++){
			for(int j=0;j<m;j++){
				if(a[i][j]==-inf){
					cerr<<setw(5)<<"-inf";
				}else{
					cerr<<setw(4)<<a[i][j];
				}
			}
			cerr<<endl;
		}
	}
};
Matrix operator*(Matrix A,Matrix B){
	Matrix C(A.n,B.m);
	for(int i=0;i<C.n;i++){
		for(int j=0;j<C.m;j++){
			C.a[i][j]=-inf;//inf 如果可能溢出则需要特判，这里取的 0x3f3f3f3f
			for(int k=0;k<A.m;k++){
				C.a[i][j]=max(C.a[i][j],A.a[i][k]+B.a[k][j]);
			}
		}
	}
	return C;
}
Matrix& operator*=(Matrix &A,Matrix B){
	return A=A*B;
}
```

:::

# DDP（动态 DP）

DDP 可以在**广义矩阵乘法**的基础上，利用相关数据结构来优化 DP。

## 树链剖分

发现修改的信息是从修改节点 $i$ 到根节点 $1$ 的一条链上的信息，因此可以尝试使用树链剖分优化。

记 $x$ 的重子节点为 $\textit{son}_x$。

不妨将重子节点和轻子节点的贡献分开算，设 $g_{x,0},g_{x,1}$ 表示是否选 $x$ 时，子树内除重子节点及其子树外的答案。即：

$$
\begin{aligned}
g_{x,0}&=\sum_{y\in v_x}[y\neq\textit{son}_x]\max(f_{y,0},f_{y,1})\\
g_{x,1}&=a_x+\sum_{y\in v_x}[y\neq\textit{son}_x]f_{y,0}
\end{aligned}
$$


则有：
$$
\begin{aligned}
f_{x,0}&=g_{x,0}+\max(f_{\textit{son}_x,0},f_{\textit{son}_x,1})\\
f_{x,1}&=g_{x,1}+f_{\textit{son}_x,0}
\end{aligned}
$$

同 $f_{x,0},f_{x,1}$，对于 $g_{x,0},g_{x,1}$，在修改操作前都可以通过一次 $\mathcal O(n)$ 的树形 DP 求出来。

同时，修改点权 $a_i$ 即修改 $g_{i,1}$。不妨设 $a_i$ 被修改为了 $a_i+\Delta$，则将 $g_{i,1}$ 修改为 $g_{i,1}+\Delta$ 即可。

因为求解 $f_{x,0}$ 不光涉及加减，还涉及取 $\max$，考虑利用广义矩阵乘法（此处基于 $\max$ 和加法，可以依题而定）优化递推，不难设计：
$$
\begin{bmatrix}
f_{x,0}\\
f_{x,1}
\end{bmatrix}
=
\begin{bmatrix}
g_{x,0}&g_{x,0}\\
g_{x,1}&-\infty
\end{bmatrix}
\begin{bmatrix}
f_{\textit{son}_x,0}\\
f_{\textit{son}_x,1}
\end{bmatrix}
$$

称 $\begin{bmatrix}
g_{x,0}&g_{x,0}\\
g_{x,1}&-\infty
\end{bmatrix}$ 为 $x$ 的**转移矩阵**。

现在来考虑修改 $g_{i,1}$，如何加速修改操作。

对于节点 $x$，记 $\textit{father}_x,\textit{top}_x$ 分别为 $x$ 的父节点、$x$ 所在重链链顶节点。

也就是说，对于 $x$ 所在的一条重链，只有链顶 $\textit{top}_x$ 是轻节点。那么修改节点 $i$ 时，**链内有且仅有** $\textit{top}_i$ 的父节点 $\textit{father}_{\textit{top}_i}$ 的转移矩阵会被修改。考虑会修改成什么样。

记 $x$ 所在链的链底节点为 $\textit{bottom}_x$，注意到：

$$
\begin{aligned}
\begin{bmatrix}
f_{x,0}\\
f_{x,1}
\end{bmatrix}
&=
\begin{bmatrix}
g_{x,0}&g_{x,0}\\
g_{x,1}&-\infty
\end{bmatrix}
\begin{bmatrix}
f_{\textit{son}_x,0}\\
f_{\textit{son}_x,1}
\end{bmatrix}
\\
&=
\begin{bmatrix}
g_{x,0}&g_{x,0}\\
g_{x,1}&-\infty
\end{bmatrix}
\begin{bmatrix}
g_{\textit{son}_x,0}&g_{\textit{son}_x,0}\\
g_{\textit{son}_x,1}&-\infty
\end{bmatrix}
\begin{bmatrix}
f_{\textit{son}_{\textit{son}_x},0}\\
f_{\textit{son}_{\textit{son}_x},1}
\end{bmatrix}\\
&=
\begin{bmatrix}
g_{x,0}&g_{x,0}\\
g_{x,1}&-\infty
\end{bmatrix}
\begin{bmatrix}
g_{\textit{son}_x,0}&g_{\textit{son}_x,0}\\
g_{\textit{son}_x,1}&-\infty
\end{bmatrix}
\cdots
\begin{bmatrix}
g_{\textit{father}_{\textit{bottom}_x},0}&g_{\textit{father}_{\textit{bottom}_x},0}\\
g_{\textit{father}_{\textit{bottom}_x},1}&-\infty
\end{bmatrix}
\begin{bmatrix}
f_{\textit{bottom}_x,0}\\
f_{\textit{bottom}_x,1}
\end{bmatrix}\\
\end{aligned}
$$

又注意到 $\textit{bottom}_x$ **必为叶节点**（否则 $\textit{bottom}_x$ 存在子节点，不为链底节点），因此可以确定：

$$
\begin{bmatrix}
f_{\textit{bottom}_x,0}\\
f_{\textit{bottom}_x,1}
\end{bmatrix}
=
\begin{bmatrix}
0\\
a_{\textit{bottom}_x}
\end{bmatrix}
$$

首先，可以通过**线段树维护重链上的转移矩阵**，并同时维护区间乘积，但是需要**注意运算顺序**。此处因为进行了树链剖分，则有 $\textit{dfn}_{x}=\textit{dfn}_{\textit{son}_x}-1$，因此线段树维护时“左乘右”即可。

修改 $g_{i,1}$ 时，只需要**在线段树上单点修改转移矩阵**即可。

之后便是算出 $\begin{bmatrix}f_{\textit{top}_x,0}\\f_{\textit{top}_x,1}\end{bmatrix}$，从而利用 $f_{\textit{top}_x,0},f_{\textit{top}_x,1}$ 更新 $\textit{father}_{\textit{top}_x}$ 的转移矩阵。

考虑到只有 $\mathcal O(\log n)$ 条重链，而线段树单次修改 $\mathcal O(\log n)$，故修改总复杂度 $\mathcal O\left(\log^2n\right)$。

代码实现时，需要注意区分**点的实际编号与点在树链剖分意义下的 DFS 序**。

总时间复杂度：$\mathcal O\left(n+m\log^2 n\right)$。

### 代码实现

建议善用 `namespace` 和 `struct` 进行封装，这样可以提高代码可读性，并易于调试。当然，这可能会在一定程度上导致代码冗长，但是你可以善用编辑器的“折叠”功能。

```cpp
//#include<bits/stdc++.h>
#include<algorithm>
#include<iostream>
#include<cstring>
#include<iomanip>
#include<cstdio>
#include<string>
#include<vector>
#include<cmath>
#include<ctime>
#include<deque>
#include<queue>
#include<stack>
#include<list>
using namespace std;
//#define DEBUG 
constexpr const int N=1e5,inf=0x3f3f3f3f;
int n,a[N+1];
int f[N+1][2],g[N+1][2];
vector<int>edge[N+1];
struct Matrix{
	int n,m;
	int a[2][2];
	Matrix(int nn=0,int mm=-1){
		if(mm==-1){
			mm=nn;
		}
		n=nn,m=mm;
	}
	void unit(){
		for(int i=0;i<n;i++){
			for(int j=0;j<m;j++){
				a[i][j]=-inf;
			}
			a[i][i]=0;
		}
	}
};
Matrix operator*(Matrix A,Matrix B){
	Matrix C(A.n,B.m);
	for(int i=0;i<C.n;i++){
		for(int j=0;j<C.m;j++){
			C.a[i][j]=-inf;
			for(int k=0;k<A.m;k++){
				C.a[i][j]=max(C.a[i][j],A.a[i][k]+B.a[k][j]);
			}
		}
	}
	return C;
}
Matrix& operator*=(Matrix &A,Matrix B){
	return A=A*B;
}
namespace hld{
	int size[N+1],father[N+1],son[N+1];
	void dfs1(int x,int fx){
		father[x]=fx;
		size[x]=1;
		for(int i:edge[x]){
			if(i==fx){
				continue;
			}
			dfs1(i,x);
			size[x]+=size[i];
			if(size[i]>size[son[x]]){
				son[x]=i;
			}
		}
	}
	int top[N+1],bottom[N+1],dfn[N+1],rnk[N+1];
	void dfs2(int x,int topx){
		top[x]=topx;
		static int cnt;
		dfn[x]=++cnt;
		rnk[cnt]=x;
		if(son[x]){
			dfs2(son[x],topx);
			bottom[x]=bottom[son[x]];
			for(int i:edge[x]){
				if(i==father[x]||i==son[x]){
					continue;
				}
				dfs2(i,i);
			}
		}else{
			bottom[x]=x;
		}
	}
	void build(){
		dfs1(1,0);
		dfs2(1,1);
	}
	struct segTree{
		struct node{
			Matrix value;
			int l,r;
		}t[N<<2|1];
		
		Matrix create(int x){
			Matrix ans(2);
			ans.a[0][0]=ans.a[0][1]=g[x][0];
			ans.a[1][0]=g[x][1];
			ans.a[1][1]=-inf;
			return ans;
		}
		void up(int p){
			t[p].value=t[p<<1].value*t[p<<1|1].value;
		}
		void build(int p,int l,int r){
			t[p].l=l,t[p].r=r;
			if(l==r){
				t[p].value=create(rnk[l]);
				return;
			}
			int mid=l+r>>1;
			build(p<<1,l,mid);
			build(p<<1|1,mid+1,r);
			up(p);
		}
		Matrix query(int p,int l,int r){
			if(r<l){
				Matrix ans(2);
				ans.unit();
				return ans;
			}
			if(l<=t[p].l&&t[p].r<=r){
				return t[p].value;
			}
			Matrix ans(2);
			ans.unit();
			if(l<=t[p<<1].r){
				ans*=query(p<<1,l,r);
			}
			if(t[p<<1|1].l<=r){
				ans*=query(p<<1|1,l,r);
			}
			return ans;
		}
		void change(int p,int x){
			if(t[p].l==t[p].r){
				t[p].value=create(rnk[x]);
				return;
			}
			if(x<=t[p<<1].r){
				change(p<<1,x);
			}else{
				change(p<<1|1,x);
			}
			up(p);
		}
	}segTree;
	
	void change(int x,int y){
		g[x][1]+=-a[x]+y;
		a[x]=y;
		segTree.change(1,dfn[x]);
		x=top[x];
		while(x!=1){
			Matrix pl(2,1);
			pl.a[0][0]=0;
			pl.a[1][0]=a[bottom[x]];
			pl=segTree.query(1,dfn[x],dfn[bottom[x]]-1)*pl;
			int fx0=f[x][0],fx1=f[x][1];
			f[x][0]=pl.a[0][0];
			f[x][1]=pl.a[1][0];
			g[father[x]][0]+=max(f[x][0],f[x][1])-max(fx0,fx1);
			g[father[x]][1]+=f[x][0]-fx0;
			segTree.change(1,dfn[father[x]]);
			x=top[father[x]];
		}
	}
	int query(){
		Matrix pl(2,1);
		pl.a[0][0]=0;
		pl.a[1][0]=a[bottom[1]];
		if(1<=dfn[bottom[1]]-1){
			pl=segTree.query(1,1,dfn[bottom[1]]-1)*pl;
		}
		return max(pl.a[0][0],pl.a[1][0]);
	}
}

void dfs(int x,int fx){
	for(int i:edge[x]){
		if(i==fx){
			continue;
		}
		dfs(i,x);
		f[x][0]+=max(f[i][0],f[i][1]);
		f[x][1]+=f[i][0];
	}
	f[x][1]+=a[x];
	g[x][0]=f[x][0]-max(f[hld::son[x]][0],f[hld::son[x]][1]);
	g[x][1]=f[x][1]-f[hld::son[x]][0];
}
void pre(){
	hld::build();
	dfs(1,0);
	hld::segTree.build(1,1,n);
}
int main(){
	/*freopen("test.in","r",stdin);
	freopen("test.out","w",stdout);*/
	
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	
	int m;
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		edge[u].push_back(v);
		edge[v].push_back(u);
	}
	pre();
	while(m--){
		int x,y;
		cin>>x>>y;
		hld::change(x,y);
		cout<<hld::query()<<'\n';
	}
	
	cout.flush();
	 
	/*fclose(stdin);
	fclose(stdout);*/
	return 0;
}
```

# 总结

DDP，其实就是将普通递推式改为了广义矩阵乘法的形式。

这样的好处就是可以维护**转移矩阵**，从而利用数据结构优化。

**一定要注意矩阵乘法运算顺序**。
