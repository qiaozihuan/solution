题目是经典的背包相关问题，但是背包容量非常大，我们需要将容量缩小到可接受范围。

首先若 $L<0$，我们将其取反，并将所有物品的重量取反，这样答案显然不变。然后我们只考虑 $L\ge 0$ 的情况。

注意到所有物品的重量都 $\le 300$，于是便有了第一步的**贪心**。我们可以先把所有**正权**物品加入，再**根据绝对值从小到大加入负权**物品，目的是将当前总重量 $S$ 控制在 $[L,L+m)$ 中，若加入完所有负权物品后仍有 $S\ge L+m$，我们再考虑**从大到小删去一部分正权**物品。

此时 $S\in[L,L+m)$，我们尝试通过背包计算出重量和为 $S-L$ 的最大价值，通过这一步将 $S$ 调整为 $L$。

但是我们仍然没有解决将背包容量缩小的问题。这里直接给出结论：我们至多只会加入 $2m$ 个物品，只需要考虑容量为 $[-m^2,m^2]$ 的背包。

为什么呢？考虑我们贪心获得的 $S$ 所选的数的个数，一定会不劣于其他构成 $S$ 的方案。那么从当前 $S$ 为起点，以最优调整方案调整为 $L$，则这个过程中经过的每种重量，我们走到它的路径一定是最优的，也就是构成它的数是最多的，那么必然每种重量**至多出现一次**。如果有一种重量 $K$ 出现了两次，说明我们走了一个环，且前一次到达 $K$ 的答案不优于后一次到达，矛盾。

又因为对于任意一种调整方式，我们都可以通过重排将总重量控制在 $(L-m,L+m)$ 之中，这之中的每种重量只会经过一次，所以最多只会再加入 $2m$ 个物品。我们的结论成立。

第二部分的背包是一个经典的多重背包，使用二进制拆分进行优化，而且由结论我们可以把物品数量与 $m$ 取 $\min$。另外一个特殊的点在于物品重量可能是负数，我们只需要在重量为负的时候正序枚举转移，重量为正的时候倒序枚举转移即可。

我的代码里将所有加入的物品重量进行了取反，因为实际上我们要调整的值是 $L-S$ 这个负值，取反一下更便于实现。不过好像是不需要的。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
typedef long long ll;
const int N=2e6+5;
int m,a[N],n,L,ned,w[N],v[N],cc,f[N],b[N];
void work(int x,int y,int z){
	if(!y)return;
	y=min(y,m);
	int now=1;
	while(now<=y)
	w[++cc]=x*now,v[cc]=z*now,y-=now,now*=2;
	if(y)w[++cc]=x*y,v[cc]=y*z;
}
void dp(){
	int L=-m*m,R=m*m;
	memset(f,-63,sizeof(f));f[R]=0;
	for(int i=1;i<=cc;i++)
	if(w[i]<0){
		w[i]=-w[i];
		for(int j=L;j+w[i]<=R;j++)
		f[j+R]=max(f[j+R],f[j+R+w[i]]+v[i]);
	}
	else{
		for(int j=R;j>=L+w[i];j--)
		f[j+R]=max(f[j+R],f[j+R-w[i]]+v[i]);
	}
}
signed main(){
	cin>>m>>L;
	for(int i=-m;i<=m;i++)cin>>a[i+m];
	if(L<0){
		L=-L;
		for(int i=0;i<m;i++)
		swap(a[i],a[2*m-i]);
	}
	ll ss=0,cc=a[m];
	for(int i=m+1;i<=2*m;i++)ss+=(i-m)*a[i],cc+=a[i],b[i]=a[i];
	if(ss<L){
		puts("impossible");
		return 0;
	}
	ss-=L;
	for(int i=m-1;i>=0;i--){
		int val=m-i;
		if(ss-val*a[i]>=0)ss-=val*a[i],cc+=a[i],b[i]=a[i];
		else{
			int k=ss/val;ss-=k*val;cc+=k;b[i]=k;
			break;
		}
	}
	if(ss>=m){
		for(int i=m*2;i>m;i--){
			if(ss-(i-m)*a[i]>=0)ss-=(i-m)*a[i],cc-=a[i],b[i]=0;
			else{
				int k=ss/(i-m);cc-=k;b[i]=a[i]-k;
				ss-=(i-m)*k;break;
			}
		}
	}
	for(int i=0;i<=2*m;i++){
		if(i==m)continue;
		work(m-i,a[i]-b[i],1);
		work(i-m,b[i],-1);
	}
	if(ss>=m){
		puts("impossible");
		return 0;
	}
	ned=ss;dp();
	if(f[ned+m*m]<-1e18)puts("impossible");
	else printf("%lld\n",f[ned+m*m]+cc);
	return 0;
}
```
