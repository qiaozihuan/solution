考虑给定质数 $p$ 与其一个原根 $g$。

现有 $q$ 组询问，其中 $q\le 5\times 10^5$，每组询问给出整数 $y$，求最小的非负整数 $x$ 使得 $g^x\equiv y\pmod p$。

首先还是可以直接暴力硬做。直接用上面的 BSGS 套就完了，但是注意到 $p$ 可以达到 $10^9+7$ 这个量级，很显然要炸。考虑优化。

---

注意到 $p$ 和 $g$ 是全局不变的，而我们要查询的 $y\in (0,p)$，唯一能做的只有预处理。如何预处理呢？我们考虑仍然使用 $\sqrt p+1$ 作为分界线，对于小于 $\sqrt p+1$ 的数，我们直接采用暴力进行预处理，对于后者，我们考虑如何通过前者来获取答案。

对于当前的询问 $y$，我们考虑基于其对 $p$ 做一定的操作，类似于 BSGS 的时候，对着 $x$ 做拆分操作一样，我们这里将 $p$ 拆成 $vy+r$，那么恒有：

$$vy+r \equiv 0 \pmod p$$

移项有：

$$vy \equiv -r \pmod p$$

注意到 $p$ 为质数，故 $v$ 恒有逆元，故而左右同乘 $v^{-1}$，有：

$$y\equiv -\frac{r}{v} \pmod p$$

两侧同时取对数，有：
$$\text{ind}_gy\equiv \text{ind}_g(-r)-\text{ind}_gv \pmod {\varphi(p)}$$

注意到 $-r\equiv p-r \equiv pr-r \pmod p$，考虑同时取对数有：

$$\text{ind}_g(-r)\equiv \text{ind}_g(pr-r)\equiv \text{ind}_g(r\cdot (p-1)) \equiv \text{ind}_gr+\text{ind}_g(p-1) \pmod p$$

由此，我们可以将上述的式子转换为：

$$\boxed{\text{ind}_gy\equiv \text{ind}_gr+\text{ind}_g(p-1)-\text{ind}_gv \pmod {\varphi(p)}}$$

同样的，我们考虑将 $p$ 又拆成 $ (v+1)y + (r-y)$，显然又有：

$$(v+1)y + (r-y) \equiv 0 \pmod p$$

移项有：

$$(v+1)y \equiv y-r \pmod p$$

同样的，左右两侧同时乘上 $(v+1)$ 的逆元，有：

$$y \equiv \frac{y-r}{v+1} \pmod p$$

取离散对数有：

$$\boxed{\text{ind}_g y \equiv \text{ind}_g(y-r) - \text{ind}_g(v+1) \pmod{\varphi(p)}}$$

注意到只有在 $y> \sqrt p+1$ 时才会有上述的拆分，因此 $v$ 为 $\sqrt p$ 级别的，所以 $\text{ind}_g(v+1)$ 和 $\text{ind}_gv$ 都是可以在预处理之后进行查表的。

又因为 $0 \le r < y$，所以说 $\min (r,y-r) \le \dfrac{y}{2}$，因此每一次的分解都会使 $y$ 的大小缩小为原本的二分之一，故查询的时间复杂度为 $\log$ 级别。

:::info[Code]
```cpp
inline ll solve(ll y){
	if (y<=half)return H[y];
	ll v=P/y,r=P%y;
	if (r<=v-r)return (H0+solve(r)-H[v]+P-1)%(P-1);
	return (solve(y-r)-H[v+1]+P-1)%(P-1);
}
```
:::

---

现在的问题就是在于如何处理前面的预处理部分。即使现在我们只需要预处理 $\sqrt p$ 级别的离散对数，但是每一次求解仍然是 $\sqrt p$，二者乘起来就是 $p$ 级别的。理论上来说是要被卡的。

我们利用一下离散对数的一个性质：$\text{ind}_g (a \cdot b) \equiv \text{ind}_g a + \text{ind}_g b \pmod{\varphi(p)}$。如果说现在对于一个新数 $x$ 可以拆成 $a \cdot b$ 的形式，且 $a$ 和 $b$ 的离散对数都已经计算出来了，那么 $x$ 的离散对数是否也可以计算出来了呢？显然是可以的。

那么什么时候会有这种乘法的地方呢？很显然，我们可以尝试线性筛。我们在筛合数的时候，使用的是其最小的一个质数 $q$ 和另外一个因数 $b$，显然 $q$ 和 $b$ 的离散对数是已经求出来的，那么当前合数的离散对数就也是可以求出来的了。

因此我们只需要处理质数的情况即可，数量为 $\varphi(\sqrt p)\approx \dfrac{\sqrt p}{\ln \sqrt p}$。

思考一下当前 BSGS 中的块长应该取多少才能达到最优解。注意到：
$$\text{Total Cost} \approx m + \frac{\sqrt{p}}{\ln \sqrt{p}} \cdot \frac{p}{m}$$

由均值不等式得：$\text{Total Cost}_{\text{min}}\approx \dfrac{2p^{1.5}}{\ln p^{0.5}}$，其中取到此下界的条件为 $m^2 = \frac{p^{1.5}}{\ln \sqrt{p}}$，即：

$$m \approx \sqrt{\frac{p^{1.5}}{0.5 \ln p}} = \sqrt{\frac{2 p \sqrt{p}}{\ln p}}$$

故 $m$ 取 $\sqrt{\frac{2 p \sqrt{p}}{\ln p}}$ 时有最优解。

:::info[Code]
```cpp
H[1]=0,is_prime[1]=0;
half=sqrt(P)+1;
for (int i=2;i<=half;i++){
	if (is_prime[i])prime[++cnt]=i,H[i]=BSGS::bsgs(g,i,P);
	for (int j=1;j<=cnt&&i*prime[j]<=half;j++){
		is_prime[i*prime[j]]=0;
		H[i*prime[j]]=(H[i]+H[prime[j]])%(P-1);
		if (i%prime[j]==0)break;
	}
}
```
:::

---

最后还有一个需要修正的问题，我们平时写的 BSGS 所适用的情况是 $a$，$b$，$p$ 都要变的情况，而且询问保证了 $\sum \sqrt p\le 5\times 10^5$。而此处每一次这样操作的话清空哈希数组或者说打上标记，但是不论是哪一种，都非常慢（手写哈希的话都只有 $20$ 分）。因此我们要考虑如何将 BSGS 也修正一下。

我们之前的 BSGS 是将 $a^x\equiv b \pmod p$ 改写为 $a^{im-j}\equiv b \pmod p$，然后有 $a^{im}\equiv ba^j\pmod p$，然后存储右侧。

这里我们不妨这样改写：令 $x=im+j$，然后有 $a^j \equiv ba^{-im} \pmod p$，即 $a^j \equiv b(a^m)^{-i} \pmod p$，显然我们可以存储左侧，然后枚举右侧。

$a^m$ 易求，同时 $(a^m)^{-1}$ 在模 $p$ 的意义下，由费马小定理可得 $(a^m)^{-1} \equiv (a^m)^{p-2} \pmod p$。又因为 $(a^m)^{-i} = ((a^m)^{-1})^i$，所以说 $(a^m)^{-1}$ 就为 BSGS 中的 Giant-step，每一次可以利用快速幂和费马小定理计算。这样就可以处理超时的情况。

:::info[Code]
```cpp
namespace BSGS{
	ll m;
	unordered_map<ll,ll> mp;
	inline void prepare(ll a,ll p){
		m=ceil(sqrt(2*p*sqrt(p)/log(p)));
		ll t=1;
		for (int i=0;i<m;i++){
			mp[t]=i;
			t=(t*a)%p;
		}
	}
	inline ll bsgs(ll a,ll b,ll p){
		ll k=Tool::quick_pow(Tool::quick_pow(a,m,p),p-2,p),t=b;
		for (int i=0;i<=p/m;i++){
			if (mp.count(t))return i*m+mp[t];
			t=(t*k)%p;
		}
		return -1;
	}
}
```
:::

---
[【模板】基于值域预处理的快速离散对数](https://www.luogu.com.cn/problem/P11175)

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int INF=1e7+10;

int P,g,q,cnt,half;
ll H0,H[INF],prime[INF];
bool is_prime[INF];

namespace Tool{
	inline ll quick_pow(ll a,ll b,ll p){
		ll res=1;
		while (b){
			if (b&1)res=res*a%p;
			a=a*a%p;
			b>>=1;
		}
		return res;
	}
}
namespace BSGS{
	ll m;
	unordered_map<ll,ll> mp;
	inline void prepare(ll a,ll p){
		m=ceil(sqrt(2*p*sqrt(p)/log(p)));
		ll t=1;
		for (int i=0;i<m;i++){
			mp[t]=i;
			t=(t*a)%p;
		}
	}
	inline ll bsgs(ll a,ll b,ll p){
		ll k=Tool::quick_pow(Tool::quick_pow(a,m,p),p-2,p),t=b;
		for (int i=0;i<=p/m;i++){
			if (mp.count(t))return i*m+mp[t];
			t=(t*k)%p;
		}
		return -1;
	}
	inline ll solve(ll y){
		if (y<=half)return H[y];
		ll v=P/y,r=P%y;
		if (r<=v-r)return (H0+solve(r)-H[v]+P-1)%(P-1);
		return (solve(y-r)-H[v+1]+P-1)%(P-1);
	}
}
namespace yixing{
	inline void Main(){
		cin>>P>>g;
		BSGS::prepare(g,P);
		H0=BSGS::bsgs(g,P-1,P);
		memset(is_prime,1,sizeof(is_prime));
		H[1]=0,is_prime[1]=0;
		half=sqrt(P)+1;
		for (int i=2;i<=half;i++){
			if (is_prime[i])prime[++cnt]=i,H[i]=BSGS::bsgs(g,i,P);
			for (int j=1;j<=cnt&&i*prime[j]<=half;j++){
				is_prime[i*prime[j]]=0;
				H[i*prime[j]]=(H[i]+H[prime[j]])%(P-1);
				if (i%prime[j]==0)break;
			}
		}
		cin>>q;
		while (q--){
			ll y;cin>>y;
			cout<<BSGS::solve(y)<<"\n";
		}
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	yixing::Main();
	return 0;
}
```

题外话：关于这道题中的 $m$ 取 $\sqrt{\frac{p \sqrt{p}}{\ln p}}$ 无论是在时间上还是空间上都更加优秀的这件事。我非常怀疑我算错了，但是似乎没有，不排除是在 $\sqrt p$ 级别，质数密度公式不够准确的缘故。
