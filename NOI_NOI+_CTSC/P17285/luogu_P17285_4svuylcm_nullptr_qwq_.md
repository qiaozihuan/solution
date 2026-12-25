一堆式子真是闹麻了。组合意义保平安。

考虑枚举最终取到 $1$ 的集合为 $S$，满足 $|S|=k$。用一个类似 xor-FWT 的手法处理 $S$ 中必须都是奇数的限制，有 $\prod[a_i\bmod 2=[i\in S]]=\prod_{i=1}^n\frac{1+(-1)^{a_i+[i\in S]}}{2}$，其中 $a_i$ 为 $i$ 的出现次数。

显然 $S$ 之间都是等价的，不妨认为就是 $1\sim k$。再枚举集合 $T$ 表示恰好 $T$ 中的取到了后面 $(-1)^x$ 的贡献。则答案为 $\frac{\binom{n}{k}}{2^n}\sum_{T\subseteq U}(-1)^{|T\cap\{1,2,\cdots,k\}|}(n-2|T|)^m$。$(n-2|T|)$ 是因为第 $i$ 步选在 $T$ 的有 $-1$ 贡献否则有 $+1$ 贡献，两者合起来就是 $n-2|T|$。对相同的 $|T|$ 放在一起考虑，最终求所有的 $i^m$ 是可以直接对 $1\sim n$ 线性筛的（只对质数求 $p^m$）。

此时需要算 $f_t=\sum_{T\subseteq U}[|T|=t](-1)^{|T\cap\{1,2,\cdots,k\}|}$。也即 $f_t=[x^t](1-x)^k(1+x)^{n-k}$，直接计算是 $O(n^2)$ 的。注意到 $f$ 是可以直接通过组合意义递推的，具体地可以认为是取 $t$ 个 $1\sim n$ 中不同的物品，权值是 $-1$ 的 $1\sim k$ 中的个数次方。类似于递推取固定不同的数异或和为 $0$，此处考虑对**互不相同**的物品进行容斥，可以得到递推式：$f_i=\frac{(n-2k)f_{i-1}-(n-i+2)f_{i-2}}{i}$。任取最后一步减掉最后一步有重复，除以 $i$ 是因为无序。

时间复杂度 $O(n)$。

放一个没卡空间的代码：

``` cpp
int n,m,k,ifac[maxn],fac[maxn],inv[maxn];
void init(int N){
	fac[0]=ifac[0]=1;
	F(i,1,N)fac[i]=1ull*fac[i-1]*i%mod;
	ifac[N]=qpow(fac[N],mod-2);
	dF(i,N-1,1)ifac[i]=1ull*(i+1)*ifac[i+1]%mod;
	F(i,1,N)inv[i]=1ull*ifac[i]*fac[i-1]%mod;
}
int C(int n,int m){
	if(n<m||n<0||m<0)return 0;
	return 1ull*fac[n]*ifac[n-m]%mod*ifac[m]%mod;
}
int dp[maxn],pw[maxn];
bool vis[maxn];
void solve(){
	cin>>n>>m>>k;
	if(k>m||(m&1)!=(k&1)||k>n)return cout<<0<<'\n',void();
	if(!m)return cout<<1<<'\n',void();
	init(max({n,m,k}));
	if(k==m){
		int ans=C(n,m);
		F(i,1,m)ans=1ull*ans*i%mod;
		cout<<ans<<'\n';
		return;
	}
	pw[1]=1;
	vector<int>pr;
	F(i,2,n){
		if(!vis[i])pr.push_back(i),pw[i]=qpow(i,m);
		for(int&j:pr){
			if(i*j>n)break;
			vis[i*j]=1,pw[i*j]=1ull*pw[i]*pw[j]%mod;
			if(i%j==0)break;
		}
	}
	const int T=sub(n,k<<1);
	dp[0]=1,dp[1]=T;
	F(i,2,n)dp[i]=1ull*inv[i]*sub(1ull*T*dp[i-1]%mod,1ull*(n-i+2)*dp[i-2]%mod)%mod;
	int ans=0;
	auto qry=[&](int x){
		if(x>=0)return pw[x];
		return m&1?mod-pw[-x]:pw[-x];
	};
	F(i,0,n)inc(ans,1ull*dp[i]*qry(n-(i<<1))%mod);
	ans=1ull*ans*C(n,k)%mod*qpow(qpow(2,n),mod-2)%mod;
	cout<<ans<<'\n';
}
```
