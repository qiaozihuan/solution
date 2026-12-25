[Problem Link](https://www.luogu.com.cn/problem/P12493)

**题目大意**

> 给定 $n$ 个元素 $a_i,b_i$，定义 $f(S)$ 表示 $S$ 中每个元素选择 $0,a_i,b_i$ 中的一个，求有多少种选法使得元素总和 $\bmod m=0$。
>
> $q$ 次询问给定无交 $[l_1,r_1],[l_2,r_2]$，在两个区间中各选一个元素 $i,j$，求 $\sum f(S\setminus\{i,j\})$。
>
> 数据范围：$n\le 10^4,m\le 200,q\le 10^6$。

**思路分析**

首先肯定要维护循环卷积，即 $\bmod m$ 意义下的卷积，设 $g(S)$ 表示元素和 $\bmod m$ 为 $[0,m)$ 每种的方案数。

在这题的情况下合并两个 $g$ 信息很难做到低于 $\mathcal O(m^2)$，很显然不能接受。

但注意到 $S$ 中加入单个元素只要 $\mathcal O(m)$，并且用 $g(A),g(B)$ 求 $f(A+B)$ 也是 $\mathcal O(m)$ 的。

那么我们肯定要把查询的答案表示成两个集合 $A,B$ 的 $g$ 信息之和。

但每个询问有四个变量，很难拆成两个集合，但注意到 $[l_1,r_1]$ 可以差分成 $[1,r_1]-[1,l_1-1]$，$[l_2,r_2]$ 可以差分成 $[l_2,n]-[r_2+1,n]$。

那么我们只要维护 $l_1=1,r_2=n$ 的询问 $(1,x,y,n)$ 即可。

拆成两个信息之和自然想到猫树，找到 $x\le mid<y$ 的点，那么我们要算 $[1,mid]$ 删掉 $[1,x]$ 中的一个点的 $g$ 信息，以及 $[mid+1,n]$ 中删掉 $[y,n]$ 一个点的 $g$ 信息。

两者对称，只考虑第一个。

首先我们可以提前处理 $[1,x]$ 中删掉一个点的 $g$ 信息，只要逐个加入 $[x+1,mid]$ 范围内的点即可。

但对每个 $x$ 都处理复杂度无法通过。

分开，先处理 $[1,l-1]$ 中删掉一个点的信息，然后加入 $[l,mid]$ 的点，接下来对于每个 $u\in [l,mid]$，算删掉这个点后的 $g$ 信息。

由于初始每个点的信息都是 $[1,l-1]$ 的乘积，因此可以 CDQ 分治，每次把右边的元素加入左边，左边的元素加入右边。

那么对第二部分维护一个前缀和即可。

时间复杂度 $\mathcal O((n\log^2n+q)m)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=1e4+5,MAXQ=1e6+5,MOD=1e9+7;
int n,m,q,a[MAXN],b[MAXN],ans[MAXQ];
inline void add(int &x,const int &y) { if((x+=y)>=MOD) x-=MOD; }
struct poly {
	int f[205];
	poly() { memset(f,0,sizeof(f)); }
	inline friend poly operator +(const poly &u,const poly &v) {
		poly w=u;
		for(int i=0;i<m;++i) add(w.f[i],v.f[i]);
		return w;
	}
	inline friend poly operator *(const poly &u,const int &o) {
		poly w=u;
		for(int i=0;i<m;++i) add(w.f[(i+a[o])%m],u.f[i]);
		for(int i=0;i<m;++i) add(w.f[(i+b[o])%m],u.f[i]);
		return w;
	}
}	L[MAXN][2],R[MAXN][2],f[MAXN],dp[MAXN];
struct Qry { int l,r,i; };
void cdq(int l,int r) {
	if(l==r) return ;
	int mid=(l+r)>>1;
	f[mid+1]=f[l];
	for(int i=l;i<=mid;++i) f[mid+1]=f[mid+1]*i;
	for(int i=mid+1;i<=r;++i) f[l]=f[l]*i;
	cdq(l,mid),cdq(mid+1,r);
}
void solve(int l,int r,const vector<Qry>&qy) {
	if(qy.empty()) return ;
	int mid=(l+r)>>1;
	f[l]=L[l-1][0],f[mid+1]=R[r+1][0];
	cdq(l,mid),cdq(mid+1,r);
	dp[l]=L[l-1][1],dp[r]=R[r+1][1];
	for(int i=l;i<=mid;++i) dp[l]=dp[l]*i;
	for(int i=mid+1;i<=r;++i) dp[r]=dp[r]*i;
	dp[l]=dp[l]+f[l],dp[r]=dp[r]+f[r];
	for(int i=l+1;i<=mid;++i) dp[i]=dp[i-1]+f[i];
	for(int i=r-1;i>mid;--i) dp[i]=dp[i+1]+f[i];
	vector<Qry> lq,rq;
	for(auto i:qy) {
		if(i.r<=mid) lq.push_back(i);
		else if(i.l>mid) rq.push_back(i);
		else {
			int z=0;
			for(int j=0;j<m;++j) z=(z+1ll*dp[i.l].f[j]*dp[i.r].f[(m-j)%m])%MOD;
			if(i.i<0) z=MOD-z,i.i*=-1;
			ans[i.i]=(ans[i.i]+z)%MOD;
		}
	}
	solve(l,mid,lq),solve(mid+1,r,rq);
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m>>q;
	for(int i=1;i<=n;++i) cin>>a[i]>>b[i];
	L[0][0].f[0]=R[n+1][0].f[0]=1;
	for(int i=1;i<=n;++i) L[i][0]=L[i-1][0]*i,L[i][1]=L[i-1][1]*i+L[i-1][0];
	for(int i=n;i>=1;--i) R[i][0]=R[i+1][0]*i,R[i][1]=R[i+1][1]*i+R[i+1][0];
	vector <Qry> qy;
	for(int i=1,lx,rx,ly,ry;i<=q;++i) {
		cin>>lx>>rx>>ly>>ry;
		qy.push_back({rx,ly,i});
		if(lx>1) qy.push_back({lx-1,ly,-i});
		if(ry<n) qy.push_back({rx,ry+1,-i});
		if(lx>1&&ry<n) qy.push_back({lx-1,ry+1,i});
	}
	solve(1,n,qy);
	for(int i=1;i<=q;++i) cout<<ans[i]<<"\n";
	return 0;
}
```
