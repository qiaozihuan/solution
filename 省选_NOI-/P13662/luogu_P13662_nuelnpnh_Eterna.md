对于一个排列 $\{p\}$，$\mathrm{mex}_p(l,r)$ 就是 $\min\{n,\min _{i <l}p_i,\min _{i >r}p_i\}$。

不考虑边界，有 $\mathrm{mex}(l,r)=\min\{a_{l-1},b_{r+1}\}$。

由于 $\{a\},\{b\}$ 确定，所以一个排列权值与排列中的数无关，即排列权值不变。

补上边界情况，权值为 $n+\sum _{1 \le i \le j \le n}\min \{a_i,b_j\}+\sum _{1 \le i \le n}a_i+b_i$。可以直接二维数点，也可以利用数列的单调性双指针做。

算出权值后，考虑如何计数合法排列数量。

先考虑有哪些数可以直接确定，比较显然：

1. 对于 $a_i \ne a_{i-1}$ 或 $i=1$，一定有 $p_i=a_i$。
2. 对于 $b_i \ne b_{i+1}$ 或 $i=n$，一定有 $p_i=b_i$。

然后就剩下了一些数要填进空位。以下设 $d_i = \max\{a_i,b_i\}$。

首先 $p_i \ge d_i$，因为 $[1,i]$ 和 $[i,n]$ 的区间 $\min$ 包含其本身。除此之外就没啥限制了。

不好直接做。考虑将所有不确定的 $p_i$ 对应的 $d_i$ 从大到小排序，变为序列 $d'_1,d'_2, \ldots ,d'_{m-1}, d'_m$。

设剩下的数中，有 $v_x$ 个数不小于 $x$。

则对于 $d'_1$，我们有 $v_{d'_1}$ 种填的方案。

因为我们填了一个 $\ge d'_1$ 的数，它也一定是 $\ge d'_2$ 的数，所以对于 $d'_2$，我们可以选的数少了一个，我们有 $(v_{d'_2}-1)$ 种填的方案。

以此类推，对于 $d'_i$，我们有 $(v_{d'_i}-i+1)$ 种填的方案。

所以排列数为 $\displaystyle \prod_{i=1}^{m}(v_{d'_i}-i+1)$。与一开始的权值相乘就做完了。


```cpp
#include<bits/stdc++.h>
#define int long long
#define rd read()
#define gc getchar()
using namespace std;
inline int read()
{
	register int x=0,ss=1,s=gc;
	while(!isdigit(s)&&s!='-')s=gc;
	if(s=='-')ss=-1,s=gc;
	while(isdigit(s))x=(x<<1)+(x<<3)+(s^48),s=gc;
	return ss*x;
}
const int N=300010,V=300005,mod=998244353;
int T,cnt,siz,n,wt,w,ans;
int vis[N],a[N],b[N],c[N],q[N];
struct BIT
{
	int d[N];
	inline int ask(int x){++x;int s=0;for(;x;x^=x&-x)(s+=d[x])%=mod;return s;}
	inline void add(int x,int y){++x;for(;x<=V;x+=x&-x)(d[x]+=y)%=mod;}
	inline void clr(int x){++x;for(;x<=V;x+=x&-x)d[x]=0;}	
}A,B;
inline bool cmp(int x,int y){return x>y;}
inline void solve()
{
	n=rd,w=0,wt=n,ans=1,c[n]=-1;
	for(int i=0;i<n;i++)c[i]=-1,vis[i]=1;
	for(int i=1;i<=n;i++)a[i]=rd,wt+=a[i];
	for(int i=1;i<=n;i++)b[i]=rd,wt+=b[i];
	for(int i=1;i<=n;i++)if(a[i]!=a[i-1]||i==1)c[i]=a[i];
	for(int i=n;i>=1;i--)if(b[i]!=b[i+1]||i==n)c[i]=b[i];
	for(int i=1;i<=n;i++)if(c[i]!=-1)vis[c[i]]=0;
		else q[++w]=max(a[i],b[i]);
	for(int i=n-1;i>=0;i--)vis[i]+=vis[i+1];
	sort(q+1,q+w+1,cmp),wt%=mod;
	for(int i=1;i<=w;i++)(ans*=max(vis[q[i]]-i+1,0ll))%=mod;
	for(int i=1;i<=n;i++)
	{
		(wt+=B.ask(b[i]))%=mod;
		(wt+=(b[i]*(A.ask(n)-A.ask(b[i])+mod)%mod))%=mod;	
		A.add(a[i],1),B.add(a[i],a[i]);
	}
	for(int i=1;i<=n;i++)A.clr(a[i]),B.clr(a[i]);
	cout<<(((ans*wt)%mod+mod)%mod)<<'\n';
}
signed main()
{
	T=rd;
	while(T--)solve();
	return 0;
}
```
