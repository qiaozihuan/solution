# [题目传送门](https://www.luogu.com.cn/problem/P14468)

## 前言

看到题解里面大家都用树剖做，那么作为一个不会树剖的蒟蒻，就浅浅写一篇倍增做法的题解吧。

:::info[思路]
首先考虑单次询问的做法，显然这是一个非常简单的 dp。可以看到转移是个 $(\max,+)$ 的，所以满足结合律。不难想到可以用矩阵乘法来进行转移。对于多次查询，我们可以使用倍增预处理矩阵的乘积。可以看到询问是有方向的，所以说对于每一个点而言，可以维护 $up[i][j]$ 表示从 $i$ 往上一共乘了 $2^j$ 个点的结果，以及 $down[i][j]$ 表示 $up[i][j]$ 反过来乘的乘积。对于查询 $u$、$v$ 而言，我们可以拆解成从 $u$ 到 $\operatorname{lca(u,v)}$ 以及 $\operatorname{lca(u,v)}$ 到 $v$ 的乘积。然后就可以实现 $O(nk^3\log n)$，其中 $k \times k$ 是转移矩阵大小。
:::

:::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
const int MAXN=1e5+5,N=5;
const ll inf=0x3f3f3f3f3f3f3f3f;
int n,q,c[MAXN],p[MAXN],dep[MAXN],fa[MAXN][17];
vector<int>g[MAXN];
struct Matrix {
	ll mat[N][N];
	Matrix() {
		memset(mat,-0x3f,sizeof mat);
	}
	Matrix operator *(const Matrix& b)const {
		Matrix res;
		for(int i=0; i<N; i++) {
			for(int k=0; k<N; k++) {
				if (mat[i][k] == -inf) continue;//如果是-inf就没必要进入下一层循环了 
				for(int j=0; j<N; j++) {
					res.mat[i][j]=max(res.mat[i][j],mat[i][k]+b.mat[k][j]);//(max,+) 
				}
			}
		}
		return res;
	}
	void show()//调试用 
	{
		for(int i=0; i<N; i++) {
			for(int k=0; k<N; k++) {
				cout << mat[i][k] << " ";
			}
			cout << endl;
		}
	}
} trans,og[MAXN],up[MAXN][17],down[MAXN][17];
void dfs(int now,int pa,int ndep) {
	dep[now]=ndep;
	fa[now][0]=pa;
	up[now][0]=og[now];
	down[now][0]=og[now];
	for(int i=1; i<=16; i++) {//倍增求fa，up和down 
		fa[now][i] = fa[fa[now][i - 1]][i - 1];
		up[now][i]=up[now][i-1]*up[fa[now][i-1]][i-1];
		down[now][i]=down[fa[now][i-1]][i-1]*down[now][i-1];
	}
	for(auto edge:g[now]) {
		if(edge==pa)continue;
		dfs(edge,now,ndep+1);
	}
}
int lca(int u,int v) {//倍增求lca 
	if(dep[u]<dep[v])swap(u,v);
	for(int i=16; i>=0; i--) {
		if(dep[fa[u][i]]>=dep[v])u=fa[u][i];
	}
	if(u==v) {
		return u;
	}
	for(int i=16; i>=0; i--) {
		if(fa[u][i]!=fa[v][i]) {
			u=fa[u][i];
			v=fa[v][i];
		}
	}
	return fa[u][0];
}

ll query(int u,int v) {
	int uv=lca(u,v);
	Matrix a,b;//a表示从u到lca(u,v)的乘积，b表示从lca(u,v)到v的乘积 
	for(int i=0; i<N; i++) {
		a.mat[i][i]=b.mat[i][i]=0;
	}
	int diff = dep[u] - dep[uv];
	for(int i=16;i>=0;i--){
		if(diff >> i & 1){
			a=a*up[u][i];
			u=fa[u][i];
		}
	}
	diff = dep[v] - dep[uv] + 1;//这时lca(u,v)还没有乘上，所以这里把它带上 
	for(int i=16;i>=0;i--){
		if(diff >> i & 1){
			b=down[v][i]*b;
			v=fa[v][i];
		}
	}
	a=a*b;
	ll res=-inf;
	for(int i=0;i<N;i++)res=max(res,a.mat[2][i]);//mat[2]是矩阵乘完之后的答案数组，对于每个mat[2][i]都要取一遍max来求答案 
	return res;
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin>>n>>q;
	for(int i=1; i<=n; i++)cin>>c[i];
	for(int i=1; i<=n; i++)cin>>p[i];
	for(int i=1; i<n; i++) {
		int u,v;
		cin>>u>>v;
		g[u].push_back(v);
		g[v].push_back(u);
	}
	//原本dp的定义为：dp[i][j]表示前i个点，红色点数减蓝色点数的差值（-2,-1,0,1,2）。由于可能是负数所以+2，因此答案也在dp[i][2]上 
	for(int i=1; i<=n; i++) {//构造转移矩阵 
		for(int j=0; j<N; j++) {
			if(j-1>=0) {
				og[i].mat[j-1][j]=p[i];
			}
			if(j+1<N) {
				og[i].mat[j+1][j]=c[i];
			}
		}
	}
	dfs(1,0,1);//初始dep不能，否则0节点（虚）就会和1节点拥有相同的dep 
	while(q--) {
		int u,v;
		cin>>u>>v;
		cout<<query(u,v)<<"\n";
	}
	return 0;
}
```

这里还有个能较大地优化常数的方法：一条路径 $(p_1,p_2,\dots,p_m)$ 的整体转移是

$$
dp[0]\cdot og[p_1]\cdot og[p_2]\cdots og[p_m].
$$

注意到这里的 $dp[0]$ 只是一个 $1\times k$ 的矩阵，因此没有必要先把中间过程都合并成 $k\times k$ 的矩阵，再去和初始状态相乘。我们完全可以在查询时始终维护一个答案矩阵 `ans`，并按路径顺序把每一段倍增块直接接到后面：

$$
ans = ans \cdot block.
$$

每次只需要做一次 $1\times k$ 乘 $k\times k$ 的转移，复杂度是 $O(k^2)$。于是单次询问就能从原本的 $O(k^3\log n)$ 优化到 $O(k^2\log n)$。

通俗一点来说，我们只需要用一个 $1 \times k$ 的行向量与转移矩阵相乘就行了。

虽然由于预处理复杂度没变所以整体复杂度没变，但是常数会少了近一倍。
:::

如有问题或建议欢迎提出。
