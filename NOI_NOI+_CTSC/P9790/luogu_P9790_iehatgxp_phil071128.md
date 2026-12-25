给出一种不用断环为链的做法。


序列上的 【动态 dp 】 板子题。用广义矩阵乘法和线段树来维护带修改的 dp 方程。 $dp_{i,j}$ 表示以 $i$ 结尾，最后选了 $j$ 个人的最大美观值。

无修改时，方程比较简单：

- $dp_{i,0}=\max _{j=0,1,2,3} dp_{i-1,j} $。
- $dp_{i,j}=dp_{i-1,j-1}+a_i,j\in[1,3]$。

因为是环，终点和起点也要满足不能连续超过 $4$ 个人，比较无脑的方式是断环成链，不同起点要跑四遍线段树。但是下文对此情况有巧妙的避免方式。

对于带 $\max $ 的方程，我们一般需要广义矩阵乘法 $A\times B=C$，其中 $C_{i,j}= \max_{k=1} (A_{i,k}+B_{k,j})$。

>  至于这样做的可行性，关键在于矩阵乘法仍然满足结合律和分配率，即内层运算对外层有分配率。回顾普通矩阵乘法，加法对乘法有分配率；广义矩阵乘法中，`max` 对 `+` 也有分配率。即 `max(a,b)+c=max(a+c,b+c)`。

将转移方程写成矩阵的形式：
$$
\begin{bmatrix}dp_{i-1,0}& dp_{i-1,1}& dp_{i-1,2} & dp_{i-1,3} \end{bmatrix} 


\times  \ \begin{bmatrix} 
0 & a_i & -\infty & \infty  \\
0 & -\infty & a_i &-\infty  \\
0 & -\infty & -\infty &a_i  \\
0 & -\infty & -\infty &-\infty  

\end{bmatrix}
=\begin{bmatrix}dp_{i,0}& dp_{i,1}& dp_{i,2} & dp_{i,3} \end{bmatrix}
$$
又因为有结合律，所以：
$$
A \times B_1 \times B_2...\times B_n= A\times (\prod B_i)
$$
因为带修改，用线段树维护 $\prod B_i$，每次修改都是一次线段树单点修改矩阵，每次询问直接用根节点即可。

如何避免建四棵线段树呢？因为是个环，所以初始矩阵 $A$ 中 $dp_{0,j}$ 就是答案矩阵中的 $dp_{n,j}$。我们直接讨论以 $n$ 结尾选了 $j$ 个，初始矩阵除了 $dp_{0,j}=0$，其他都是 $-\infty$，此时答案矩阵只能选 $dp_{n,j}$。而对应在中间的转移矩阵，就是第 $j$ 行，第 $j$ 列的元素。所以在代码实现中，不需要维护初始矩阵和答案矩阵，最后只需统计线段树根节点矩阵对角线的最值即可。

代码实现上有一些技巧，例如可以通过重载一维运算符而实现重载两维运算符，涉及内存访问的一些知识。

## 代码
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
int read(){
	char c=getchar();int h=0;
	while(!isdigit(c)) c=getchar();
	while(isdigit(c)) h=(h<<1)+(h<<3)+(c^48),c=getchar();
	return h;
}
const int inf=1e18;
struct M{
	int mat[4][4];
	M(){for(int i=0;i<=3;i++)for(int j=0;j<=3;j++) mat[i][j]=-inf;}
	int * operator [] (const int i) {
		return mat[i];	
	}
	M operator * (const M B) {
		M C;
		for(int i=0;i<=3;i++) {
			for(int j=0;j<=3;j++) {
				for(int k=0;k<=3;k++) {
					C[i][j]=max(C[i][j],mat[i][k]+B.mat[k][j]);
				}
			}
		}
		return C;
	}
}; 
const int N=5e4+55;
int a[N];
struct SEG{
	M tree[N*4];
	#define ls(x) (x<<1)
	#define rs(x) (x<<1|1)
	#define mid (l+r>>1)
	void push_up(int p) {
		tree[p]=tree[ls(p)]*tree[rs(p)];
		return ;
	}
	void build(int p,int l,int r) {
		if(l==r) {
			for(int i=0;i<=3;i++) tree[p][i][0]=0;
			tree[p][0][1]=tree[p][1][2]=tree[p][2][3]=a[l];
			query(p);
			return ;
		}
		build(ls(p),l,mid);
		build(rs(p),mid+1,r);
		push_up(p);
		return ;
	}
	void update(int p,int l,int r,int x,int k) {
		if(l==r) {
			tree[p][0][1]=tree[p][1][2]=tree[p][2][3]=k;
			return ;
		}
		if(x<=mid) update(ls(p),l,mid,x,k);
		else update(rs(p),mid+1,r,x,k);
		push_up(p);
		return ;
	}
	int query() {
		int ans=-inf;
		for(int i=0;i<=3;i++) {
			ans=max(ans,tree[1][i][i]);
		}
		return ans;
	}
}t;
void fil() {
	freopen("poster.in","r",stdin);
	freopen("poster.out","w",stdout);
}
signed main(){
//	fil();
	int n=read();
	for(int i=1;i<=n;i++) a[i]=read();
	t.build(1,1,n);
	printf("%lld\n",t.query());
	int q=read();
	for(int i=1;i<=q;i++) {
		int x=read(),k=read();
		t.update(1,1,n,x,k);
		printf("%lld\n",t.query());	
	}
	return 0;
}
```
