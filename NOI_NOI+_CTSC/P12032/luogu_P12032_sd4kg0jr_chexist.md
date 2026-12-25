观察性质可以发现，序列合法的充要条件是 $a_i\ge\max_{j=1}^ia_j-1$，证明不难，可通过字典序不能变来证明。那么合法序列一定形如许多连续段拼起来，段首为该段最大值，段内可以取最大值或最大值 $+1$。

所以可以设 $f_{i,j}$ 表示考虑了前 $i$ 位，最大值为 $j$ 的方案数，转移不难，时间复杂度 $O(nV)$。

不难想到可以只在关键点转移，设 $f_{i,0/1}$ 表示考虑了前 $i$ 个限制，最大值为 $v_i+0/1$ 的方案数。

令 $m=c_i-c_{i-1}-1$，设 $x$ 表示最大值变大了多少，我们可以得到以下两种转移：

- $c_i$ 成为新一段的起点：

$$
f_{i,0}\leftarrow f_{i-1,0/1}\sum_{j=1}^{\min(m+1,x)}\binom{m}{j-1}\binom{x-1}{j-1}2^{m-j+1}
$$

- $c_i$ 不成为新一段的起点（注意特判 $x=0$，这种情况中间没有新的段）：

$$
f_{i,0/1}\leftarrow f_{i-1,0/1}\sum_{j=1}^{\min(m,x)}\binom{m}{j}\binom{x-1}{j-1}2^{m-j}
$$

上面两个转移中 $j$ 的含义都是中间有几个新的段。但是注意到 $x$ 会很大，组合数不能预处理，但是可以暴力乘。

:::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=5e6+3,P=1e9+7;
int n,m,q,c0,c1,v0,v1;
ll f0,f1,p[N],fac[N],inv[N];
inline ll C(int n,int m){return fac[n]*inv[m]%P*inv[n-m]%P;}
ll gt0(int x){
	if(x<=0)return 0;
	ll s=0,t=1;
	for(int j=1;j<=min(m+1,x);j++)(s+=C(m,j-1)*t%P*inv[j-1]%P*p[m-j+1])%=P,t=t*(x-j)%P;
	return s;
}
ll gt1(int x){
	if(x<0)return 0;
	if(!x)return p[m];
	ll s=0,t=1;
	for(int j=1;j<=min(m,x);j++)(s+=C(m,j)*t%P*inv[j-1]%P*p[m-j])%=P,t=t*(x-j)%P;
	return s;
}
int main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>n>>q>>c0>>v0;
	f0=p[0]=fac[0]=fac[1]=inv[0]=inv[1]=1,p[1]=2;
	for(int i=2;i<=n;i++)p[i]=p[i-1]*2%P,fac[i]=fac[i-1]*i%P,inv[i]=(P-P/i)*inv[P%i]%P;
	for(int i=2;i<=n;i++)inv[i]=inv[i-1]*inv[i]%P;
	for(int i=2;i<=q;i++){
		cin>>c1>>v1;
		m=c1-c0-1;
		ll g0=(f0*(gt0(v1-v0)+gt1(v1-v0))+f1*(gt0(v1-v0-1)+gt1(v1-v0-1)))%P;
		ll g1=(f0*gt1(v1-v0+1)+f1*gt1(v1-v0))%P;
		f0=g0,f1=g1,c0=c1,v0=v1;
	}
	cout<<(f0+f1)%P;
}
```
:::
