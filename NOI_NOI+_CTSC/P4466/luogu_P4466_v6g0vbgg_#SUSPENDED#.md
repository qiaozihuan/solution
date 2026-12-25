# Solution

中途的一个等号直接代进了原式，这很容易理解：

$$
\begin{aligned}
\sum_{a=1}^n\sum_{b=1}^n[a+b\mid ab]&=\sum_{k}\sum_{a=1}^{\lfloor \frac n k \rfloor}\sum_{b=1}^{\lfloor \frac n k \rfloor}[\gcd(a,b)=1][ak+bk\mid abk^2]
\\
&=\sum_{k}\sum_{a=1}^{\lfloor \frac n k \rfloor}\sum_{b=1}^{\lfloor \frac n k \rfloor}[\gcd(a,b)=1][a+b\mid k]
\\
&=\sum_{a=1}^{n}\sum_{b=1}^{n}[\gcd(a,b)=1]\lfloor \frac n {(a+b)\max(a,b)}\rfloor
\\
&=\sum_{a=1}^{n}\sum_{b=1}^{a-1}[\gcd(a,b)=1]\lfloor \frac n {a(a+b)}\rfloor
\end{aligned}
$$

还是只用求中间的。

$$
\begin{aligned}
\sum_{a=1}^{n}\sum_{b=1}^{a-1}[\gcd(a,b)=1]\lfloor \frac n {a(a+b)}\rfloor&=\sum_{a=1}^{n}\sum_{b=1}^{a-1}\sum_{d\mid\gcd(a,b)}\mu(d)\lfloor \frac n {a(a+b)}\rfloor
\\
&=\sum_{d}\mu(d)\sum_{a=1}^{\lfloor\frac n d\rfloor}\sum_{b=1}^{a-1}\lfloor \frac n {a(a+b)d^2}\rfloor
\\
\end{aligned}
$$

由于 $a(a+b)d^2\le n$ 的约束，即可直接枚举。复杂度非常的健康（温馨小提示：如果直接写常数不太健康）。

# Code

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
int cnt,prim[1000001],mu[1000001];
bool vis[1000001];
void get_mu(ll n) {
	mu[1]=1;
	for(int i=2;i<=n;i++) {
		if(!vis[i])	cnt++,prim[cnt]=i,mu[i]=-1;
		for(int j=1;j<=cnt&&prim[j]*i<=n;j++) {
			vis[i*prim[j]]=1;
			if(!(i%prim[j])) {
				mu[i*prim[j]]=0;
				break;
			}
			mu[i*prim[j]]=-mu[i];
		}
	}
}
int main() {
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	get_mu(1000000);
	int n;
	cin>>n;
	ll ans=0;
	int op=sqrt(n);
	for(int d=1;d<=op;d++) {
		int m=mu[d];
		if(m!=0) {
			ll opp=n/(d*d);
			opp=sqrt(opp);
			for(ll a=1;a<=opp;a++) {
				ll l=a+1;
				while(l<=n/(a*d*d)&&a*2>l) {
					ll r=(n/(a*d*d))/((n/(a*d*d))/l);
					r=min(r,a*2-1);
					ans+=m*(n/(a*l*d*d))*(r-l+1);
					l=r+1;
				}
			}
		}
	}
	cout<<ans;
}
```
