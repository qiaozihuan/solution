## 题意简述
给定一个 $n \times m$ 的 $0/1$ 矩阵，初始全为 $0$。

进行恰好 $k$ 次操作，每次操作选定一个坐标 $(x,y)$ 并将第 $x$ 行与第 $y$ 列的所有元素翻转（$0$ 变 $1$，$1$ 变 $0$），位置 $(x,y)$ 翻转两次（值保持不变）。

求经过 $k$ 次操作后，最终可能得到的**不同矩阵**的数量。答案对 $998244353$ 取模。

## Sol
  我们注意到行与列相互独立，所以我们可以按照行和列来计数。如果我们选了 $i$ 行和 $j$ 列，那方案数为：
$$ C_{n}^i\times C_{m}^j$$
但是我们注意到这样算下来有重复的，所以我们需要去重。我们先搞清楚什么情况是重复的。我们注意到以下两个矩阵相等，但是操作不同：
|行/列（0 表示选了 1 表示没选）|0  |0  |
|:--------:|:-:|:-:|
|0         |0  |0  |
|0         |0  |0  |


|行/列（0 表示选了 1 表示没选）|1 |1  |
|:--------:|:-:|:-:|
|1         |0  |0  |
|1        |0  |0  |

我们就可以得出结论：若 $n-i，m-j\le k$ 并且 $n-i，m-j \equiv k \pmod{2}$。我们注意到结果是二层求和，所以用乘法结合律拆开算就行了。总时间复杂度 $O(n)$。
## AC Code
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=2e5+10;
const ll mod=998244353;
int t,n,m,k;
ll fac[N],inv[N];
ll qpow(ll a,ll b){
	ll pro=1;
	while(b){
		if(b&1){
			pro=pro*a%mod;
		}
		a=a*a%mod;
		b>>=1;
	}
	return pro;
}
void init(int n){
	fac[0]=1;
	for(int i=1;i<=n;++i){
		fac[i]=fac[i-1]*i%mod;
	}
	inv[n]=qpow(fac[n],mod-2);
	for(int i=n-1;i>=0;--i){
		inv[i]=inv[i+1]*(i+1)%mod;
	}
}
ll C(int n,int m){
	return fac[n]*inv[m]%mod*inv[n-m]%mod;
}
int main(){
	init(200000);
	scanf("%d",&t);
	while(t--){
		scanf("%d%d%d",&n,&m,&k);
		ll res1=0,res2=0,res3=0,res4=0;
		for(int i=(k&1);i<=min(n,k);i+=2){
			res1=(res1+C(n,i))%mod;
		}
		for(int i=(k&1);i<=min(m,k);i+=2){
			res2=(res2+C(m,i))%mod;
		}
		if(n%2==0&&m%2==0){
			for(int i=max(n-k,0);i<=min(n,k);i+=2){
				res3=(res3+C(n,i))%mod;
			}
			for(int i=max(m-k,0);i<=min(m,k);i+=2){
				res4=(res4+C(m,i))%mod;
			}
		}
		printf("%lld\n",(res1*res2%mod-res3*res4%mod*inv[2]%mod+mod)%mod);
	}
	return 0;
}

```
