先考虑题目条件是什么意思。

容易发现因为两点间距离不能改变，所以初始时的距离就与最后的距离相等。所以我们发现两个点自从它们出现的时候起，就必须存在一条路径，其距离等于它们的曼哈顿距离。

对此，我们提出一个猜想：

> 原条件等价于，对于任意的，两个同 $x$ 坐标或者同 $y$ 坐标的点，都存在上述的一条路径。

:::info[证明]

充分性显然。

考虑必要性，也就是我们知道了任意的，两个同 $x$ 坐标或者同 $y$ 坐标的点，都存在上述路径，那对于不同 $x$ 坐标，不同 $y$ 坐标的点（记为 $(s,t),(p,q)$），而且它们都已经存在，我们肯定是可以找出连接它们的一条**最短**路径。

在进行接下来的讨论时，不妨设 $s<p,t<q$，否则旋转坐标系即可。考虑 $(s,t)$ 后面一步是什么，如果是 $(s,t-1)$ 或者 $(s-1,t)$ 这种让自己倒退的一步（不妨设为 $(s,t-1)$），那因为路径最后是 $(p,q)$，所以路径中一定存在另一个点 $(r,t)$，使得 $r\ne s$。于是我们直接截弯取直（由条件知，我们一定能截弯取直），路径就更短了，与最短路径矛盾。

否则，我们可以直接规约到（$(s,t+1)$ 或者 $(s+1,t)$）和 $(p,q)$ 的情况。由于每次 $s+t$ 都增加 $1$，我们的规约显然不会出现循环。
:::

而上述对于同坐标点都存在最短路的条件，显然等价于当前状态对于每个 $x$，白色的格子都占据了一个连续段，对于每个 $y$ 同理。

所以我们倒推，容易发现最后一个被刷的点一定在角上，因为如果不是，那刷这个点前，这行（或者这列）的点就被最后一个点分成两个连续段了。

我们令 $f(n,m)$ 表示我们在 $n$ 行 $m$ 列中，要求结束点必须是某个特定的角时，方案数。因为最后一个画的格子只能在角落，所以显然有 $f(n,m)=f(n,m-1)+f(n-1,m)(n\ge 2,m\ge 2)$，$n=1$ 或者 $m=1$ 时 $f(n,m)$ 显然等于 $1$。

最后乘上这个矩形有几个定点即可。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
constexpr int maxn=2010100,mod=1000000007;
__inline long long qpow(long long base,long long p=mod-2){
	long long ans=1;
	while(p){
		if(p&1)ans=ans*base%mod;
		base=base*base%mod;
		p>>=1;
	}
	return ans;
}
long long fac[maxn];
long long ifac[maxn];
//__inline long long f(int n,int m){
//	if(n==1||m==1)return 1;
//	return (f(n,m-1)+f(n-1,m))%mod;
//}
//f(n,m) 是不是等价于在 n-1+m-1 次行走中选 m-1 次之类的东西
//或者说 C(n+m-2,m-1) 
__inline long long f(int n,int m){
	return fac[n+m-2]*ifac[n-1]%mod*ifac[m-1]%mod;
}
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);
	fac[0]=1;
	for(int i=1;i<=2000000;i++)fac[i]=fac[i-1]*i%mod;
	ifac[2000000]=qpow(fac[2000000]);
	for(int i=1999999;i>=0;i--)ifac[i]=ifac[i+1]*(i+1)%mod;
	int t;cin>>t;
	while(t--){
		int n,m;cin>>n>>m;
		int cnt=1;
		if(n>1)cnt=cnt*2;
		if(m>1)cnt=cnt*2;
		//f(n,m)=2(f(n-1,m)+f(n,m-1))
		//corner:f(0,x)=f(x,0)=1
		cout<<(cnt*f(n,m))%mod<<'\n';
	}
	return 0;
}
```
