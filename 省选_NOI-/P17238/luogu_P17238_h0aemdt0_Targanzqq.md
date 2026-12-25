看到这个式子，首先我们考虑按照 $\gcd$ 分类枚举：
$$
\begin{aligned}
&\sum_{i=1}^{n}\sum_{j=1}^{n}\gcd(ij,k)\\
=&\sum_{g=1}^ng\sum_{i=1}^{n}\sum_{j=1}^{n}[\gcd(\frac{ij}{g},\frac{k}{g})=1]\\
=&\sum_{g=1}^ng\sum_{i=1}^{n}\sum_{j=1}^{n}\sum_{d}\mu(d)[d\mid\frac{ij}{g}][d\mid\frac{k}{g}]\\
=&\sum_{T=1}^n\sum_{d}\mu(d)\frac{T}{d}\sum_{i=1}^{n}\sum_{j=1}^{n}[T\mid ij][T\mid k]\\
=&\sum_{T\mid k}\varphi(T)\sum_{i=1}^{n}\sum_{j=1}^{n}[T\mid ij]\\
\end{aligned}
$$

到这一步，有一个显然的做法就是先筛出来 $\varphi(T)$,然后枚举 $T$，把答案更新到 $T$ 的倍数中。而后面那一部分不难发现只和 $T$ 有关。设 $f(T)=\sum\limits_{i=1}^{n}\sum\limits_{j=1}^{n}[T\mid ij]$，考虑预处理。

不难发现，对于同一个 $i$ 所有的合法 $(i,j)$ 需要满足 $\frac{T}{\gcd(i,T)}\mid j$，所以答案就是 $\lfloor \frac{n}{\frac{T}{\gcd(i,T)}} \rfloor$。同样考虑枚举 $x=\gcd(i,T)$，就可以继续化简：

$$
\begin{aligned}
&\sum_{i=1}^{n}\sum_{j=1}^{n}[T\mid ij]\\
=&\sum_{x|T}\sum_{x|i}[\gcd(\frac{i}{x},\frac{T}{x})=1]\lfloor\frac{n}{\frac{T}{x}}\rfloor\\
=&\sum_{x|T}\lfloor\frac{n}{\frac{T}{x}}\rfloor\sum_d\mu(d)\sum_{x|i}[d\mid\frac{i}{x}][d\mid\frac{T}{x}]\\
=&\sum_{x|T}\lfloor\frac{n}{\frac{T}{x}}\rfloor\sum_{dx}\mu(d)[dx\mid T]\sum_{x|i}[dx\mid i]\\
=&\sum_{x|T}\lfloor\frac{n}{\frac{T}{x}}\rfloor\sum_{dx\mid T}\mu(d)\lfloor \frac{n}{dx} \rfloor\\
\end{aligned}
$$

到这一步，如果我们考虑**外层枚举 $x$**，那么我们就可以把后面这一堆整理成 $\sum\limits_{x|T}\lfloor\frac{n}{\frac{T}{x}}\rfloor g_x(T) $ 的形式。这是一个狄利克雷前缀和的形式，我们可以先初始化 $g_x(dx)=\mu(d)\lfloor \frac{n}{dx} \rfloor$，然后做狄利克雷前缀和更新到 $dx$ 的倍数中。然后我们再枚举 $x$ 的倍数，利用预处理好的 $g_x(T)$ 去更新 $f(T)$。因为我们在每个 $x$ 的**内部**都做一次狄利克雷前缀和，因此时间复杂度是 $O(n\log n\log\log n)$ 的，很可能会 TLE。这里非常感谢 [YL_LiLuo_SK](https://www.luogu.com.cn/user/429102) 花了一个半小时帮我卡常，还有我自己发现的一个问题，我简略地总结一下。

首先我们应该减少不必要的计算和取模，可以定义新变量去代替大量的乘除法运算。同时尽可能缩小空间也能卡一点。但瓶颈还是在于枚举倍数会造成内存不连续访问从而导致大量的 cache miss，一个效率很高的优化就是，可以每个 $x$ 内部处理的 $g_x(dx)$ 改成 $g_x(d)$，那么最终的 $g_x(T)$ 就是 $g_x(\frac{T}{x})$。其他的小细节写的时候注意一下就可以了。

```cpp
#include<bits/stdc++.h>
#define int uint32_t
#define ll uint64_t
#define mp make_pair
#define fi first
#define se second
#define lb lower_bound
#define fr front()
#define pii pair<int,int>
using namespace std;

int n,mod,top,p[5000005],phi[5000005],g[5000005];
bool dis[5000005];
int8_t mu[5000005];
ll f[5000005],a[5000005];

void findphi(){
    phi[1]=1;mu[1]=1;p[0]=1;
	for(int i=2;i<=n;i++){
		if(!dis[i])p[++top]=i,phi[i]=i-1,mu[i]=-1;
		for(int j=1;j<=top&&i*p[j]<=n;j++){
			int now=i*p[j];dis[now]=1;
			if(i%p[j]==0){phi[now]=phi[i]*p[j];break;}
			else phi[now]=phi[i]*(p[j]-1),mu[now]=-mu[i];
		}
	}
}

signed main(){
    ios::sync_with_stdio(false);
    cin>>n>>mod;findphi();
    for(int i=1;i<=n;i++){
        int q=n/i;
        for(int j=1;j<=q;++j)g[j]=(int)mu[j]*(int)(q/j);
        for(int k=1;k<=top&&p[k]<=q;++k){
            for(int j=1;j<=q/p[k];++j)g[j*p[k]]+=g[j];
        }
        for(int j=1;j<=q;++j)f[i*j]+=1ll*(n/j)*(uint32_t)g[j];
    }
    for(int i=1;i<=n;i++){
        ll k=1ll*phi[i]*f[i];
        for(int j=1;i*j<=n;j++)a[i*j]+=k;
    }
    ll ans=0;
    for(int i=1;i<=n;i++)ans=ans^(1ll*i*(a[i]%mod));
    cout<<ans;
}
