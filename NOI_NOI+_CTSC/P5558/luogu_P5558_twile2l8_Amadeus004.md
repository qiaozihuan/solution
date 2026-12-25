> 并肩长谈过多少往事
> 
> 恍然间黄昏已至
> 
> 以为一双知己做了一世
> 
> 从来不过如此
> 

本来想找一道 DDP 的练手题，结果这道题目这么有诗意，那就不得不写篇题解了

## 简化题意
给出一颗树，每条边有边权，每次查询路径 $S\rightarrow T$ 上边权形成的最长不降子序列的长度。$1\le N\le 3\times 10^4,1\le M\le3\times 10^5$。

## 思路
记题目中询问的起点为 $S$，终点为 $T$，它们的最近公共祖先为 $\operatorname {LCA}(S,T)$。
### Step 1
题目中求的是边权，不太好做，在选取一个点作为根建树后，将每个点连向其父亲的边权作为它的点权。特别地，计算 $S\rightarrow T$ 的答案时，$\operatorname {LCA}(S,T)$ 的点权不计入贡献，故根节点的点权也无需考虑赋值。

### Step 2
 考虑题目所求，设 $f_{u}$ 为以点 $u$ 为结尾的最长上升子序列长度，转移方程为 $$f_{u}=\max_{1\le v<u}(f_v+1)[leaf_v\le leaf_u]$$
 这样做时间复杂度是 $\Theta(n^2)$ 的；另一种求法是记录长度为 $u$ 时最长不降子序列结尾的最小值，时间复杂度 $\Theta(n\log n)$。显然在本题的数据范围下，我们不可能真的把一条链拉出来做一次 DP。

观察数据的特殊性质，不难发现 $1\le leaf_u\le5$。考虑以 $leaf_u$ 作为转移的状态，上面其实已经隐式的体现了这一点，$f$ 的转移虽然是以 $u$ 为终点，但这一过程与 $leaf_u$ 的值紧密关联，且不需要时刻记录 $u$ 的值。我们丢掉 $u$，考虑用矩阵优化这一转移的过程。

### Step 3
定义广义矩阵乘法 $\left\{+,\max\right\}$，即 $C_{i,j}=\max\left\{A_{i,k}+B_{k,i}\right\}$。

点 $i$ 的贡献可以用一个转移矩阵 $g$ 表示。对于单位矩阵，有
$$I=
\begin{bmatrix}
 0 & -\infty & -\infty & -\infty & -\infty\\
 -\infty & 0 & -\infty & -\infty & -\infty\\
 -\infty & -\infty & 0 & -\infty & -\infty\\
 -\infty & -\infty & -\infty & 0 & -\infty\\
 -\infty & -\infty & -\infty & -\infty & 0
\end{bmatrix}$$
其中 $0$ 表示继承状态，$\rm -\infty$ 表示该状态不合法并不产生贡献。考虑点权时，我们将第 $leaf_i$ 行的前 $leaf_i$ 个数设为 $1$，表示之前以 $1\sim leaf_i$ 为结尾的最长不降子序列产生的贡献。如当 $leaf_i=3$ 时，
$$g=   
\begin{bmatrix}
 0 & -\infty & -\infty & -\infty & -\infty\\
 -\infty & 0 & -\infty & -\infty & -\infty\\
 1 & 1 & 1 & -\infty & -\infty\\
 -\infty & -\infty & -\infty & 0 & -\infty\\
 -\infty & -\infty & -\infty & -\infty & 0
\end{bmatrix}$$

我们预处理出每个点到根节点路径上转移矩阵的正序/逆序乘积，这是因为 $S\rightarrow T$ 的转移是有向的。查询时把路径分为 $S\rightarrow \operatorname {LCA}(S,T)$ 和 $\operatorname {LCA}(S,T)\rightarrow T$ 两部分，分别查询其乘积并相乘即可，答案为矩阵中所有数的最大值。

树剖的复杂度是 $\Theta(n)-\Theta(\log^2n)$ 的，倍增的复杂度是 $\Theta(n\log n)-\Theta(\log n)$ 的。这里因为不带修和码量小选择了倍增。

### Step 4
_**Code**_
```cpp
#include<cstdio>
#include<algorithm>
#include<cstring>
#include<ctype.h>
#include<vector>
#include<cmath>
#include<iostream>
#define int long long
using namespace std;
inline int read(){
	int tmp=1,f=0;
	char a;
	while(!isdigit(a=getchar()))tmp=a=='-'?-1:tmp;
	do{f=(f<<3)+(f<<1)+(a^48);}while(isdigit(a=getchar()));
	return tmp*f;
}
inline void write(int x){
	if(x<0)x=-x,putchar('-');
	if(x>9)write(x/10);
	putchar(x%10+'0');
}
const int N=3e4+5,siz=5,INF=1e9;
int n,m;
struct Matrix{
	int mat[siz+1][siz+1];
	Matrix(){for(int i=1;i<=siz;i++)for(int j=1;j<=siz;j++)mat[i][j]=-INF;}
	inline void init(int x){
		for(int i=1;i<=siz;i++)mat[i][i]=0;
		for(int i=1;i<=x;i++)mat[x][i]=1;
	}
	inline Matrix operator*(const Matrix &x)const{
		Matrix tmp;
		for(int i=1;i<=siz;i++)
		for(int j=1;j<=siz;j++)
		for(int k=1;k<=siz;k++)
			tmp.mat[i][j]=max(mat[i][k]+x.mat[k][j],tmp.mat[i][j]);
		return tmp;
	}
	inline void print(){
		for(int i=1;i<=siz;i++,putchar('\n'))
		for(int j=1;j<=siz;j++,putchar(' '))
			write(mat[i][j]<0?-1:mat[i][j]);
	}
	inline int maxnum(){
		int ans=0;
		for(int i=1;i<=siz;i++)
		for(int j=1;j<=siz;j++)
			ans=max(ans,mat[i][j]);
		return ans;
	}
}up[17][N],down[17][N];
struct Tree{
	vector<pair<int,int> >G[N];
	int fa[17][N],dep[N];
	inline void dfs(int u,int ff){
		dep[u]=dep[fa[0][u]=ff]+1;
		for(int i=1;i<=15;i++)
			fa[i][u]=fa[i-1][fa[i-1][u]],
			up[i][u]=up[i-1][fa[i-1][u]]*up[i-1][u],
			down[i][u]=down[i-1][u]*down[i-1][fa[i-1][u]];
		for(int i=0;i<G[u].size();i++){
			int v=G[u][i].first,w=G[u][i].second;
			if(v==ff)continue;
			up[0][v].init(w),down[0][v]=up[0][v],dfs(v,u);
		}
	}
	inline Matrix query(int x,int y){
		Matrix ansl,ansr;ansl.init(0),ansr.init(0);
		if(dep[x]>dep[y]){
			for(int i=15;i>=0;i--)
				if(dep[fa[i][x]]>=dep[y])
				ansl=up[i][x]*ansl,x=fa[i][x];
		}else{
			for(int i=15;i>=0;i--)
				if(dep[fa[i][y]]>=dep[x])
				ansr=ansr*down[i][y],y=fa[i][y];
		}
		if(x==y)return ansr*ansl;
		for(int i=15;i>=0;i--)
			if(fa[i][x]!=fa[i][y])
				ansl=up[i][x]*ansl,x=fa[i][x],
				ansr=ansr*down[i][y],y=fa[i][y];
		return ansr*down[0][y]*up[0][x]*ansl;
	}
}T;
signed main(){
	n=read(),up[0][1].init(0),down[0][1]=up[0][1];
	for(int i=1;i<=n-1;i++){
		int u=read(),v=read(),w=read();
		T.G[u].push_back({v,w}),T.G[v].push_back({u,w});
	}
	T.dfs(1,0);
	for(int Q=read();Q;Q--){
		int u=read(),v=read(),res=0;
		Matrix ans=T.query(u,v);
		ans.print();
		write(ans.maxnum()),putchar('\n');
	}
	return 0;
}
```
