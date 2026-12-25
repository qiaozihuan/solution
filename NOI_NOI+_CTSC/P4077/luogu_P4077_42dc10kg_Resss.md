- 首先发现：$c$ 不同的硬币互相不影响。于是按照 $c$ 将硬币分组。每一组看作 SG 定理中的独立子游戏，那么整体的 SG 值就是每组 SG 值的异或和。
- 然后考虑处理出每一组的 SG 值。
  - 对于硬币翻转类的博弈问题，有结论：**整个状态的 SG 值等于状态中每个正（反）硬币单独为正状态的 SG 值的异或和**。
  - 于是设 $sg_{a,b}$ 表示 $2^a \cdot 3^b$ 位置单独为正（反）的 SG 值。
  - 开始递推：
    - 操作 $2$ 的指数：$\bigoplus_{j=1}^{q} sg[a - p \cdot j][b]$
    - 操作 $3$ 的指数：$\bigoplus_{j=1}^{q} sg[a][b - p \cdot j]$ 其中 $p \ge 1, q \ge 1, pq \le a$（或 $\le b$），且 $q \le MAXQ$。
    - $sg_{a,b}$ 值为它们的 $mex$。 这样的数组要对于每个 MAXQ 都处理一个。
    - 这里的 $j$ 从 $1$ 开始，因为选定的位置操作后已经改变了正反。

```
#include <bits/stdc++.h>
#define ll long long
using namespace std;
ll T,n,maxq;
ll sg[21][16][11];//maxq a b
int main(){
	for(ll mq=1;mq<=20;mq++){
		for(ll a=0;a<=15;a++){
			for(ll b=0;b<=10;b++){
				if(a==0 && b==0){
					sg[mq][a][b]=0;
					continue;
				}
				bool vis[105]={0};
				for(ll p=1;p<=a;p++){
					for(ll q=1;q<=mq && p*q<=a;q++){
						ll val=0;
						for(ll j=1;j<=q;j++){
							val^=sg[mq][a-p*j][b];
						}
						vis[val]=1;
					}
				}
				for(ll p=1;p<=b;p++){
					for(ll q=1;q<=mq && p*q<=b;q++){
						ll val=0;
						for(ll j=1;j<=q;j++){
							val^=sg[mq][a][b-p*j];
						}
						vis[val]=1;
					}
				}
				for(ll i=0;i<=104;i++){
					if(!vis[i]){
						sg[mq][a][b]=i;
						break;
					}
				}
			}
		}
	}
	scanf("%lld",&T);
	while(T--){
		scanf("%lld%lld",&n,&maxq);
		ll ans=0;
		for(ll i=1;i<=n;i++){
			ll x;
			scanf("%lld",&x);
			if(x==1) continue;
			x=i;//这个x在不同含义用了两次
			ll a=0,b=0;
			while(x%2==0) x/=2,a++;
			while(x%3==0) x/=3,b++;
			ans^=sg[maxq][a][b];	
		}
		printf(ans?"win\n":"lose\n");
	}
	return 0;
}
```
