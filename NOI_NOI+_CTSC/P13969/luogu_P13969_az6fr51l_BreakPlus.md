考虑这个过程相当于：倒序对每个 $i>n-k$，向前找一个 $fa_i$ 然后覆盖过去。最后只剩下前 $n-k$ 个数。在这 $n-k$ 个数中，只可能是一段后缀被覆盖。

令后缀中有 $m$ 个被覆盖。注意到这 $m$ 个覆盖过来的数是独立的，恰有 $\frac{1}{m!}$ 的概率保持有序。那么我们就可以忽略有序的这个条件。

-----

现在可以看成一个树计数：一共有 $m$ 个根，要让后面的 $k$ 个找一个 $fa_i$，连成一个森林。

但是有可能有 $fa_i=i$，所以我们加一个虚根表示所有 $fa_i=i$ 的节点要连过来，变成了 $m+1$ 个根。

这 $m+1$ 个根中，不允许其中的 $m$ 个根不挂点（虚根允许不挂）。

令 $f(x)$ 表示 $x$ 个根，允许有根不挂点的方案数，这个直接就等于 $\frac{(x+k-1)!}{(x-1)!}$。令 $g(x)$ 表示不允许有根不挂点的方案数，不难发现 $g$ 是 $f$ 二项式反演后的结果。

对于任意一个 $m$，对答案的贡献是 $\frac{g(m)+g(m+1)}{m!}$（枚举虚根下面挂不挂点）。

----


现在考虑计算 $\sum \frac{g(m)}{m!}$。

先写出 $g(m) = \sum_i (-1)^{m-i} \frac{(i+k-1)!}{(i-1)!} \binom{m}{i}$（二项式反演）。

带入之后交换求和顺序（先枚举 $i$，再枚举 $m$）就可以做了。需要预处理一个形如 $h(x) = \sum_{i \le x} (-1)^i \dfrac{1}{i!}$ 的东西。

计算 $\sum \frac{g(m+1)}{m!}$ 类似，是容易的，具体不在赘述。

----

时间复杂度线性。

```cpp
const int N = 2000000;
int fac[N+5],inv[N+5];
void math_init(){
	fac[0]=inv[0]=1;
	for(int i=1;i<=N;i++) fac[i]=1ll*fac[i-1]*i%mod;
	inv[N]=qpow(fac[N],mod-2);
	for(int i=N-1;i>=1;i--) inv[i]=1ll*inv[i+1]*(i+1)%mod;
}
inline int binom(int x,int y){
	if(x<0 || y<0 || x<y) return 0;
	return 1ll*fac[x]*inv[y]%mod*inv[x-y]%mod;
}
inline int perm(int x,int y){
	if(x<0 || y<0 || x<y) return 0;
	return 1ll*fac[x]*inv[x-y]%mod;
}

ll n,k,f[500005],g[500005],qz[500005],qz2[500005];
void procedure(){
	n=read(),k=read();
	if(k==n){ printf("%lld\n", fac[n]); return; }
	else if(k==0) { puts("1"); return; }
	for(ll i=1;i<=n-k+1;i++){
		f[i]=1ll*fac[i+k-1]*inv[i-1]%mod;
	}
	ll ans=0, M=n-k+1;
	qz[0]=1; qz2[0]=0;
	for(ll i=1;i<=M;i++) {
		if(i&1){
			addmod(qz[i]=qz[i-1]+mod-inv[i]);
			addmod(qz2[i]=qz2[i-1]+mod-inv[i-1]);
		}
		else{
			addmod(qz[i]=qz[i-1]+inv[i]);
			addmod(qz2[i]=qz2[i-1]+inv[i-1]);
		}
	}
	for(ll j=1;j<M;j++){
		ans=(ans+qz[M-1-j]*binom(j+k-1,k)%mod*inv[j])%mod;
	}
	for(ll j=1;j<=M;j++){
		ans=(ans+(qz2[M-j]+j*qz[M-j])%mod*binom(j+k-1,k)%mod*inv[j])%mod;
	}
	printf("%lld\n",1ll*ans*fac[k]%mod);
}
int main(){
	#ifdef LOCAL
		assert(freopen("input.txt","r",stdin));
		assert(freopen("output.txt","w",stdout));
	#endif
	ll T=read();
	math_init();
	// NTT::init();
	while(T--) procedure();
	return 0;
}
```
