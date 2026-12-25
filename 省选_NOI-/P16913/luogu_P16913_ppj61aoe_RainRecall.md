以下记 $n=|N|$。

发现答案最大只有 $n$，考虑能不能暴力枚举答案。但是大整数的整除性并不好判断，这个怎么办？于是我们挖掘一下这个全 $1$ 数的性质。假如我们枚举答案是 $R(i)$，那么由于 $10^i\equiv 1 \pmod {R(i)}$，我们可以将 $N$ 从低到高每 $i$ 位分成一段，将每段的 $i$ 位数加起来，检验加和是否是 $R(i)$ 的倍数即可。

但是这样有什么意义？我们发现虽然整除性难以判断，但是判断是否相等只需要哈希就可以轻松解决。而我们刚才操作的总和，如果是 $R(i)$ 的倍数，最多也不会超过 $9\lceil{\frac{n}i}\rceil$ 倍（每一段最多也不会超过 $9R(i)$），于是我们可以暴力枚举是多少倍然后判断。此外，刚才的算每一段加和的过程也可以很容易地预处理哈希做到 $O(\frac{n}i)$。于是我们做到了 $O(\sum \frac{n}i =n\log n)$。

:::success[代码（乘 $9$ 以后按全 $9$ 数做的）]

```cpp
#include<bits/stdc++.h>
#define N 100005
#define int long long
using namespace std;
const int base=10,mod=1e9+9;
int T,n,b[N],f[N],a[N],r[N];
string s;
int query(int l,int r){
	return (f[r]-f[l-1]*b[r-l+1]%mod+mod)%mod;
}
signed main(){
	b[0]=1;
	for(int i=1;i<N;++i)b[i]=b[i-1]*base%mod;
	r[1]=9;
	for(int i=2;i<N;++i)r[i]=(r[i-1]*10+9)%mod;
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>T;
	while(T--){
		cin>>s;n=s.size();
		reverse(s.begin(),s.end());
		s=" "+s;
		for(int i=1;i<=n;++i)a[i]=s[i]-'0',a[i]*=9;
		a[n+1]=0; 
		for(int i=1;i<=n;++i){
			a[i+1]+=a[i]/10;a[i]%=10;
		}
		if(a[n+1])++n;
		for(int i=1;i<=n;++i)f[i]=(f[i-1]*base+a[n-i+1])%mod;
	//	cout<<"qwq\n"; 
	//	for(int i=1;i<=n;++i)cout<<a[i]<<" ";cout<<'\n'; 
		for(int i=n;i>=1;--i){
			int s=0;
			for(int j=n;j>=1;j-=i)s=(s+query(max(1ll,j-i+1),j))%mod;
		//	cout<<i<<" "<<s<<'\n'; 
			int f=0;
			for(int j=1;j<=n/i+1;++j){
				if(s==r[i]*j%mod){
					f=1;break;
				}
			}
			if(f){
				cout<<i<<'\n';break;
			}
		}
	}
	return 0;
}

```
