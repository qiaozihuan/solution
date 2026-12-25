给一个无脑矩乘做法。

要求掌握“线段树维护矩阵”的前置知识。（动态 DP 弱化版）

参考 2022WC 的讲解，或可以看这篇 [blog](https://www.luogu.com.cn/blog/George-Plover/qian-tan-xian-xing-lan-biao-ji-wei-hu-ji-qiao-yi-xian-duan-shu-wei-li)



------------


（似乎朴素 DP 式子也和别人不一样。）

答案可以看做若干组区间中最大值与最小值的差。

这启示我们只要划分好了区间，就不需要关注最大值或最小值的位置，只要知道值。

首先考虑朴素 DP，记 $dp(i,0/1/2) $ 表示前 $ i $ 个数中，若干组最大值与最小两两匹配后，不剩任何值/剩一个最大值/剩一个最小值后得到的数值。

可以看做 $[1,i]$ 的区间断开成了 $ [1,j] $, $ [j+1,i] $ 两个区间，我们知道了 $ [1,j] $ 的匹配完后的答案，并知道了  $ [j+1,i] $ 的某个最值。

这就是上面“启示”的意义：我们不再需要记录和枚举 $ j $，可以快速转移并压掉一维。

于是，我们有

$$
dp(i,1)=\max\{dp(i-1,1),dp(i-1,0)+a_{i}\}
$$

$$
dp(i,2)=\max\{dp(i-1,2),dp(i-1,0)-a_{i}\}
$$

$$
dp(i,0)=\max\{dp(i-1,1)-a_{i },dp(i-1,2)+a_{i},dp(i-1,0)\}
$$

按照式子的定义去理解分析不难得出。

就是不选 $a_{i}$ 和选了 $a_{i}$ 的两种情况。

$dp(i,0)$ 在选了 $a_{i}$ 的基础上再分 $a_{i}$ 作最小值还是最大值。

于是每次修改完暴力跑 DP，可以得到 55 分代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,q;
const int maxn=2e6+10;
int a[maxn];
int dp[maxn][3];
const int inf=pow(2,62);
inline void DP(){
	dp[0][1]=dp[0][2]=-inf;
	for(int i=1;i<=n;i++){
		dp[i][1]=max(dp[i-1][1],dp[i-1][0]+a[i]);
		dp[i][2]=max(dp[i-1][2],dp[i-1][0]-a[i]);
		dp[i][0]=max(max(dp[i-1][1]-a[i],dp[i-1][2]+a[i]),dp[i-1][0]);
	}
	return;
}
signed main(){
	scanf("%lld%lld",&n,&q);
	for(int i=1;i<=n;i++)scanf("%lld",&a[i]);
	while(q--){
		int l,r,x;
		scanf("%lld%lld%lld",&l,&r,&x);
		for(int i=l;i<=r;i++)a[i]+=x;
		DP();
		printf("%lld\n",dp[n][0]);
	}
	return 0;
}
```



------------


考虑优化。

问题出在每次修改都要重新计算。

然而我们知道，肯定有很多是不必要的。

观察递推式的结构，发现他们都只与 $ i-1 $ 项有关。

有同学会想到滚掉一维，但这并不能实际优化时间复杂度。

对线性递推式，想到用矩阵转移，再结合有修改操作。

想到用线段树维护矩阵乘法的经典 trick。

（参考 2022WC 的讲解，或可以看这篇 [blog](https://www.luogu.com.cn/blog/George-Plover/qian-tan-xian-xing-lan-biao-ji-wei-hu-ji-qiao-yi-xian-duan-shu-wei-li)）

定义广义矩乘 $ (+,\max) $

用 $
 \begin{bmatrix}
   dp(i,0) & dp(i,1) & dp(i,2)
  \end{bmatrix}
$ 表示一个状态，则转移矩阵为：

$$
 \begin{bmatrix}
   0 & a_{i} & -a_{i} \\
   -a_{i} & 0 & -\infty \\
   a_{i} & -\infty & 0
  \end{bmatrix}
$$

顺便给出这题区间修改，整体加 $ k $ 的转移矩阵。（~~好人做到底~~）

但注意这个转移需要做的不是乘法，而是正常的矩阵加法。

$$
 \begin{bmatrix}
   0 & k & -k \\
   -k & 0 & -2k \\
   k & 2k & 0
  \end{bmatrix}
$$

可以暴力乘开矩阵或打表证明，经我个人检验都可行。

（考场上建议第二种，我也是考后才去乘开验证的。）

~~（因为 markdown 不好写所以证明不放了。）~~

然后就做完了。

还有注意开 long long，而且因为有时会有 inf 参与运算，代码实现时 inf 开太大会溢出导致答案错误，适量即可。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int inf=pow(2,50);
const int maxn=4e5+10;
int a[maxn<<2],tag[maxn<<2];
struct Matrix {
	int a[3][3];
	Matrix(){
		memset(a,0,sizeof(a));
	}
	inline void build(){
		for(int i=0;i<3;i++)a[i][i]=1;
		return;
	}
};
Matrix operator*(Matrix x,Matrix y){
	Matrix z;
	for(int i=0;i<3;i++)
		for(int j=0;j<3;j++)
			z.a[i][j]=-inf;
	for(int i=0;i<3;i++)
		for(int j=0;j<3;j++)
			for(int k=0;k<3;k++)
				z.a[i][j]=max(z.a[i][j],x.a[i][k]+y.a[k][j]);
	return z;
}
inline void change(Matrix& x,int a){
	x.a[0][1]+=a;x.a[0][2]-=a;
	x.a[1][0]-=a;x.a[2][0]+=a;
	x.a[2][1]+=2*a;x.a[1][2]-=2*a;
	return;
}
Matrix tr[maxn<<2];
#define ls(x) ((x)<<1)
#define rs(x) ((x)<<1|1)
inline void pushup(int x){
	tr[x]=tr[ls(x)]*tr[rs(x)];
	return;
}
inline void build(int x,int l,int r){
	if(l==r){
		change(tr[x],a[l]);
		tr[x].a[2][1]=tr[x].a[1][2]=-inf;
		return;
	}
	int mid=l+r>>1;
	build(ls(x),l,mid);
	build(rs(x),mid+1,r);
	pushup(x);
	return;
}
inline void worktag(int x,int k){
	change(tr[x],k);
	tag[x]+=k;
	return;
}
inline void pushdown(int x){
	worktag(ls(x),tag[x]);
	worktag(rs(x),tag[x]);
	tag[x]=0;
	return;
}
inline void update(int x,int l,int r,int nl,int nr,int val){
	if(nl<=l&&r<=nr){
		worktag(x,val);
		return;
	}
	int mid=l+r>>1;pushdown(x);
	if(nl<=mid)update(ls(x),l,mid,nl,nr,val);
	if(mid<nr)update(rs(x),mid+1,r,nl,nr,val);
	pushup(x);
	return;
}
inline Matrix query(int x,int l,int r,int nl,int nr){
	if(nl<=l&&r<=nr){
		return tr[x];
	}
	int mid=l+r>>1;
	pushdown(x);
	if(nl<=mid&&mid<nr)return query(ls(x),l,mid,nl,nr)*query(rs(x),mid+1,r,nl,nr);
	else if(nl<=mid)return query(ls(x),l,mid,nl,nr);
	else return query(rs(x),mid+1,r,nl,nr);
}
int n,m;
inline int rd(){
	int x=0,f=1;
	char c=getchar();
	while(!isdigit(c)){
		if(c=='-')f=-1;
		c=getchar();
	}
	while(isdigit(c)){
		x=x*10+c-'0';
		c=getchar();
	}
	return x*f;
}
signed main(){
	Matrix S;
	S.a[0][1]=S.a[0][2]=-inf;
	n=rd();m=rd();
	for(int i=1;i<=n;i++)a[i]=rd();
	build(1,1,n);
	for(int i=1;i<=m;i++){
		int l,r,x;
		l=rd();r=rd();x=rd();
		update(1,1,n,l,r,x);
		Matrix tmp=S*query(1,1,n,1,n);
		printf("%lld\n",tmp.a[0][0]);
	}
	return 0;
}
```
