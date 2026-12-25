首先去掉 $x=y=1$ 的情况，贡献为 $C$。

$$C+\sum_{x=2}^A\sum_{y=2}^B\sum_{z=1}^C[y^x=x^z]$$

考虑 $g=\gcd(x,y)$，因为各个质因数在 $x$ 中出现次数之比和在 $y$ 中出现次数之比是一样的，所以可以设 $x=g^i,y=g^j,\gcd(i,j)=1$。

$$C+\sum_{i=1}^{\log_2\!A}\sum_{j=1}^{\log_2\!B}[\gcd(i,j)=1]\!\!\!\!\!\!\!\!\sum_{g=2}^{\min(\sqrt[i]A,\!\sqrt[j]B)}\!\!\!\sum_{z=1}^C[(g^j)^{(g^i)})=(g^i)^z]$$

去掉底数 $g$：

$$C+\sum_{i=1}^{\log_2\!A}\sum_{j=1}^{\log_2\!B}[\gcd(i,j)=1]\!\!\!\!\!\!\!\!\sum_{g=2}^{\min(\sqrt[i]A,\!\sqrt[j]B)}\!\!\!\sum_{z=1}^C[j(g^i)=iz]$$

根据 $\gcd(i,j)=1$，有 $i|g^i$。

$$C+\sum_{i=1}^{\log_2\!A}\sum_{j=1}^{\log_2\!B}[\gcd(i,j)=1]\!\!\!\!\!\!\!\!\sum_{g=2}^{\min(\sqrt[i]A,\!\sqrt[j]B)}\!\!\!\!\!\!\![i|g^i]\sum_{z=1}^C[j\dfrac{g^i}i=z]$$

$z$ 的枚举是没有必要的：

$$C+\sum_{i=1}^{\log_2\!A}\sum_{j=1}^{\log_2\!B}[\gcd(i,j)=1]\!\!\!\!\!\!\!\!\sum_{g=2}^{\min(\sqrt[i]A,\!\sqrt[j]B)}\!\!\!\!\!\!\![i|g^i][j\dfrac{g^i}i\le C]$$

于是得到 $g$ 的另一个范围：$j\dfrac{g^i}i\le C\Longrightarrow g^i\le Ci/j\Longrightarrow g\le\sqrt[i]{Ci/j}$。

$$C+\sum_{i=1}^{\log_2\!A}\sum_{j=1}^{\log_2\!B}[\gcd(i,j)=1]\!\!\!\!\!\!\!\!\!\!\sum_{g=2}^{\min(\sqrt[i]A,\!\sqrt[j]B,\sqrt[i]{Ci/j})}\!\!\!\![i|g^i]$$

然后 $[i|g^i]$ 是有长度为 $i$ 的周期的，所以预处理然后前缀和即可 $O(1)$ 查询。

对于求出 $\sqrt[k]x$ 的精确值，有两种方法：
- 预处理 $i^k$ 数组，在上面二分
- 直接用 `f=pow(x,1.0/k)`，然后不断判断，若 $f^k<x,f\gets f-1$；若 $(f+1)^k\le x,f\gets f+1$。

复杂度看上去是 $O(q\log^3 V)$ 的，但其他题解说是 2log，总之能过。
```cpp
#include <bits/stdc++.h>
#define ll long long
#define F(i,l,r) for(ll i=l;i<=r;i++)
using namespace std;const ll _=1e9+7;
ll rd(){ll x=0;char c=getchar();while(!isdigit(c))c=getchar();
	while(isdigit(c))x=x*10+c-'0',c=getchar();return x;}
ll po(ll x,ll k){ll s=1;F(i,1,k)s*=x;return s;}
ll _po[45][385],p3[65],en[35];
ll sq(ll x,ll k){
	if(k==1)return x;
	if(!(x>>k))return 1;if(x<p3[k])return 2;if(!(x>>k>>k))return 3;
	if(k<7){
		ll w=pow(x,1.0/k);
		while(po(w,k)>x)w--;while(po(w+1,k)<=x)w++;
		return w;
	}
	ll l=4,r=en[k],w=l;
	while(l<=r){
		ll mid=l+r>>1;
		if(x>=_po[k][mid])w=mid,l=mid+1;else r=mid-1;
	}return w; 
}
ll s[70][70],bq[70];bool ok[70][70];
int main(){ll t=rd();
	p3[0]=1;F(i,1,60)p3[i]=min(_*_,p3[i-1]*3);
	F(i,1,65){
		ll x=i,y=1;
		F(j,2,x)if(x%j==0){y*=j;while(x%j==0)x/=j;}
		F(j,1,i)s[i][j]=s[i][j-1]+(j%y==0);
	}
	F(i,1,380){
		_po[5][i]=i*i*i*i*i;
		F(j,6,32){
			_po[j][i]=_po[j-1][i]*i,en[j]=i;
			if(_*_/_po[j][i]<i)break;
		}
	}F(i,1,60)F(j,1,60)ok[i][j]=(__gcd(i,j)==1);
	while(t--){
		ll a=rd(),b=rd(),w=rd();__int128 c=w;
		F(i,1,60)if(b>>i)bq[i]=sq(b,i);
		F(i,1,60){
			if(a<(1ll<<i))break;
			ll x=sq(a,i);
			F(j,1,60)if(ok[i][j]){
				if(b<(1ll<<j)||c*i/j<(1ll<<i))break;
				ll y=min(x,bq[j]);
				if(c*i/j<a)y=min(y,sq(c*i/j,i));
				w=(w+s[i][y%i]+y/i*s[i][i]-(i==1))%_;
			}
		}printf("%lld\n",w%_);
	}return 0;
}
```
