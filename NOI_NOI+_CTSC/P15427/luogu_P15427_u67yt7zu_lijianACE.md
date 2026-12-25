## P15427 Nobody Tells (Original Version) 题解  

第一次自己切紫题，好题啊！  

看到题面这个形式，猜测与斐波那契数列有一定的关系，不难发现，$p=q=1$ 是即为斐波那契数列。我们尝试推导其公式。  

这里有个很奇妙的方法推导，考虑 $x^2-px-q=0$，有 $\Delta=\sqrt{p^2+4q}$，$x_1=\dfrac{p+\Delta}{2}$，$x_2=\dfrac{p-\Delta}{2}$。转换，有 $x^2=px+q$。  

现在考虑 $x^3$，有 $x^3=x \times x^2=x \times (px+q)=px^2+qx=p\times(px+q)+qx=(p^2+q)x+pq$。  

有什么用？我们来手推前几项，有 $f_0=1$，$f_1=p$，$f_2=pf_1+qf_0=p^2+q$，正好与 $x^3$ 化简后 $x$ 系数一致！  

再来一次，考虑 $x^4$，有 $x^4=x \times x^3=x\left[ (p^2+q)x+pq \right]=(p^2+q)x^2+pqx=(p^2+q)(px+q)+pqx=(p^3+2pq)x+q(p^2+q)$，而 $f_3=pf_2+qf_1=p^3+2pq$，再次与 $x$ 系数一致！并且，我们发现常数项即为 $qf_1$，且前面 $x^3$ 的常数可以表示为 $qf_0$，这提示我们可能有 $x^n=f_{n-1}x+qf_{q-2}(n\ge2)$。  

考虑数学归纳法，显然对于 $n=2$ 上式成立。假设对于 $2$ 到 $n-1$，上式都成立，有 $x^n=x\times x^{n-1}=x(f_{n-2}x+qf_{n-3})=f_{n-2}x^2+qf_{n-3}x=f_{n-2}(px+q)+qf_{n-3}x=(pf_{n-2}+qf_{n-3})x+qf_{n-2}=f_{n-1}x+qf_{q-2}$，归纳成立。  

于是有 $x^{n+1}=f_nx+qf_{n-1}$，由于 $x_1$，$x_2$ 为原方程的解，故  

$\begin{cases}
x_1^{n+1}=f_nx_1+qf_{n-1}
\\
x_2^{n+1}=f_nx_2+qf_{n-1}
\end{cases}$  

相减，有 $f_n(x_1-x_2)=x_1^{n+1}-x_2^{n+1}$。由于 $x_1-x_2=\dfrac{p+\Delta-(p-\Delta)}{2}=\Delta$，且 $p^2+q>0$，故 $f_n$ 的最终公式为  

$f_n=\dfrac{x_1^{n+1}-x_2^{n+1}}{\Delta}$，当 $n=0$ 或 $1$ 时上式同样成立。  

现在考虑此题，因为 $x_1$，$x_2$ 为 $x^2-px-q=0$ 的两解，故有  

$\begin{cases}
x_1+x_2=p
\\
x_1x_2=-q
\end{cases}$  

由于通项公式难以凑出加和形式，故尝试从 $x_1x_2=-q$ 上面突破。 

$f_n^2=\dfrac{x_1^{2n+2}+x_2^{2n+2}-2(x_1x_2)^{n+1}}{\Delta^2}=\dfrac{x_1^{2n+2}+x_2^{2n+2}-2(-q)^{n+1}}{\Delta^2}$。现在只需要凑出 $x_1^{2n+2}+x_2^{2n+2}$ 与 $\Delta^2$ 即可，显然最好是 $f_if_j$ 的形式，这样自带 $\Delta^2$。因为 $x_1^{i+1}x_1^{j+1}=x_1^{2n+2}$，为了好办，取 $i=n-1$，$j=n+1$，有 

$f_{n-1}f_{n+1}=\dfrac{x_1^{2n+2}+x_2^{2n+2}-x_1^nx_2^{n+2}-x_1^{n+2}x_2^n}{\Delta^2}=\dfrac{x_1^{2n+2}+x_2^{2n+2}-(-q)^n(x_1^2+x_2^2)}{\Delta^2}$，相减，得  

$f_n^2-f_{n-1}f_{n+1}=\dfrac{(-q)^n(x_1^2+x_2^2+2q)}{\Delta^2}=\dfrac{(-q)^n(\frac{2p^2+2(p^2+4q)}{4}+2q)}{\Delta^2}=\dfrac{(-q)^n(p^2+4q)}{\Delta^2}=(-q)^n$。最终，我们得到 $f_n^2-f_{n-1}f_{n+1}=(-q)^n$。  

回到题目，限制提问三个数提示我们询问 $n-1$，$n$，$n+1$ 这样连续的三个数，考虑询问 $f_{M-1}$，$f_{M-2}$，$f_{M-3}$，通过上面的式子，有 $f_{M-2}^2-f_{M-1}f_{M-3} \equiv (-q)^{M-2} \pmod{M}$，由于 $M$ 是质数，有 $(-q)^{M-1} \equiv 1 \pmod{M}$，故求 $f_{M-2}^2-f_{M-1}f_{M-3}$ 的逆元再变号即可求出 $q$，由 $q$ 与 $f_{M-1}=pf_{M-2}+qf_{M-3}$ 求 $p=\dfrac{f_{M-1}-qf_{M-3}}{f_{M-2}}$即可。  

如果真的这么写，就会导致 WA。毕竟题目允许两个答案，怎么可能这么简单，否则就没有意义了。回看求 $p$，发现题目没有保证 $f_{M-2} \not\equiv 0 \pmod{M}$，当 $f_{M-2} \equiv 0 \pmod{M}$ 时，其逆元不存在。所以先询问 $f_{M-2}$，其不为 $0$ 时再按上面询问。下面讨论 $f_{M-2}=0$ 的情况。（以下皆在模意义下讨论） 

因为 $f_{M-2}=0$，于是 $f_{M-1}=qf_{M-3}$，而 $f_{M-1}^2-f_{M-2}f_{M}=f_{M-1}^2=(-q)^{M-1} \equiv 1 \pmod{M}$，而 $M$ 为质数，故 $f_{M-1}=\pm 1$，于是 $f_{M-3}=\pm\frac{1}{q}$，分类讨论，再询问 $f_{M-4}$。显然 $f_{M-3}$ 不为 $0$，因为这样的话所有数皆为 $0$，故 $f_{M-2}=0=pf_{M-3}+qf_{M-4}$，于是 $p=-\dfrac{qf_{M-4}}{f_{M-3}}$，结束。  

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
ll p,q,L,M;
ll f[5];
int T;
ll ask(ll x){
	cout<<"? "<<x<<endl;
	ll k;
	cin>>k;
	return k;
}
ll fast_pow(ll a,ll x){
	ll ans=1;
	while(x){
		if(x&1) ans=ans*a%M;
		a=a*a%M;
		x>>=1;
	}
	return ans;
}
void solve(ll p1,ll q1,ll p2,ll q2){
	cout<<"! "<<p1<<' '<<q1<<' '<<p2<<' '<<q2<<endl;
}
int main(){
	cin>>T;
	while(T--){
		cin>>M>>L;
		f[2]=ask(M-2);
		f[3]=ask(M-3);
		if(f[2]){
			f[1]=ask(M-1);
			q=fast_pow(((f[2]*f[2]-f[1]*f[3])%M+M)%M,M-2);
			q=(M-q)%M;
			p=(f[1]-q*f[3])%M;
			p=(p+M)%M*fast_pow(f[2],M-2)%M;
			solve(p,q,p,q);
		}
		else{
			f[1]=ask(M-4);
			q=fast_pow(f[3],M-2);
			p=(M-q)%M*f[1]%M*fast_pow(f[3],M-2)%M;
			ll q1=fast_pow(f[3],M-2);
			q1=(M-q1)%M;
			ll p1=(M-q1)%M*f[1]%M*fast_pow(f[3],M-2)%M;
			solve(p,q,p1,q1);
		}
		
	}
	return 0;
}
```
