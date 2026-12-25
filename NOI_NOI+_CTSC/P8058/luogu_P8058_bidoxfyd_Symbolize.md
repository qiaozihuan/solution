# $\tt{Solution}$

要求第 $k$ 小，很显然可以二分答案。



由于 $\forall \frac{j}{i}\leq x, j\leq \lfloor i \times x\rfloor$，我们定义 $cnt_x=\sum\limits_{i=1}^{n}\sum\limits_{j=1}^{\lfloor i\times x\rfloor}[\gcd(i,j)=1]$ 表示 Farey 序列中比 $x$ 小的最简真分数的数量。

接下来就是推式子。

令 $f_i=\sum\limits_{j=1}^{\lfloor i\times x\rfloor}[\gcd(i,j)=1],cnt_x=\sum\limits_{i=1}^{n} f_i$。

则：
$$
\begin{aligned}
f_i&=\sum\limits_{j=1}^{\lfloor i\times x\rfloor}[\gcd(i,j)=1]\\
&=\lfloor i\times x\rfloor-\sum\limits_{j=1}^{\lfloor i\times x\rfloor}[gcd(i,j)>1]\\
&=\lfloor i\times x\rfloor-\sum\limits_{k=2}^{i}\sum\limits_{j=1}^{\lfloor i\times x\rfloor}[gcd(i,j)=k]\\
&=\lfloor i\times x\rfloor-\sum\limits_{k=2}^{i}\sum\limits_{j=1}^{\lfloor \lfloor\frac{i}{k}\rfloor\times x\rfloor}[gcd(i,j)=1]\\
&=\lfloor i\times x\rfloor-\sum\limits_{k=2}^{i}f_{\lfloor\frac{i}{k}\rfloor}\\
&=\lfloor i\times x\rfloor-\sum\limits_{k|i\land2\leq k\leq i}f_k
\end{aligned}
$$
使用枚举约束的方式求出 $cnt_x$，通过二分求出 $x$，找到最大的小于 $x$ 的真分数 $\frac{p}{q}$ 即可。

```cpp
/*
	Luogu name: Symbolize
	Luogu uid: 672793
*/
#include<bits/stdc++.h>
// #define int long long
#define pii pair<int,int>
#define x first
#define y second
#define rep1(i,l,r) for(register int i=l;i<=r;++i)
#define rep2(i,l,r) for(register int i=l;i>=r;--i)
#define rep3(i,x,y,z) for(register int i=x[y];~i;i=z[i])
#define rep4(i,x) for(auto i:x)
#define debug() puts("----------")
const int N=4e4+10;
const int inf=0x3f3f3f3f3f3f3f3f;
const double eps=1e-9;
using namespace std;
int n,k,f[N];
int read()
{
	int x=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9')
	{
		if(ch=='-') f=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9')
	{
		x=(x<<1)+(x<<3)+(ch^48);
		ch=getchar();
	}
	return f*x;
}
bool check(double x)
{
	int cnt=0;
	rep1(i,1,n)
	{
		f[i]=i*x;
		rep1(j,2,sqrt(i))
		{
			if(i%j==0)
			{
				f[i]-=f[j];
				if(j*j!=i) f[i]-=f[i/j];
			}
		}
		cnt+=f[i];
	}
	if(cnt>=k) return 1;
	return 0;
}
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	scanf("%d%d",&n,&k);
	double l=0,r=1,ans;
	while(r-l>eps)
	{
		double mid=(l+r)/2;
		if(check(mid)) r=mid,ans=mid;
		else l=mid;
	}
	int p=0,q=0;
	double delta=inf;
	rep1(y,1,N-1)
	{
		int x=y*ans;
		double now=fabs(x*1.0/y-ans);
		if(now<delta) delta=now,p=x,q=y;
	}
	printf("%d %d\n",p,q);
	return 0;
}
```
