## 思路

### Part1

首先考虑权值最小是多少。

- 如果有数字只出现 $1$ 次，则把其放到第一个，权值为 $0$。
- 如果 $k=1$，则权值为 $k-1$。
- 如果 $k \ge 2$，则最小权值为 $1$ 且一定可以构造（具体见下文）。

### Part2

那么就按这几种分类来计数。

#### 1. 存在 $c_i=1$

则把其放在第一个，后面随便排均可。

设有 $cnt$ 个 $i$ 满足 $c_i=1$，则 $ans=cnt \times \frac{(n-1)!}{\prod_{i \in [1,k], c_i \neq 1} c_i!}$。

#### 2. $k=1$

则答案只有一种。

#### 3. $k \ge 2$

首先考虑前两位放相同的情形（```aa....```）：

则第三位必须不放 ```a```，且后面所有 ```a``` 不能相邻，则对于给定的 ```a```，可以将后面的 $n-c_i$ 个数乱排，将 $c_i-2$ 个 ```a``` 插入后 $n-c_i$ 个空即可。

答案为 $\frac{(n-c_a)!}{\prod_{i \in [1,k], i \neq a} c_i!} \times \dbinom{n-c_a}{c_a-2}$。

其次考虑前两位放不同的情形（```ab...```）：

则第三位以后的 ```a``` 后面不能跟 ```b```。

对于给定的 ```a,b```，考虑容斥 ```ab``` 的个数，则结果为 $\sum_{t=0}^{\min(c_a, c_b)} (-1)^t \times \frac{(n-2-t)!}{\prod_{i \in [1,k], i \neq a,b} c_i!} \times \frac{1}{(c_a-1-t)!(c_b-1-t)!t!}$。

预处理 $ini_t=\sum_{i=1}^n \frac{1}{(c_i-1-t)!}$，即可将上式优化到 $O(n)$。

## code

说明：

1. 代码中用 ```n``` 代表题目中的 $k$，```cnt[i]``` 代表题目中的 $c_i$，```sum``` 为题目中的 $n$（即总长）。

2. 为了保证时间复杂度，代码中用 ```INV``` 存储 $\frac{1}{\prod_{i \in [1,k]} c_i!}$，并将 $ini_t$ 的定义改为 $ini_t=\sum_{i=1}^n \frac{c_i!}{(c_i-1-t)!}$，分子乘以了 $c_i!$ 以消除 ```INV``` 中除掉的 $c_i!$。

   上述对 $k \ge 2$ 的讨论中的结果就转化为 $\sum_{t=0}^{c_a}(-1)^t \times \frac{1}{\prod_{i \in [1,k]} c_i!} \times  \frac{(n-2-t)!c_a!}{(c_a-1-t)!t!} \times \sum_{b \in [1,k],b \neq a}\frac{c_b!}{(c_b-1-t)!}$。

   又有最后一项 $\sum_{b \in [1,k],b \neq a}\frac{c_b!}{(c_b-1-t)!}=ini_t-\frac{c_a!}{(c_a-1-t)!}$，就实现了前文所说优化到 $O(n)$。

具体细节可见代码。

``` cpp
#include <iostream>
using namespace std;
typedef long long ll;
const ll mod=998244353;
const int N=2e5+7, M=1e7+7;
int n;
ll cnt[N];
ll jc[M], inv[M];
ll ini[M];
ll ksm(ll x, ll y){
	ll res=1;
	while(y){
		if(y&1ll) res=res*x%mod;
		x=x*x%mod;
		y>>=1ll;
	}
	return res;
}
void init(ll x){
	jc[0]=inv[0]=1;
	for(ll i=1;i<=x;i++) jc[i]=jc[i-1]*i%mod;
	inv[x]=ksm(jc[x], mod-2);
	for(ll i=x-1;i>=1;i--) inv[i]=inv[i+1]*(i+1ll)%mod;
}
ll C(ll x, ll y){
	if(y<0 || y>x) return 0;
	return jc[x]*inv[y]%mod*inv[x-y]%mod;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	int T;
	cin>>T;
	init(10000000);
	while(T--){
		cin>>n;
		ll flag=0;
		int sum=0;
		for(int i=1;i<=n;i++){
			cin>>cnt[i];
			if(cnt[i]==1) flag++;
			sum+=cnt[i];
		}
		if(flag){
			ll ans=jc[sum-1];
			for(int i=1;i<=n;i++)
				if(cnt[i]>1)
					ans=ans*inv[cnt[i]]%mod;
			cout<<flag*ans%mod<<endl;
		}else if(n==1){
			cout<<1<<endl;
		}else if(n==2){//我怎么把 k=2 也分出来了
			ll ans=(2+C(cnt[2], cnt[1]-2)+C(cnt[1], cnt[2]-2))%mod;
			cout<<ans<<endl;
		}else{
			ll ans=0;
			//1.aa.... 则后面的 a 后面不能跟 a
			ll INV=1;
			for(int i=1;i<=n;i++)
				INV=INV*inv[cnt[i]]%mod;
			for(int i=1;i<=n;i++){
				if(cnt[i]==2){
					ans=(ans+jc[sum-2]*INV%mod*2ll%mod)%mod;
				}else{
					ll tmp=jc[sum-cnt[i]]*INV%mod*jc[cnt[i]]%mod;
					ll c=cnt[i]-2;
					tmp=tmp*C(sum-cnt[i], c)%mod;
					ans=(ans+tmp)%mod;
				}
			}
			//2.ab.... 则后面的 a 后面不能跟 b
			for(int i=1;i<=n;i++)
				for(int j=0;j<=cnt[i]-1;j++)
					ini[j]=(ini[j]+jc[cnt[i]]*inv[cnt[i]-j-1]%mod)%mod;
			for(int i=1;i<=n;i++){
				//枚举后面出现了几个ab
				ll c=cnt[i]-1;
				for(ll j=0, p=1;j<=c;j++, p=-p){
					ll fz=jc[sum-j-2ll]*jc[cnt[i]]%mod;
					ll fm=inv[j]*inv[c-j]%mod*INV%mod;
					ll tmp=((ini[j]-jc[c+1]*inv[c-j]%mod)%mod+mod)%mod;
					ans=((ans+p*(fz*fm%mod*tmp%mod))%mod+mod)%mod;
				}
			}
			cout<<ans<<endl;
			for(int i=0;i<=sum;i++) ini[i]=0;
		}
	}
	return 0;
}
```
