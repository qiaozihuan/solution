这么简洁的条件为什么会创造出这么复杂的题。。。

## 思路

先转化问题为一个邻接矩阵 $A$，满足所有 $A_{i,i}=0$（无自环），每行，列的和为 $2$。

对角线都为 $0$ 的情况很难直接处理，考虑容斥，选 $i$ 个对角线的点使其为 $1$。那么前 $i$ 行 / 列还需要 $1$ 个 $1$，后 $n-i$ 行 / 列还需要 $2$ 个 $1$。那么剩余要放的 $1$ 的总数为 $2n-i$，排列数为 $(2n-i)!$，除去重复后的方案数为：

$$\sum_{i=0}^n (-1)^i \binom{n}{i} (2n-i)! \frac{1}{2^{n-i}}$$

但是我们容易发现一个问题，对角线上有些已经为 $1$ 的点可能会被再次考虑，此时我们再次进行容斥，钦定这种情况出现了 $j$ 次，现在只剩下了一个大小为 $n-j$ 的方格，前 $i-j$ 行 / 列还需 $1$ 个 $1$，后 $n-i$ 行还需 $2$ 个 $1$。那么剩余要放的 $1$ 的总数为 $2n-i-j$，排列数即为 $(2n-i-j)!$，除去重复后的方案数为：

$$\sum_{i=0}^n \sum_{j=0}^n (-1)^{i+j} \binom{n}{i} \binom{i}{j} (2n-i-j)! \frac{1}{2^{n-i}}$$

但此时我们又会发现一个问题，一个点可能把两条边连向同一个点，此时我们第三次进行容斥。我们钦定这种情况出现了 $k$ 次，我们分别选出 $k$ 个行和列进行配对，方案数为 $\binom{n-i}{k}^2 k!$，剩余要放的 $1$ 的总数为 $2n-i-j-2k$，那么最后的方案数为：

$$\sum_{i=0}^n \sum_{j=0}^n \binom{n}{i} \binom{i}{j} \frac{1}{2^{n-i}} \sum_{k=0}^{n-i} (-1)^{i+j+k} \binom{n-i}{k}^2 k! (2n-i-j-2k)! \frac{1}{2^{n-i-k}}$$

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int ans,fac[10001],pw[10001],ifac[10001],n,p,ipw[10001];
int fpow(int x,int y) {
	int res=1;
	while(y) {
		if(y&1)res=res*x%p;
		x=x*x%p;
		y>>=1;
	}
	return res;
}
void init() {
	fac[0]=ifac[0]=pw[0]=ipw[0]=1;
	for(int i=1; i<=1500; i++)fac[i]=fac[i-1]*i%p,ifac[i]=fpow(fac[i],p-2);
	for(int i=1; i<=1500; i++)pw[i]=pw[i-1]*2%p,ipw[i]=fpow(pw[i],p-2);
}
int C(int x,int y) {
	if(x<y)return 0;
	return fac[x]*ifac[y]%p*ifac[x-y]%p;
}
signed main() {
	cin>>n>>p;
	init();
	for(int i=0; i<=n; i++) {
		for(int j=0; j<=i; j++) {
			int sum=0;
			for(int k=0; k<=n-i; k++) {
				sum+=((i+j+k)%2==1?-1:1)*C(n-i,k)%p*C(n-i,k)%p*fac[k]%p*fac[2*n-i-j-2*k]%p*ipw[n-i-k]%p;
				sum=(sum%p+p)%p;
			}
			ans+=sum*ipw[n-i]%p*C(n,i)%p*C(i,j)%p;
			ans=(ans%p+p)%p;
		}
	}
	cout<<ans;
}
```
