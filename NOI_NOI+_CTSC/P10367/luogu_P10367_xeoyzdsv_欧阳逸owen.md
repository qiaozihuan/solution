## 思路分析

整个图可以分成多个连通块，依次讨论连通块的形态：

首先考虑链的情况，此时直接运用 [trick 2](https://www.luogu.com.cn/article/cqhi72t6)，将相邻同项操作转化为，通过奇位（奇深度）取反，转化为交换邻项，这一部可以用染色实现。

我们再将链的情况扩展到二分图上，很显然二分图分成的两部，根据二分图的性质，可以得到该二分图中的两个部就是所有顶点在全局染色中的两个颜色类，因此二分图上任意一条链，相邻顶点必然分属不同部。此时将其中一部取反，就可以将两部相邻同项操作转化为交换两部邻项。

取反后，此时只能进行交换操作，显然  `1` 的数量不会变化，因此情况数就是：

$$
\binom{tot}{num}
$$

$tot$ 为该连通块点总数，$num$ 为取反后 `1` 的数量。

再考虑连通块为非二分图的情况。

此时一定有奇环（可以看作二分图上加了几条连着同一部的边），也就一定存在一条连着深度奇偶性相同的点的边（定义其为同色边），可以进行同时取反，及可以将两点的颜色从 `11` 变为 `00` 或 `00` 变为 `11`，及 `1` 的数量可以 $\pm 2$，不会改变原 `1` 数量的奇偶性。

连接深度奇偶性不同的点的边仍然可以进行交换，可以将所有 `1` 和  `0` 交换到同色边，所以可以此时的答案数为：

$$
\sum_{num \equiv st \pmod 2} \binom{tot}{num} = 2^{tot-1}
$$

$tot$ 为该连通块点总数，$st$ 为该连通块取反后初始 `1` 的数量，$num$ 为经过交换操作和取反后 `1` 的数量。

实现时需要预处理逆元求组合数。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll N=2e5+10;
const ll Mod=1e9+7;
ll qpow(ll x,ll k){
	ll res=1;
	while(k){
		if(k&1) res=res*x%Mod;
		x=x*x%Mod;
		k>>=1;
	}
	return res%Mod;
}
ll n,m,c[N],inv[N],fac[N],col[N],tot,num;
bool flag=0;
ll C(ll x,ll y){
	return fac[y]*inv[x]%Mod*inv[y-x]%Mod; 
}
vector<ll> v[N];
void dfs(ll x,ll fa){
	ll now=c[x]^col[x];
	if(now==1) num++;
	tot++;
	for(auto nx:v[x]){
		if(nx==fa) continue ;
		if(col[nx]==-1){
			col[nx]=col[x]^1;
			dfs(nx,x);
		}
		else if(col[nx]==col[x]) flag=1; 
		
	}
	return ;
}
void solve(){
	cin >> n >> m;
	inv[0]=fac[0]=1;
	for(int i=1;i<=n;i++){
		cin >> c[i];
		fac[i]=fac[i-1]*i%Mod;
		col[i]=-1;
	}
	inv[n]=qpow(fac[n],Mod-2);
	for(int i=n-1;i>=0;i--){
		inv[i]=inv[i+1]*(i+1)%Mod;
	}
	for(int i=1;i<=m;i++){
		ll x,y;
		cin >> x >> y;
		v[x].push_back(y);
		v[y].push_back(x);
	}
	ll ans=1;
	for(int i=1;i<=n;i++){
		if(col[i]==-1){
			tot=flag=num=col[i]=0;
			dfs(i,i);
			if(flag) ans=ans*qpow(2,tot-1)%Mod;
			else ans=ans*C(num,tot)%Mod;
		}
	}
	cout << ans << "\n";
	return ;
}
ll T=1;
int main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
//    cin >> T;
    while(T--) solve();
    return 0;
}

```

## 复杂度分析

- 预处理：$O(n)$
- 总时间复杂度：$O(n+m)$
- 空间复杂度：$O(n)$
