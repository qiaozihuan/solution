[P9165](https://www.luogu.com.cn/problem/P9165)

### 思路

限制 $len\le 750$。

如果用 $x$ 位传一个数，即在 $[i\times x,(i+1)\times x)$ 位全填 $val$。可以认为被随机打乱的数两两都不会相同，那只要一个数出现 $\ge 2$ 次就认为想传输的 $val$ 是该数。错误仅当有 $\ge x-1$ 位被打乱，错误率为 $\frac{x+1}{2^x}$。

如果直接传原数组，每个数能分到 $7$ 位。要做对 $100T=10^6$ 次，无法通过。

应当多传一些数，并且只知道其中一些的位置和数值就能求出所有 $a_i$。考虑多项式 $f(x)=\sum_{i=0}^{99} a_ix^i$，可以算出 $150$ 个点值，只要能正确传输 $100$ 个过去就可以拉格朗日插值了。$O(n^2)$ 对 $\prod (x-x_j)$  做可撤销背包即可求出系数。

每个数能分到 $5$ 位，错误率 $\frac{6}{32}$。$150$ 个数中至少 $100$ 个数对的概率为 $0.9999931419$，$T=10000$ 轮都不错的概率为 $0.9337172049$。

### code

```cpp
vector<int> Encode(vector<int> a){
	vector<int> ans(750);
	for(int i=0;i<150;i++){
		ll v=0;for(int j=99;~j;j--)v=(v*(i+1)+a[j])%mod;
		for(int j=0;j<5;j++)ans[i*5+j]=v;
	}
	return ans;
}
inline ll ksm(ll a,int b=mod-2){
	a=(a%mod+mod)%mod;
	ll ans=1;
	while(b){
		if(b&1)ans=ans*a%mod;
		a=a*a%mod;
		b>>=1;
	}
	return ans;
}
vector<int> Decode(vector<int> a){
	vector<ll> ans(100),f(101),ni(151);
	vector<pii> p;
	for(int i=0;i<150;i++){
		int v=-1;
		for(int j=0;j<5;j++){
			for(int k=j+1;k<5;k++)if(a[i*5+j]==a[i*5+k])v=a[i*5+j];
		}
		if(v>=0)p.pb({i+1,v});
	}
	p.resize(100);
	f[0]=1;
	for(int i=0;i<100;i++){
		for(int j=i+1;j;j--)f[j]=(f[j-1]+f[j]*(mod-p[i].fi))%mod;
		f[0]=f[0]*(mod-p[i].fi)%mod;
	}
	ni[0]=ni[1]=1;for(int i=2;i<=150;i++)ni[i]=ni[mod%i]*(mod-mod/i)%mod;
	for(int i=0;i<100;i++){
		ll val=p[i].se;
		for(int j=0;j<i;j++)val=val*ni[p[i].fi-p[j].fi]%mod;
		for(int j=i+1;j<100;j++)val=val*(mod-ni[p[j].fi-p[i].fi])%mod;
		f[0]=f[0]*(mod-ni[p[i].fi])%mod;
		for(int j=1;j<=100;j++)f[j]=(f[j]+mod-f[j-1])*(mod-ni[p[i].fi])%mod;
		for(int j=0;j<100;j++)(ans[j]+=val*f[j])%=mod;
		for(int j=100;j;j--)f[j]=(f[j-1]+f[j]*(mod-p[i].fi))%mod;
		f[0]=f[0]*(mod-p[i].fi)%mod;
	}
	vector<int> res(100);
	for(int i=0;i<100;i++)res[i]=ans[i];
	return res;
}
```
