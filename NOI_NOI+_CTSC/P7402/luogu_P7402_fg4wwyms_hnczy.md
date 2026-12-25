有一点意思的题目，让我知道了 DDP 区间加的方法。

首先容易想到状态 $dp_{i,0/1/2}$ 表示到 $i$ 这个点，经过若干次分割，没有需要的，需要一个最小值，需要一个最大值。

很好写出转移：

- $dp_{i,0}=\max(dp_{i-1,1}-a_i,dp_{i-1,2}+a_i,dp_{i-1,0})$。

- $dp_{i,1} = \max(dp_{i-1,1},dp_{i-1,0}+a_i)$。

- $dp_{i,2}=\max(dp_{i-1,2},dp_{i-1,0}-a_i)$。

可以写出 $O(nq)$ 算法，可以得到一定部分分。

既然是动态修改的，考虑 ddp 。容易写出转移矩阵。

$$
\begin{vmatrix}
0 & -a_i & a_i& \\
a_i & 0& -\inf\\
-a_i & -\inf & 0
\end{vmatrix}
$$

然而这里是一个区间修改，一般的 ddp 都是单点修改，比较好写，那我们如何写呢？

这里需要用一个矩阵转移，这个矩阵需要自己构造，这里直接列出：

$$
\begin{vmatrix}
0 &−x&x \\
 
x&0&2x\\
 
−x&−2x&0\\
\end{vmatrix}
$$

区间加上这一个矩阵，用一个懒惰标记即可。注意这里是矩阵加法，而不是矩阵乘法。

时间复杂度 $O(k^3n\log n)(k=3)$

```c++
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2E5+5,inf=1e16;
int n,m,a[N];
struct Mat{
	int c[3][3];
	Mat(){
		memset(c,0,sizeof c);
	}
	Mat operator * (const Mat &a){
		Mat res;
		memset(res.c,-0x3f,sizeof res.c);
		for(int i=0;i<3;i++)
			for(int j=0;j<3;j++)
				for(int k=0;k<3;k++)
					res.c[i][j]=max(c[i][k]+a.c [k][j],res.c[i][j]);
		return res;
	}
	Mat operator +(const Mat &a){
		Mat res;
		for(int i=0;i<3;i++)
			for(int j=0;j<3;j++)
				res.c[i][j]=c[i][j]+a.c[i][j];
		return res; 
	} 
	void clear(){
		memset(c,0,sizeof c);
	}
	void operator = (const int &a){
		c[0][1]=a,c[0][2]=-a;
		c[1][0]=-a,c[1][2]=-inf;
		c[2][0]=a,c[2][1]=-inf;
	}
};
Mat mul;
struct SEG{
	#define ls (p<<1)
	#define rs (p<<1|1)
	#define mid (l+r>>1)
	Mat c[N<<2],tag[N<<2];
	void pushup(int p){
		c[p]=c[ls]*c[rs];
	} 
	void pushdown(int p){
		c[ls]=c[ls]+tag[p];
		c[rs]=c[rs]+tag[p];
		tag[ls]=tag[ls]+tag[p];
		tag[rs]=tag[rs]+tag[p];
		tag[p].clear() ;
	} 
	void change(int p,int l,int r,int L,int R){
		if(L<=l &&r<=R){
			c[p]=c[p]+mul;
			tag[p]=tag[p]+mul;
			return ; 
		}
		pushdown(p);
		if(L<=mid)change(ls,l,mid,L,R);
		if(R> mid)change(rs,mid+1,r,L,R);
		pushup(p);
	}
	void build(int p,int l,int r){
		if(l==r)return c[p]=a[l],void();
		build(ls,l,mid),build(rs,mid+1,r);
		pushup(p);
	}
}seg;
signed main(){
	scanf("%lld%lld",&n,&m);
	for(int i=1;i<=n;i++)
		scanf("%lld",a+i);
	Mat tmp;
	tmp.c[0][1]=tmp.c[0][2]=-inf;
	seg.build(1,1,n);
	//cout<<(tmp*seg.c[1]).c[0][0]<<endl;
	for(int i=1,l,r,x;i<=m;i++){
		scanf("%lld%lld%lld",&l,&r,&x);
		mul.clear() ;
		mul.c[0][1]=x;
		mul.c[0][2]=-x;
		mul.c[1][0]=-x;
		mul.c[1][2]=-2*x;
		mul.c[2][0]=x;
		mul.c[2][1]=2*x;
		seg.change(1,1,n,l,r);
		Mat ans = tmp*seg.c[1];
		printf("%lld\n",ans.c[0][0]);
	}
	return 0;
}

```
