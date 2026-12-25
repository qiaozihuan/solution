[Problem Link](https://www.luogu.com.cn/problem/P10430)

**题目大意**

> 定义一个序列的权值为，用单点 $+d$ 和后缀 $+1$ 构造这个序列时，第一种操作的最小操作次数。
>
> 给定 $a_1\sim a_n$，$q$ 次询问 $a[l,r]$ 的权值。
>
> 数据范围：$n,q\le 3\times 10^5$。

**思路分析**

可以看成进行尽可能少的单点 $-d$ 使得这个序列递增，一个简单贪心就是倒着确定序列，贪心地取合法的最大值。

假设 $a_{i+1}$ 上操作了 $k_{i+1}$ 次，那么 $a_i$ 上的操作次数 $k_i=\max\left(0,\left\lceil\dfrac{a_i-(a_{i+1}-k_{i+1}d)}{d}\right\rceil\right)=\max\left(0,\left\lceil\dfrac{a_i-a_{i+1}}{d}\right\rceil+k_{i+1}\right)$。

设 $c_i=\left\lceil\dfrac{a_i-a_{i+1}}{d}\right\rceil$，那么我们就要求 $k_i=\max(0,c_i+k_{i+1})$ 得到的 $k_{l}\sim k_r$ 之和。

如果 $c_i+k_{i+1}$ 总是 $\ge 0$，那么计算权值是平凡的，因此们以 $k_i=0$ 的时刻进行分割。

用二分求出 $k_r=0$ 时下一个 $k_i=0$ 的点，用倍增加速这个过程。

如果 $dk_i>a_i$ 答案是 $-1$，判定可以用 ST 表，合并答案的时候注意一下 $-1$ 的处理即可。

时间复杂度 $\mathcal O((n+q)\log n)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
#define LL __int128
using namespace std;
const int MAXN=3e5+5;
int n,q,fa[MAXN][20];
ll a[MAXN],c[MAXN],S[MAXN],d;
ll st[MAXN][20],w[MAXN][20],vl[MAXN][20];
LL sum[MAXN];
int bit(int x) { return 1<<x; }
ll qmn(auto f,int l,int r) {
	int k=__lg(r-l+1);
	return min(f[l][k],f[r-bit(k)+1][k]);
}
ll val(int l,int r) {
	if(qmn(vl,l,r)<-S[r]*d) return -1;
	return sum[l]-sum[r]-(LL)S[r]*(r-l);
}
ll add(ll x,ll y) { return ~x&&~y?x+y:-1; }
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>d;
	for(int i=1;i<=n;++i) cin>>a[i];
	ll K=*max_element(a+1,a+n+1)/d+1;
	for(int i=n-1;i>=1;--i) {
		c[i]=(a[i]-a[i+1]+K*d+d-1)/d-K;
		S[i]=S[i+1]+c[i],st[i][0]=S[i],vl[i][0]=a[i]-S[i]*d;
		sum[i]=sum[i+1]+S[i];
	}
	for(int k=1;k<20;++k) for(int i=1;i+bit(k)-1<=n;++i) {
		st[i][k]=min(st[i][k-1],st[i+bit(k-1)][k-1]);
		vl[i][k]=min(vl[i][k-1],vl[i+bit(k-1)][k-1]);
	}
	for(int i=1;i<=n;++i) {
		int l=1,r=i,p=i;
		while(l<=r) {
			int mid=(l+r)>>1;
			if(qmn(st,mid,i)-S[i]>=0) p=mid,r=mid-1;
			else l=mid+1;
		}
		fa[i][0]=p-1,w[i][0]=val(p,i);
		for(int k=1;k<20;++k) {
			fa[i][k]=fa[fa[i][k-1]][k-1];
			w[i][k]=add(w[i][k-1],w[fa[i][k-1]][k-1]);
		}
	}
	cin>>q;
	for(int l,r;q--;) {
		cin>>l>>r;
		int p=r; ll s=0;
		for(int k=19;~k;--k) if(fa[p][k]>=l) s=add(s,w[p][k]),p=fa[p][k];
		s=add(s,val(l,p));
		cout<<s<<"\n";
	}
	return 0;
}
```
