# Solution

不动脑子啊哇啊哇。

一开始我也有点想贪，不过贪显然错干净了。

从小到达加入元素。显然我们只关心已经拼出来的凸壳的左右两端的结构。而我们只用关心最靠外侧的两个数。

发现 $(i,i-1,i-2)$ 三个数中，至少有两个数在凸壳上是相邻的。也就是说，凸壳的一侧的两个数只有 $O(1)$ 种情况。

当这一侧是 $(i-1,i-2)$ 时，另一侧第一个数显然是 $i$，第二个数就不知道了。我们用 $dp_{1,i,j}$ 来表示。

当这一侧是 $(i,i-2)$ 时，另一侧第一个数显然是 $i-1$，第二个还是不知道，我们用 $dp_{2,i-1,j}$ 来表示。

当这一侧是 $(i,i-1)$ 时，另一侧第一个数是 $j$，第二个数是 $k$（$k<j<i-1$），用 $dp_{3,j,k}$ 来表示。

这些状态只有 $01$，看起来非常不牛。我们发现，第三维实际上越大越好，因为他越大，越容易添加元素。所以将第三维扔到状态里面去。

而 $dp_1$ 和 $dp_2$ 实质上只有一个有效值（对于固定的 $i$ 来说），单独提取出来。

发现 $i$ 时刻的 $dp_3$ 和 $i+1$ 时刻的 $dp_3$，只有两种变化：

1. 将 $dp_3$ 全部清空（设为 $+\infty$）；
2. 将 $dp_3$ 单点修改。

而我们对 $dp_3$ 的运用只有一些二分类似物。所以可以直接使用线段树维护。

复杂度 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=3e5+10,INF=0x3f3f3f3f3f3f3f3f;
int T,n,a[MAXN],dp[MAXN][2];
int mn[MAXN<<2];
#define lson (k<<1)
#define rson (k<<1|1)
#define mid (l+r>>1)
void update(int k,int l,int r,int pos,int v) {
	mn[k]=min(mn[k],v);
	if(l==r) return ;
	if(pos<=mid) update(lson,l,mid,pos,v);
	else update(rson,mid+1,r,pos,v);
	return ;
}
void aclear(int k,int l,int r) {
	if(l==r) return mn[k]=INF,void();
	if(mn[k]>10000000000) return ;
	aclear(lson,l,mid),aclear(rson,mid+1,r);
	mn[k]=INF;
	return ;	
}
int bfind(int k,int l,int r,int v) {
	if(mn[k]>v) return -1;
	if(l==r) return l;
	int tans=bfind(rson,mid+1,r,v);
	if(tans!=-1) return tans;
	return bfind(lson,l,mid,v);
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--) {
		cin>>n;
		ffor(i,1,n) cin>>a[i];
		sort(a+1,a+n+1);
		ffor(i,1,n) dp[i][0]=dp[i][1]=INF;
		ffor(i,1,n*4) mn[i]=INF;
		dp[3][0]=2*a[2]-a[1];
		dp[3][1]=2*a[3]-a[1];
		if(a[2]*2<=a[1]+a[3]) update(1,1,n,1,0);
		ffor(i,4,n) {
			if(dp[i-1][0]<=a[i]) dp[i][0]=min(dp[i][0],2*a[i-1]-a[i-3]);
			if(a[i]+a[i-3]>=a[i-2]*2) dp[i][0]=min(dp[i][0],dp[i-1][1]);
			if(mn[1]<=a[i]) {
				int pos=bfind(1,1,n,a[i]);
				dp[i][1]=min(dp[i][1],a[i]*2-a[pos]);
			}
			if(a[i]+a[i-2]<2*a[i-1]) aclear(1,1,n);
			if(a[i]>=dp[i-1][1]) update(1,1,n,i-2,2*a[i-2]-a[i-3]);
			if(a[i]+a[i-3]>=2*a[i-1]) update(1,1,n,i-2,dp[i-1][0]);
		}
		if(mn[1]<=10000000000||dp[n][0]<=10000000000||dp[n][1]<=10000000000) cout<<"YES\n";
		else cout<<"NO\n";
	}
	return 0;
}
```
