为什么没人想这个解法？

---

考虑一个轮子 $i$ 用 $j$ 次的代价，大概是个关于 $j$ 的三次多项式，就有凸性。

考虑依次考虑轮胎，并维护 dp 数组 $dp_{i,j}$ 为考虑 $i$ 号轮胎，跑 $j$ 圈的最小时间。然后就有：

$$dp_{i,j}=\min_{k \le j}dp_{i-1,k}+w_i(k,j)$$

没啥好说的，直觉决策单调性优化即可。

但是这样是 $O(nm\log m)$ 的，难以通过。

---

但是考虑一个比较粗暴的贪心：不考虑 $t$（可以认为 $t=0$），每次取最小的新圈代价，然后用优先队列维护。

问题在于这个 $t$。先所有种类加上 $t$，考虑反悔贪心，把一些轮胎类撤销。我们能想到，如果一个轮胎在贪心同用了一定的次数，必然不会被撤销。设当前 $i$ 用了 $len$ 次，撤销后再加新值，代价必然不小于 $a_i+b_i(len-1)^2$，不然在贪心时就选代价更小的了。

于是若 $i$ 撤销更优，必然有：

$$b_i(len(len-1)^2-\sum_{i=0}^{len-1}{i^2})<t$$

$$len(len-1)(\frac{2len}{3}-\frac{5}{6})<\frac{t}{b}$$

即使取 $b=1$，$len$ 最大值也仅 $10$。

所以我们只需把小于 $10$ 次的拎出来，最多腾出 $10n$ 圈，再把所有 $n$ 一起跑上面的 larsch 就行了。

记得加上贪心已经固定的值。

时间复杂度 $O(n^2\sqrt[3]t\log n+m\log n)$。

:::success[代码]
```cpp
/*
1 200000 499
100000000 500
*/
#include<bits/stdc++.h>
#define ll long long
#define pll pair<ll,ll>
using namespace std;
const int N=2e5+7,S=507;
int n,m,k,T,a[S],b[S],cnt[S],len=10;
ll w[N],dp[N],t[N],u,v,ans,sum[S];
priority_queue<pll > q;
bool op;
void larsch(int l,int r,int x,int y){
	if(l>r) return;
	int mid=l+r>>1,d=0;
	ll mn=2e18;
	for(int i=x;i<mid&&i<=y;i++){
		ll tmp=dp[i]+T*op+w[mid-i];
		if(tmp<mn) mn=tmp,d=i;
	}
	t[mid]=mn,larsch(l,mid-1,x,d),larsch(mid+1,r,d,y);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m>>T;
	for(int i=1;i<=m;i++) dp[i]=2e18;
	for(int i=1;i<=n;i++){
		cin>>a[i]>>b[i],q.push({-a[i],i});
	}
	for(int i=1;i<=m;i++){
		ll d=-q.top().first,u=q.top().second;
		q.pop();
		cnt[u]++,q.push({-a[u]-1ll*b[u]*cnt[u]*cnt[u],u});
		ans+=d,sum[u]+=d;
	}
	op=1;
	for(int i=1;i<=n;i++){
		if(cnt[i]<=len) ans-=sum[i],k+=cnt[i],cnt[i]=0;
		else ans+=T,op=0;
	}
	for(int i=1;i<=n;i++){
		op=!cnt[i],dp[0]=0;
		for(int j=1;j<=k;j++){
			w[j]=w[j-1]+a[i]+
			1ll*b[i]*(j-1+cnt[i])*(j-1+cnt[i]);
		}
		larsch(1,k,0,k);
		for(int i=1;i<=k;i++){
			dp[i]=min(dp[i],t[i]),t[i]=0;
		}
	}
	cout<<dp[k]+ans-T;
	return 0;
}
```

:::
