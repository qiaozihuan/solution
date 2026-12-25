## 前言

提供一种容斥的做法，感觉也很有价值。

## 思路分析

考虑 $\mu(i,j) \neq 0$ 当且仅当 $\gcd(i,j)=1$，所以原式变为：

$$\sum_{i=1}^{n} \sum_{j=1}^{n} \mu(i)\mu(j)ij[\gcd(i,j)=1]$$

考虑只求半边，另外半边的值和这半边相等：

$$g(i)=\mu(i)i\sum_{j=1}^{i} \mu(j)j[\gcd(i,j)=1]$$

$$ans=2\sum_{i=2}^{n} g(i)-1$$

考虑 $g(n) \neq 0$ 当且仅当 $\mu(n) \neq 0$，也就是说 $n$ 的质因数分解中，质数的幂次至多为 $1$。

同时我们知道，一个数的质因子个数在 $[1,10^6]$ 范围内不超过 $8$，并且实际上做 $[1,n]$ 中每个数时，常数非常小，这启发我们枚举质因子的集合进行容斥：

$$g(i) =\mu(i)i(\sum_{j=1}^{i} \mu(j)j+\sum_{T \in S,k=\prod_{i\in T} p_i}(-1)^{|T|} \sum_{d=tk}^{n} \mu(d)d)$$

可以预处理 $i$ 的因数，然后在从小往大计算 $g$ 的时候动态更新 $\sum_{d=tk}^{n} \mu(d)d$。

求出 $g$ 后用前缀和即可 $O(1)$ 在线回答询问。

复杂度 $O(2^{w(n)}n+n \log n+T)$，常数很小，可以通过。

这一做法和题目名称是契合的，但是很遗憾官解并没有提及这种做法。

## 代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
const int mod=998244353,maxn=1e6;
int prime[1000005],isprime[1000005],u[1000005],cnt;
void seive(int n){
	u[1]=1;
	for(int i=2;i<=n;i++){
		if(!isprime[i]){
			prime[++cnt]=i;
			u[i]=-1;
		}
		for(int j=1;j<=cnt && i*prime[j]<=n;j++){
			isprime[i*prime[j]]=1;
			if(i%prime[j]==0) break;
			u[i*prime[j]]=-u[i];
		}
	}
}
int t,n,g[1000005],a[1000005];
vector<int> v[1000005],s[1000005];
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	n=maxn;
	seive(n);
	for(int i=1;i<=cnt;i++){
		for(int j=1;j*prime[i]<=n;j++){
			v[j*prime[i]].push_back(prime[i]);
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=i;j<=n;j+=i){
			s[j].push_back(i);
		}
	}
	int sum=1;
	for(int i=2;i<=n;i++){
		sum=(sum+i*u[i])%mod;
		for(int j=0;j<s[i].size();j++){
			a[s[i][j]]=(a[s[i][j]]+i*u[i])%mod;
		}
		if(!u[i]) g[i]=g[i-1];
		else{
			int val=sum;
			for(int s=1;s<(1<<(v[i].size()));s++){
				int tot=1;
				for(int j=0;j<v[i].size();j++){
					if(s&(1<<j)) tot*=v[i][j];
				}
				tot=a[tot];
				if(__builtin_popcount(s)&1) val=(val-tot)%mod;
				else val=(val+tot)%mod;
			}
			val=1ll*val*u[i]*i%mod;
			g[i]=(g[i-1]+val)%mod;
		}
	}
	return 0;
	cin>>t;
	while(t--){
		cin>>n;
		cout<<((2ll*g[n]+1)%mod+mod)%mod<<'\n';
	}
	return 0;
}
```
