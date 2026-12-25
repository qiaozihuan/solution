# Solution

考虑枚举线段的两个端点，计算这条线段经过了多少个其他的点。

不妨设这条线段的位移是 $\vec v = (x,y)$，且 $xy \neq 0$，则中间有 $\gcd(x,y)-1$ 个点。

因此不考虑那些坐标轴的平行线，答案是：
$$
\begin{aligned}
 & 2 \sum_{x=1}^n \sum_{y=1}^m \gcd(x,y) (n-x)(m-y) \\
=& 2 \sum_{d=1}^{\min(n,m)} d\sum_{x=1}^n \sum_{y=1}^m [\gcd(x,y) = d] (n-x)(m-y) \\
=& 2 \sum_{d=1}^{\min(n,m)} d\sum_{t=1}^{\lfloor \frac{\min(n,m)}{d} \rfloor} \mu(t) (\sum_{j=1}^{\lfloor \frac{n}{dt} \rfloor} n-dtj)(\sum_{j=1}^{\lfloor \frac{m}{dt} \rfloor} m-dtj)
\end{aligned}
$$
对于本题而言，可以直接枚举 $T=dt$。发现你只需要求解 $f = \mathrm{Id} * \mu$（其中 `*`  是狄利克雷卷积），用类似狄利克雷前缀和的手段可以  $O(n \log \log n)$ 解决。

如果你乐意推复杂的式子，显然可以做到 $O(n \log \log n)$ 预处理，$O(\sqrt n)$ 查询（整除分块）。

但是愚蠢、懒惰而又摆烂的 Purslane 选择使用 $O(n \log n)$ 暴力预处理，$O(n)$ 查询。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=50000+10,MOD=1e9+7;
int n,m,mu[MAXN],f[MAXN],flg[MAXN],ans;
void init(int mx) {
	vector<int> pr;
	mu[1]=1;
	ffor(i,2,mx) {
		if(!flg[i]) mu[i]=-1,pr.push_back(i);
		for(auto v:pr) {
			if(i*v>mx) break ;
			flg[i*v]=1;
			if(i%v==0) break ;
			mu[i*v]=-mu[i];
		}
	}
	ffor(x,1,mx) ffor(d,1,mx/x) f[x*d]=(f[x*d]+mu[x]*(d-1))%MOD;
	return ;
}
int calc_seq(int f,int l,int n) {return (f+l)*n/2%MOD;}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m,init(min(n,m));
	ffor(T,1,min(n,m)) ans=(ans+f[T]*calc_seq(n%T,n-T,n/T)%MOD*calc_seq(m%T,m-T,m/T))%MOD;
	ans=(ans*2+n*(n-1)*(n-2)/6%MOD*m+m*(m-1)*(m-2)/6%MOD*n)%MOD;
	cout<<(ans%MOD+MOD)%MOD;
	return 0;
}
```

$\rm UPD$：哎，$\mathrm{Id} * \mu = \varphi$。因此不需要狄利克雷前缀和，直接线性筛就好了。。。
