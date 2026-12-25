好题。

更新了更优复杂度做法，置于文末。

## 一
---

方差和排列的组合，我还没见过。但是方差的定义式太丑了，考虑转换一下形式。由初中知识，方差的另一种表达形式为：

$$\frac{1}{n}\sum_{i=1}^nx_i^2-\frac{1}{n^2}(\sum_{i=1}^nx_i)^2$$

先丢掉系数，分别考虑左右两个部分，记为 $s1,s2$。先考虑较简单的 $s1$。记 $c_i,h_i$ 分别为 $a_n,b_n$ 中值为 $i$ 的个数，$m$ 为值域。我们来考虑对 $n!$ 种排列的贡献。下文的 $x_i$ 即为原题的 $c_i$。

$$
\begin{aligned}
s1=&\sum_{p}\sum_{i=1}^nx_i^2 \\
=&(n-1)!\sum_{i=1}^n\sum_{j=1}^n(a_i,b_j)^2\\
=&(n-1)!\sum_{d=1}^md^2\sum_{i=1}^{\frac{m}{d}}\sum_{j=1}^{\frac{m}{d}} c_ih_j[(i,j)==1]\\
=&(n-1)!\sum_{d=1}^md^2\sum_{t=1}^{\frac{m}{d}}\mu(t)\sum_{i=1}^{\frac{m}{dt}}c_{idt}\sum_{j=1}^{\frac{m}{dt}} h_{jdt}\\
\end{aligned}
$$

发现后面那两个 $c_{idt},h_{jdt}$ 的意义为 $a_n,b_n$ 中 $dt$ 的倍数的个数，我们把它预处理出来，记为 $f_i,g_i$。则：

$$
\begin{aligned}
s1=&(n-1)!\sum_{d=1}^md^2\sum_{t=1}^{\frac{m}{d}}\mu(t)\sum_{i=1}^{\frac{m}{dt}}c_{idt}\sum_{j=1}^{\frac{m}{dt}} h_{jdt}\\
=&(n-1)!\sum_{d=1}^md^2\sum_{t=1}^{\frac{m}{d}}\mu(t)f_{dt}g_{dt}

\end{aligned}
$$

枚举 $d,t$ 的复杂度是调和级数，$f,g$ 也可以调和计数或者狄利克雷前缀和算出，这部分复杂度是可以接受的。

接下来考虑 $s2$，方法还是考虑对于整个 $n!$ 种排列的贡献。

因为:

$$(\sum_{i=1}^nx_i)^2=\sum_{i=1}^n\sum_{j=1}^n[i\ne j]x_iy_j+\sum_{i=1}^nx_i^2$$

所以：

$$
\begin{aligned}
s2=&\sum_p(\sum_{i=1}^nx_i)^2\\
=&\sum_p(\sum_{i=1}^n\sum_{j=1}^nx_ix_j)\\
=&(n-2)!\sum_{i=1}^n\sum_{j=1}^n\sum_{x=1}^n\sum_{y=1}^n[x\ne i][y \ne j](a_i,b_j)(a_x,b_y)+\sum_p\sum_{i=1}^nx_i^2\\
=&(n-2)!\sum_{i=1}^n\sum_{j=1}^n\sum_{x=1}^n\sum_{y=1}^n[x\ne i][y \ne j](a_i,b_j)(a_x,b_y)+s1

\end{aligned}
$$

我们发现这两个不等于的限制无法简单做到，于是考虑容斥，即上式左边等于无限制的值减去一定满足两个限制之一的值，然后再加上两个限制都满足的值，我们把上面所说的四个部分记为 $A,B,C,D$，则 $s2=A-B-C+D+s1$。

继续我们的推导。

$$
\begin{aligned}
A=&(n-2)!\sum_{i=1}^n\sum_{j=1}^n\sum_{x=1}^n\sum_{y=1}^n(a_i,b_j)(a_x,b_y)\\
=&(n-2)!(\sum_{i=1}^n\sum_{j=1}^n(a_i,b_j))^2\\
=&(n-2)!(\sum_{d=1}^md\sum_{i=1}^{\frac{m}{d}}\sum_{j=1}^{\frac{m}{d}}[(i,j)==1]c_ih_j)^2\\
=&(n-2)!(\sum_{d=1}^md\sum_{t=1}^{\frac{m}{d}}\mu(t)f_{dt}g_{dt})^2

\end{aligned}
$$

$A$ 与 $s1$ 是很类似的，不再赘述。

$$
\begin{aligned}
B=&(n-2)!\sum_{i=1}^n\sum_{x=1}^n\sum_{y=1}^n(a_i,b_x)(a_i,b_y)\\
=&(n-2)!\sum_{i=1}^n(\sum_{j=1}^n(a_i,b_j))^2\\
=&(n-2)!\sum_{i=1}^mc_i(\sum_{d|i}d\sum_{j=1}^{\frac{m}{d}}[(\frac{i}{d},j)==1]h_{jd})^2\\
=&(n-2)!\sum_{i=1}^mc_i(
\sum_{d|i}d\sum_{t|\frac{i}{d}}\mu(t)g_{dt})^2\\
=&(n-2)!\sum_{i=1}^mc_i(\sum_{t|i}g_t\sum_{d|t}d\mu(\frac{t}{d}))^2\\

\end{aligned}

$$

我们发现平方项里面是只与 $t$ 有关的，与 $i$ 无关，所以我们可以先预处理出来，具体地：

$$G(n)=\sum_{t|n}g_t\sum_{d|t}d\mu(\frac{t}{d})$$

后面的 $\sum\limits_{d|t}d\mu(\frac{t}{d})$ 是一个标准的狄利克雷卷积的形式。我们知道：


$$Id*\mu=\varphi$$

所以有：

$$G(n)=\sum_{d|n}g_d\varphi(d)$$

$$B=(n-2)!\sum_{i=1}^mc_iG(i)^2$$

可以在调和级数复杂度内处理处所有的 $G$。

$C$ 的处理是类似的。

$$F(n)=\sum_{d|n}f_d\varphi(d)$$

$$C=(n-2)!\sum_{i=1}^mh_iF(i)^2$$

然后发现 $D$ 就等于 $\frac{s1}{n-1}$。有这样一个分母是因为前面阶乘的系数不同。

所以这道题就做完了。我们算出 $s1,s2$，那么答案为：

$$\frac{1}{n}s1-\frac{1}{n^2}s2$$


## 二
---

具体实现方面，$f,g,F,G$ 都可以通过暴力的枚举倍数或者是狄利克雷前缀和后缀和求出，复杂度分别为 $O(m\log m)$ 和 $O(m\log\log m)$。

但是我的实现可能比较劣，因为至少有一步我是需要枚举到调和级数的，也就是算 $A,D$ 的时候，这也成为我做法的复杂度瓶颈，但我懒的想了。


```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#define ll long long
#define mod 1000000007
using namespace std;

int n,m=1000000,cnt;
int a[1000005];
int b[1000005];
int c[1000005];
int h[1000005];
ll fac[1000005];
int f[1000005];
int g[1000005];
ll F[1000005];
int mu[1000005];
int oular[1000005];
int prime[150005];
bool mp[1000005];

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

inline ll calc(ll x,ll k){
	ll tmp=1;
	while(k){
		if(k&1) tmp=tmp*x%mod;
		x=x*x%mod;
		k>>=1;
	}
	return tmp;
}

int main(){
	// freopen("qwq.in","r",stdin);
	in(n);
	for(int i=1;i<=n;i++) in(a[i]),c[a[i]]++;
	for(int i=1;i<=n;i++) in(b[i]),h[b[i]]++;
	fac[0]=1;
	for(int i=1;i<=n;i++) fac[i]=1ll*fac[i-1]*i%mod;
	for(int i=1;i<=m;i++)
		for(int j=i;j<=m;j+=i) f[i]+=c[j],g[i]+=h[j];
	for(int i=1;i<=m;i++) F[i]=1ll*f[i]*g[i]%mod;
	mu[1]=oular[1]=1;
	for(int i=2;i<=m;i++){
		if(!mp[i]) mu[i]=-1,prime[++cnt]=i,oular[i]=i-1;
		for(int j=1;j<=cnt&&i*prime[j]<=m;j++){
			mp[i*prime[j]]=1;
			if(i%prime[j]==0){
				oular[i*prime[j]]=oular[i]*prime[j];
				break;
			}
			mu[i*prime[j]]=-mu[i];
			oular[i*prime[j]]=oular[i]*(prime[j]-1);
		}
	}

	ll A=0,B=0,C=0,D=0;
	for(int d=1;d<=m;d++){
		ll ss=0;
		for(int t=1;t<=m/d;t++) (ss+=mod+mu[t]*F[d*t])%=mod;
		D=(D+ss*d%mod*d%mod+mod)%mod;
		A=(A+ss*d%mod+mod)%mod;
	}
	(A*=A%mod)%=mod;

	memset(F,0,sizeof(F));

	for(int i=1;i<=m;i++)
		for(int j=i;j<=m;j+=i) (F[j]+=g[i]*oular[i]%mod)%=mod;
	for(int i=1;i<=m;i++) B=(B+c[i]*F[i]%mod*F[i]%mod)%mod;

	memset(F,0,sizeof(F));

	for(int i=1;i<=m;i++)
		for(int j=i;j<=m;j+=i) (F[j]+=f[i]*oular[i]%mod)%=mod;
	for(int i=1;i<=m;i++) C=(C+h[i]*F[i]%mod*F[i]%mod)%mod;

	ll inv=calc(n,mod-2);
	ll s1=D*fac[n-1]%mod;
	ll s2=(fac[n-2]*(A-B-C+D+mod+mod)%mod+s1)%mod;
	printf("%lld\n",(s1-s2*inv%mod+mod)%mod*inv%mod);

	return 0;
}
```

## 三
---

更优秀的实现？

上文说到我在算 $A,D$ 时无法避免地要达到调和级数复杂度，但我想了半个小时后发现并不是这样的。总时间复杂度已被我优化至 $O(m\log\log m)$。

$f,g$ 用狄利克雷后缀和是平凡的，下面主要说如何降低处理 $A,D$ 的复杂度。

令 $T(n)=f_{n}g_{n}$。

由上：

$$
\begin{aligned}

A=&(n-2)!(\sum_{d=1}^md\sum_{t=1}^{\frac{m}{d}}\mu(t)f_{dt}g_{dt})^2\\
=&(n-2)!(\sum_{d=1}^md\sum_{t=1}^{\frac{m}{d}}\mu(t)T(dt))^2\\
=&(n-2)!(\sum_{t=1}^mT(t)\sum_{d|t}d\mu(\frac{t}{d}))^2\\

=&(n-2)!(\sum_{t=1}^mT(t) \varphi(t))^2

\end{aligned}
$$

这样的话只算 $A$ 的复杂度被降低至线性。接下来考虑 $D$。

$$
\begin{aligned}

D=&(n-2)!\sum_{d=1}^md^2\sum_{t=1}^{\frac{m}{d}}\mu(t)f_{dt}g_{dt}\\
=&(n-2)!\sum_{d=1}^md^2\sum_{t=1}^{\frac{m}{d}}\mu(t)T(dt)\\
=&(n-2)!\sum_{t=1}^mT(t)\sum_{d|t}d^2\mu(\frac{t}{d})

\end{aligned}
$$

到这里好像推不了了？其实还是可以的。我们知道 $Id_{k},\mu$ 均为积性函数，那么它们的狄利克雷卷积一定也是积性函数。也就是说，如果我们令 $H(n)=\sum\limits_{d|n}d^2\mu(\frac{n}{d})$，那么 $H(n)$ 是可以用线性筛直接筛出来的。

我的解决办法也的确是这样，注意到这里只需要用到 $d^2$，所以线性筛出这个积性函数非常简单。至此，我们可以在线性复杂度内完成对 $A,D$ 的计算。比较有意思的是，曾经我们认为是复杂度瓶颈的部分已经做到了更优的复杂度，当然，预处理 $f,g$ 还是少不了狄利克雷后缀和的。

然后还有一个比较有意思的是，我们的 $\mu$ 曾几乎出现在每一个式子里，但是经过我们利用狄利克雷卷积和线性筛，$\mu$ 已经是完全不需要的了！甚至都不用顺便筛出来，有些大道至简的感觉。

放一下 $O(m\log\log m)$ 的实现，目前是次优解。

---
```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#define ll long long
#define mod 1000000007
using namespace std;

int n,m,cnt;
int a[1000005];
int b[1000005];
int c[1000005];
int h[1000005];
ll fac[1000005];
int f[1000005];
int g[1000005];
ll F[1000005];
ll H[1000005];
int low[1000005];
int oular[1000005];
int prime[150005];
bool mp[1000005];

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

inline ll calc(ll x,ll k){
	ll tmp=1;
	while(k){
		if(k&1) tmp=tmp*x%mod;
		x=x*x%mod;
		k>>=1;
	}
	return tmp;
}

inline void Dirichlet1(){
	for(int i=1;i<=cnt;i++)
		for(int j=m/prime[i];j>=1;j--)
			F[j]=(F[j]+F[j*prime[i]])%mod;
	return ;
}

inline void Dirichlet2(){
	for(int i=1;i<=cnt;i++)
		for(int j=1;j<=m/prime[i];j++)
			F[j*prime[i]]=(F[j*prime[i]]+F[j])%mod;
	return ;
}

inline void init(){
    H[1]=low[1]=oular[1]=1;
    for(int i=2;i<=m;i++){
        if(!mp[i]) low[i]=prime[++cnt]=i,H[i]=(1ll*i*i-1)%mod,oular[i]=i-1;
        for (ll j=1;j<=cnt&&i*prime[j]<=m;j++){
            mp[i*prime[j]]=1;
            if (i%prime[j]==0){
                low[i*prime[j]]=low[i]*prime[j];
                if (low[i]==i)
                    H[i*prime[j]]=H[i]*prime[j]%mod*prime[j]%mod;
                else
                    H[i*prime[j]]=H[i/low[i]]*H[low[i]*prime[j]]%mod;
               	oular[i*prime[j]]=oular[i]*prime[j];
                break;
            }
            low[i*prime[j]]=prime[j];
            H[i*prime[j]]=H[i]*H[prime[j]]%mod;
            oular[i*prime[j]]=oular[i]*(prime[j]-1);
        }
    }
    return ;
}

int main(){
	in(n);
	for(int i=1;i<=n;i++) in(a[i]),c[a[i]]++,m=max(m,a[i]);
	for(int i=1;i<=n;i++) in(b[i]),h[b[i]]++,m=max(m,b[i]);
	fac[0]=1;
	for(int i=1;i<=n;i++) fac[i]=1ll*fac[i-1]*i%mod;
	init();
	for(int i=1;i<=m;i++) F[i]=c[i];
	Dirichlet1();
	for(int i=1;i<=m;i++) f[i]=F[i],F[i]=h[i];
	Dirichlet1();
	for(int i=1;i<=m;i++) g[i]=F[i];
	for(int i=1;i<=m;i++) F[i]=1ll*f[i]*g[i]%mod;
	ll A=0,B=0,C=0,D=0;
	for(int d=1;d<=m;d++){
		D=(D+H[d]*F[d]%mod)%mod;
		A=(A+F[d]*oular[d]%mod)%mod;
	}
	(A*=A%mod)%=mod;
	for(int i=1;i<=m;i++) F[i]=g[i]*oular[i]%mod;
	Dirichlet2();
	for(int i=1;i<=m;i++) B=(B+c[i]*F[i]%mod*F[i]%mod)%mod;
	for(int i=1;i<=m;i++) F[i]=f[i]*oular[i]%mod;
	Dirichlet2();
	for(int i=1;i<=m;i++) C=(C+h[i]*F[i]%mod*F[i]%mod)%mod;
	ll inv=calc(n,mod-2);
	ll s1=D*fac[n-1]%mod;
	ll s2=(fac[n-2]*(A-B-C+D+mod+mod)%mod+s1)%mod;
	printf("%lld\n",(s1-s2*inv%mod+mod)%mod*inv%mod);

	return 0;
}
```
