假设选出的方案序列为 $b$，长度为 $m$。很容易观察到一个性质：当且仅当 $\gcd\{\gcd\limits_{i=1}^m\{b_i\},p\}\mid w$ 时，序列 $b$ 是符合条件的。

那么，我们就把问题转换为了：求 $a$ 的子序列 $b$ 的个数，其中 $\gcd\{\gcd\limits_{i=1}^m\{b_i\},p\}\mid w$。

注意到 $\gcd\{\gcd\limits_{i=1}^m\{b_i\},p\}=\gcd\{\gcd\limits_{i=1}^m\{b_i,p\}\}$，那么问题又转化为了：求 $a$ 的子序列 $b$ 的个数，其中 $\gcd\{\gcd\{\gcd\limits_{i=1}^m\{b_i,p\}\}\mid w$。

又注意到 $\gcd\{\gcd\limits_{i=1}^m\{b_i,p\}\}$ 一定是 $p$ 的因子，那么 $\gcd\{\gcd\{\gcd\limits_{i=1}^m\{b_i,p\}\}\mid w$ 又可以等价于 $\gcd\{\gcd\{\gcd\limits_{i=1}^m\{b_i,p\}\}\mid \gcd\{w,p\}$。

所以最终问题就是：那么，我们就把问题转换为了：求 $a$ 的子序列 $b$ 的个数，其中 $\gcd\{\gcd\{\gcd\limits_{i=1}^m\{b_i,p\}\}\mid \gcd\{w,p\}$。

我们先把 $a$ 预处理成 $\gcd\{a_i,p\}$，然后剩下的就是一个背包了。设 $p$ 的因子个数为 $k$，则复杂度为 $O(nk)$。

但显然，$n\le10^6$，肯定会炸。

考虑优化。我们发现 $a$ 中**至多**有 $k$ 个不同的元素，我们对每一种不同的元素赋一个权值 $c_i$，然后去重。在背包转移时只需要乘上 $c_i$ 就行。

$c_i$ 又是多少呢？设 $i$ 在原数组的个数为 $k$，那么不难发现，转移的时候至少要取一个 $i$，总的方案数就是 $2^k-1$。

对了，由于 $p\le10^9$，因数比较大，所以需要离散化。这里我直接用了 `map`。

最终复杂度：$O(m^2\log m)$。($\log$ 是因为 `map`)

Code：
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int maxn=1e6+5;
const ll mod=1e9+7;
int n,Q;ll a[maxn],p;
map<ll,int>mp;int m;
ll f[maxn],g[maxn],o[maxn];
inline void init(){//先预处理 p 的所有因数，然后离散化
	for(ll i=1;i*i<=p;++i){
		if(p%i==0){
			o[++m]=i;
			if(i*i!=p) o[++m]=p/i;
		}
	}
	sort(o+1,o+1+m);
	for(int i=1;i<=m;++i){
		mp[o[i]]=i;
	}
}
ll c[maxn],pow2[maxn];
signed main(){
	scanf("%d%d%lld",&n,&Q,&p);
	pow2[0]=1;
	for(int i=1;i<=n;++i){
		pow2[i]=pow2[i-1]*2%mod;//预处理 2 的 k 次方
	}
	for(int i=1;i<=n;++i){
		scanf("%lld",&a[i]);
		a[i]=__gcd(a[i],p);
	}
	init();
	sort(a+1,a+1+n);
	for(int i=1;i<=n;++i){
		++c[mp[a[i]]];//计算 c
	}
	int Nahida=unique(a+1,a+1+n)-a-1;//去重
	n=Nahida;
	f[m]=1;
	for(int i=1;i<=n;++i){//背包，f[i] 表示 gcd 为 o[i] 时的方案数（这里因为更新时会影响到一些数组的值，所以开了两个数组进行滚动赋值）
		for(int j=1;j<=m;++j){
			g[j]=f[j];
		}
		for(int j=1;j<=m;++j){
			int u=__gcd(o[j],a[i]);//更新
			g[mp[u]]=((g[mp[u]]+f[j]*(pow2[c[mp[a[i]]]]-1))%mod)%mod;
		}
		for(int j=1;j<=m;++j){
			f[j]=g[j];
		}
	}
	memset(f,0,sizeof(f));
	for(int i=1;i<=m;++i){//计算最终的 f（比如说问 6 的方案数，其中 1,2,3,6 都是 6 的因子，所以这里要加上这些因子）
		for(int j=1;j<=i;++j){
			if(o[i]%o[j]==0){
				f[i]=(f[i]+g[j])%mod;
			}
		}
	}
	for(ll x;Q;--Q){//直接输出
		scanf("%lld",&x);
		printf("%lld\n",f[mp[__gcd(x,p)]]);
	}
	return 0;
}
```

---
考前写题解，祝所有人 CSP-S2024 rp++。
