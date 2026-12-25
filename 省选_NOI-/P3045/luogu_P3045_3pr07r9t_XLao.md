来点没脑子的暴力做法，不过估计这篇题解也没人看到吧。。

正解是：$C$ 值前 $K$ 小一定买，然后反悔贪心，确实润。但是我没发现。

考虑我们能够 wqs 二分求出“买 $x$ 头奶牛，用恰好 $K$ 个优惠券时的最小花费”，这个 最小花费-K 图像是下凸的（感觉一下，就是越到后面能优惠的幅度越小），所以可以 wqs 二分。

那既然这样，外层再二分答案 $x$ 就好了。$O(n\log^2 n \log V)$。其中 $V=10^9$，有两个 $\log n$ 是因为 wqs 二分的 `check` 里面用堆写了。需要吸氧，但是不需要脑子（。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define pii pair<int,int>
#define mkp make_pair
#define fr first
#define sc second
const int N=5e4+1;

int n,K,a[N],b[N]; ll m,ans;
bool check(int cost,int x)
{
	priority_queue< pii,vector<pii>,greater<pii> > q;
	for(int i=1;i<=n;++i)
	{
		if(b[i]+cost<a[i]) q.push(mkp(b[i]+cost,1));
		else q.push(mkp(a[i],0));
	}
	int cnt=0; ans=0;
	for(int i=1;i<=x;++i)
	{
		cnt += q.top().sc;
		ans += q.top().fr; q.pop();
	} return cnt>K;
}
ll get(int x)
{
	int l=0, r=1e9;
	while(l<r)
	{
		int mid=(l+r)>>1;
		check(mid,x) ? l=mid+1 : r=mid;
	} check(l,x);
	return ans - 1ll*K*l;
}

int main()
{
	scanf("%d %d %lld",&n,&K,&m);
	for(int i=1;i<=n;++i) scanf("%d %d",&a[i],&b[i]);
	int l=1, r=n+1;
	while(l<r)
	{
		int mid=(l+r)>>1;
		get(mid)<=m ? l=mid+1 : r=mid;
	} printf("%d\n",l-1);
}
```
