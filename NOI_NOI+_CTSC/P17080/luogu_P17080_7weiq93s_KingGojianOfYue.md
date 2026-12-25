题目的人话是 $f_0=a,f_1=b,f_i=qf_{i-2}+pf_{i-1}$，求 $pq\sum_{0\le i,j,i+j\le n}f_if_j$。

假设我们没有大脑，无法推任何式子。

设数列 $s$ 每一项 $s_n=pq\sum_{0\le i,j,i+j\le n}f_if_j$，我们发现该数列的特征根数量不超过 $5$，直接套 BM 板子或高消算线性递推系数，Bostan-mori 或 Kitamasa 算第 $n$ 项即可，复杂度是 $O(Tk^2\log n)$ 或 $O(T(k^3+k^2\log n))(k=5)$ 的，需要卡常。

不知道为什么我的板子在数据较小时会出现问题，赛时又换了一份发现 T 了，所以我在原来的板子中数据较小时直接使的暴力。

主要代码：

```cpp
inline void solve(){
	n=10;
	cin>>a>>b>>p>>q>>m;p%=mod,q%=mod,f[0]=a%mod,f[1]=b%mod;
	if(m<=100){
		for(int i=2;i<=m;++i)f[i]=(q*f[i-2]+p*f[i-1])%mod;s[0]=f[0];
		for(int i=1;i<=m;++i)s[i]=(s[i-1]+f[i])%mod;
		ll ans=0;for(int i=0;i<=m;++i)ans=(ans+f[i]*s[m-i])%mod;
		cout<<ans*p%mod*q%mod<<'\n';return;
	}for(int i=2;i<n;++i)f[i]=(q*f[i-2]+p*f[i-1])%mod;s[0]=f[0];
	for(int i=1;i<n;++i)s[i]=(s[i-1]+f[i])%mod;
	for(int i=1;i<=n;++i)h[i]=0;
	for(int i=0;i<=n;++i)for(int j=0;i+j<=n;++j)h[i+j+1]=(h[i+j+1]+f[i]*s[j])%mod;
	vector<ll>ans;BM(h,n,ans);
	cout<<calc(m,ans,h)*p%mod*q%mod<<'\n';
}
```
