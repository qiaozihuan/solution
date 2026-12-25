:::info[Update。]
[递推式。](https://www.luogu.com.cn/article/kw97yuca)
:::

[题目。](https://www.luogu.com.cn/problem/P5084)

注意到 $n \le 4$ 且 $m$ 也不大考虑直接分讨~~主要是通项的我也不会~~。

这里直接用最基础的方法推式子~~韦达我也不会~~。

设 $ans_{i}=\sum_{j=1}^{n}a_{j}^i$。

:::info[$n=1$ 时。]
$$
ans_{m}=a_{1}^m
$$
:::

:::info[$n=2$ 时。]
当 $m=0$ 时 $ans_{0}=2$。

当 $m=1$ 时 $ans_{1}=a_{1}$。

当 $m \ge 2$ 时。

$$
\because a^{x}+b^{x}=(a^{x-1}+b^{x-1})(a+b)-(a^{x-2}+b^{x-2})ab \\
 \therefore ans_{m}=ans_{m-1}a_{1}-ans_{m-2}a_{2}
$$
:::

:::info[$n=3$ 时。]
当 $m=0$ 时 $ans_{0}=3$。

当 $m=1$ 时 $ans_{1}=a_{1}$。

当 $m=2$ 时。

$$
a^2+b^2+c^2 =(a+b+c)^2-2(ab+ac+bc) \\
\therefore ans_{2}=a_{1}^2-2a_{2}
$$

当 $m \ge 3$ 时。

$$
\begin{aligned}

& a^x+b^x+c^x \\

& =(a^{x-1}+b^{x-1}+c^{x-1})(a+b+c) - (a^{x-1}b+a^{x-1}c+b^{x-1}a+b^{x-1}c+c^{x-1}a+c^{x-1}b) \\ 

& =(a^{x-1}+b^{x-1}+c^{x-1})(a+b+c) -(ab(a^{x-2}+b^{x-2})+ac(a^{x-2}+c^{x-2})+bc(b^{x-2}+c^{x-2})) \\

& =(a^{x-1}+b^{x-1}+c^{x-1})(a+b+c) - (ab(a^{x-2}+b^{x-2}+c^{x-2})+ac(a^{x-2}+c^{x-2}+b^{x-2})+bc(b^{x-2}+c^{x-2}+a^{x-2})- (abc^{x-2} +ab^{x-2}c+a^{x-2}bc)) \\

& =(a^{x-1}+b^{x-1}+c^{x-1})(a+b+c) - (a^{x-2}+b^{x-2}+c^{x-2})(ab+ac+bc)+(a^{x-3}+b^{x-3}+c^{x-3})abc \\

\end{aligned}\\
\therefore ans_{m}=ans_{m-1}a_{1}-ans_{m-2}a_{2}+ans_{m-3}a_{3}\\
$$
:::

:::info[$n=4$ 时。]
当 $m=0$ 时 $ans_{0}=4$。

当 $m=1$ 时 $ans_{1}=a_{1}$。

当 $m=2$ 时。

$$
\begin{aligned}

& a^{x-1}+b^{x-1}+c^{x-1}+d^{x-1} \\

& =(a+b+c+d)^2-(a(b+c+d)+b(a+c+d)+c(a+b+d)+d(a+b+c))\\

& =(a+b+c+d)^2-2(ab+ac+ad+bc+bd+cd)\\
\end{aligned}\\

\therefore ans_{2}=a_{1}^2-2a_{2}
$$

当 $m=3$ 时。

$$
\begin{aligned}

& a^3+b^3+c^3+d^3\\

& =(a^2+b^2+c^2+d^2)(a+b+c+d)-(a^2(b+c+d)+b^2(a+c+d)+c^2(a+b+d)+d^2(a+b+d))\\

& =(a^2+b^2+c^2+d^2)(a+b+c+d)-(ab(a+b)+ac(a+c)+bc(b+c)+ad(a+d)+bd(b+d)+cd(c+d))\\

& =(a^2+b^2+c^2+d^2)(a+b+c+d)-
(a+b+c+d)(ab+ac+bc+ad+bd+cd)+3(abc+abd+acd+bcd)\\

\end{aligned}\\
\therefore ans_{3}=ans_{2}a_{1}-ans_{1}a_{2}+3a_{3}
$$

当 $m \ge 4$ 时。

$$
\begin{aligned}

&a^x+b^x+c^x+d^x\\

&=(a^{x-1}+b^{x-1}+c^{x-1}+d^{x-1})(a+b+c+d)-(a^{x-1}(b+c+d)+b^{x-1}(a+c+d)+c^{x-1}(a+b+d)+d^{x-1}(a+b+d))\\

&=(a^{x-1}+b^{x-1}+c^{x-1}+d^{x-1})(a+b+c+d)-(ab(a^{x-2}+b^{x-2})+ac(a^{x-2}+c^{x-2})+bc(b^{x-2}+c^{x-2})+ad(a^{x-2}+d^{x-2})+bd(b^{x-2}+d^{x-2})+cd(c^{x-2}+d^{x-2}))\\

&=(a^{x-1}+b^{x-1}+c^{x-1}+d^{x-1})(a+b+c+d)-
(a^{x-2}+b^{x-2}+c^{x-2}+d^{x-2})(ab+ac+bc+ad+bd+cd)
+(a^{x-3}+b^{x-3}+c^{x-3}+d^{x-3})(abc+abd+acd+bcd)-
(a^{x-4}+b^{x-4}+c^{x-4}+d^{x-4})abcd
\\
\end{aligned}\\

\therefore ans_{m}=ans_{m-1}a_{1}-ans_{m-2}a_{2}+ans_{m-3}a_{3}-ans_{m-4}a_{4}
$$
:::

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
using ll = long long;
#define rep(i,l,r) for(int i=(l);i<=(r);++i)
#define per(i,r,l) for(int i=(r);i>=(l);--i)

const int N = 4e5+5;
const ll mod=(ll)1e7+29;
ll a[N],n,m,ans[N];
ll pom(ll a,ll b){ll res=1;for(;b;b>>=1,a=a*a%mod) if(b&1) res=res*a%mod;return res;}
void solve(){
	cin>>n>>m;
	rep(i,1,n) cin>>a[i];
	auto get=[](ll x){x%=mod;if(x<0) x+=mod;return x;};
	if(n==1) cout<<pom(a[1],m);
	else if(n==2){
		ans[0]=2;
		ans[1]=a[1];
		rep(i,2,m) ans[i]=get(ans[i-1]*a[1]-ans[i-2]*a[2]);
		cout<<ans[m];
	}
	else if(n==3){
		ans[0]=3;
		ans[1]=a[1];
		ans[2]=get(a[1]*a[1]-2*a[2]);
		rep(i,3,m) ans[i]=get(ans[i-1]*a[1]-ans[i-2]*a[2]+ans[i-3]*a[3]);
		cout<<ans[m];
	}
	else{
		ans[0]=4;
		ans[1]=a[1];
		ans[2]=get(a[1]*a[1]-2*a[2]);
		ans[3]=get(a[1]*ans[2]-a[1]*a[2]+3*a[3]);
		rep(i,4,m) ans[i]=get(ans[i-1]*a[1]-ans[i-2]*a[2]+ans[i-3]*a[3]-ans[i-4]*a[4]);
		cout<<ans[m];
	}
}
int main(){
	solve();
}
```
:::
