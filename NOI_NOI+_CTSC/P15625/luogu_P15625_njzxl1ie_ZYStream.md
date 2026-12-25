神仙题，考虑存在第 $N+1$ 个点，并且把第 $1$ 个点和第 $N+1$ 个点首尾相连形成一个环，一个人可以从第 $N+1$ 个点走到第 $1$ 个，这样无论 $M$ 个人怎么选都一定会拿到面包，这样的 $a_i$ 序列有 $(N+1)^M$。考虑什么情况在原问题所描述的情境下合法，原问题无法绕回第 $1$ 个点，如果在环上绕回了第 $1$ 个点就意味着第 $N+1$ 个点一定被选择了，反之如果第 $N+1$ 个点没有被选择，就说明这种情况在原问题的情境下一定合法，因此方案数就是第 $N+1$ 个点没被选择的方案数。对于环来说，通过旋转可以发现每个点都是本质相同的，因此每个点没有被选择的概率也是相同的，最后没有被选择的点一定是 $N+1-M$ 个，每个点没有被选择的概率就是 $\frac{N+1-M}{N+1}$，答案就是 $\frac{N+1-M}{N+1} \cdot (N+1)^M=(N+1-M)(N+1)^{M-1}$。

::::info[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;

const int P=998244353;
ll n,m;

ll binpow(ll a,ll b){
	ll res=1;
	while(b){
		if(b&1) res=res*a%P;
		a=a*a%P;
		b>>=1;
	}
	return res;
}

int main(){
	scanf("%lld%lld",&n,&m);
    printf("%lld\n",(n+1-m)*binpow(n+1,m-1)%P);
	return 0;
}
```
::::
