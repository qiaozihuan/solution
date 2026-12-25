## 题意

给出 $n$ 和 $d$，记 $v_i$ 表示 $d|i^k$ 的最小的 $k$（如果不存在则为 $0$），求 $\sum\limits_{i=1}^ni^{v_i+1}$。

$d\le 10^8,n<2^{63}$。

## 做法

首先考虑那些非 $0$ 的 $v_i$，也就是说将 $d$ 质因数分解为 $p_1^{a_1}p_2^{a_2}\dots p_x^{a_x}$ 之后，将那些 $i$ 分解成 $p_1^{b_1}p_2^{b_2}\dots p_x^{b_x}$，就要有 $b_jv_i\ge a_j$，而因为 $a_j$ 和 $b_j$ 都不超过 $63$，所以 $v_i$ 最多也只有 $63$。

于是考虑枚举 $v_i=k$，求此时所有的 $i^{k+1}$ 之和。

也就是 $\sum\limits_{i=1}^n[d|i^k][d\nmid i^{k-1}]i^{k+1}$。

这个显然可以先算出 $d|i^k$ 的，再减去 $d|i^{k-1}$ 的。于是我们先考虑前者。

继续考虑上面的质因数分解，这个时候就有 $b_jk\ge a_j$，即 $b_j\ge \lceil\dfrac{a_j}k\rceil$。

每一部分的指数都至少要为某一个值，等价于这个数是 $q=p_1^{a_1/k}p_2^{a_2/k}\dots p_x^{a_x/k}$ 的倍数。

那现在我们要求的就是 $\sum\limits_{i=1}^{\lceil\frac nq\rceil}(qi)^{k+1}=q^{k+1}\sum\limits_{i=1}^{\lceil\frac nq\rceil}i^{k+1}$。

这是一个自然数幂求和的形式，可以参考 [CF622F](https://www.luogu.com.cn/problem/CF622F)。也有一些 $O(k^2)$ 的递推，但是我的代码似乎常数比较大，只有 $O(k)$ 的能过去。

最后还剩下一些 $v_i=0$ 的 $i$ 之和，这个可以先求出 $\sum\limits_{i=1}^n i$，再减掉所有 $v_i>0$ 的和。后者的计算方法跟前面类似，只不过 $q$ 那里的 $k$ 要取到 $63$，而求和式子里的 $k$ 要为 $0$。

## 代码

```cpp
ll n,d,qian[65],hou[65],fc[65];
vector<pli>p;
ll S(ll n,int k){// 计算 1^k+2^k+...+n^k
	if(!n)return 0;
	vector<pair<ll,ll>>tmp;
	ll s=0;
	for(int i=1;i<=k+2;i++)tmp.push_back({i,(s+=qpow(i,k))%=mod});
	if(n<=k+2)return tmp[n-1].se;
	ll ans=0;
	qian[0]=hou[k+3]=1;
	for(int i=1;i<=k+2;i++)qian[i]=(n-i)%mod*qian[i-1]%mod;
	for(int i=k+2;i;i--)hou[i]=(n-i)%mod*hou[i+1]%mod;
	for(int i=1;i<=k+2;i++){
		ans=(ans+(tmp[i-1].se*(qian[i-1]*hou[i+1]%mod)%mod)*
		((((k+2-i)&1?mod-1:1ll)*fc[i-1]%mod)*fc[k+2-i]%mod)%mod)%mod;
	}
	return ans;
}
inline ll calc(ll q,int k){return qpow(q,k+1)*S(n/q,k+1)%mod;}
ll gq(int k){// 求 q
	ll q=1;
	for(auto i:p)q=q*qpow(i.fi,(i.se-1)/k+1)%mod;
	return q;
}

void __INIT__(){ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
fc[0]=1;// 预处理
for(int i=1;i<=62;i++)fc[i]=qpow(i,mod-2)*fc[i-1]%mod;
}
void __SOLVE__(int _case){
	cin>>n>>d;
	p.clear();
	for(ll i=2;i*i<=d;i++)if(d%i==0){
		int cnt=0;
		while(d%i==0)d/=i,++cnt;
		p.push_back({i,cnt});
	}
	if(d>1)p.push_back({d,1});// 质因数分解
	ll ans=0;
	for(int k=1;k<=60;k++){
		ans+=calc(gq(k),k);
		if(k>1)ans+=mod-calc(gq(k-1),k);
		ans%=mod;
	}
	ans=(ans+n%mod*((n+1)%mod)%mod*(mod+1>>1)%mod+mod-calc(gq(60),0))%mod;// v_i=0
	cout<<ans<<"\n";
}
```
