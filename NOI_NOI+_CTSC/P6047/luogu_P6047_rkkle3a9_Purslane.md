# Solution

分享一个不太一样的做法。斜率优化 DP，差不多是 $\rm NOIp$ 第二题难度？

不妨把所有的线都放在一个二维平面上，那么每次你相当于花 $a_{x-1}b_{y+1}$ 的代价在平面中放置区域 $\{(a,b) \mid a \ge x \text{ and } b \le y\}$（这实际上是一个矩形）。

根据最基本的贪心，我们知道最后的覆盖一定是这种形状的：

![](https://s21.ax1x.com/2024/04/12/pFjM7y8.md.png)

所以发现本质上可以化归为子问题：$dp_t$ 表示清除了所有 $x \ge t$ 的点所用的最小代价。

先对 $\{a\}$ 求前缀 $\min$，对 $\{b\}$ 求后缀 $\min$。这时候发现，如果要从 $dp_j$ 转移到 $dp_i$（$i < j$），应当为：

- 设 $k$ 为横坐标在 $\{x \mid i \le x <j , x \in \mathbb Z\}$ 的点中最大的纵坐标。
- 代价为 $a_{i-1} \times b_{k+1}$，即 $dp_i \leftarrow \min\{dp_i,dp_j+a_{i-1} \times b_{k+1}\}$。

考虑优化该转移。根据组合意义，$dp_{*}$ 关于 $*$ 应当是单调不增的。那么当 $k$ 相同的时候，我们应当选取最大的 $j$。所以实际上只有严格单调栈里面的元素可能成为元素。

但是你发现这样完全不能维护。为什么？因为随着单调栈的转移，$j$ 对应的 $k$ 会改变——这样会导致凸包的形态发生各种变化。那么我们换一种方式：还是认定单调栈中的元素，但是把右端点放到第一个比他大的元素上，建立“可持久化凸包”（准确来说是一个树形结构）。

复杂度 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=3e5+10;
int n,m,a[MAXN],b[MAXN],h[MAXN],dp[MAXN],rt[MAXN],nxt[MAXN][20];
struct Node {int x,y;}t[MAXN];
void insert(int id,int fm,int x,int y) {
	t[id]={x,y},rt[id]=id;
	if(t[id].x==t[fm].x) return rt[id]=fm,void();
	int nid=fm;
	if(fm==n+1||((double)(t[id].y-t[nid].y)/(t[id].x-t[nid].x)<(double)(t[nid].y-t[nxt[nid][0]].y)/(t[nid].x-t[nxt[nid][0]].x))) nxt[id][0]=fm;
	else {
		roff(i,19,0) {
			int nid=nxt[fm][i];
			if(nid!=0&&nid!=n+1&&(double)(t[id].y-t[nid].y)/(t[id].x-t[nid].x)>(double)(t[nid].y-t[nxt[nid][0]].y)/(t[nid].x-t[nxt[nid][0]].x)) fm=nid;
		}
		nxt[id][0]=nxt[fm][0];
	}
	ffor(i,1,19) nxt[id][i]=nxt[nxt[id][i-1]][i-1];
	return ;
}
int calc_min(int id,int k) {
	if((double)(t[id].y-t[nxt[id][0]].y)/(t[id].x-t[nxt[id][0]].x)<-k) {
		roff(i,19,0) {
			int nid=nxt[id][i];
			if(nid!=0&&nid!=n+1&&(double)(t[nid].y-t[nxt[nid][0]].y)/(t[nid].x-t[nxt[nid][0]].x)<-k) id=nid;
		}
		id=nxt[id][0];
	}
	return t[id].y+k*t[id].x;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m; ffor(i,1,n) cin>>a[i]; ffor(i,1,n) cin>>b[i];
	ffor(i,2,n) a[i]=min(a[i],a[i-1]); roff(i,n-1,1) b[i]=min(b[i],b[i+1]);
	ffor(i,1,m) {int x,y; cin>>x>>y,h[x]=max(h[x],y);}
	b[n+1]=0x3f3f3f3f,h[n+1]=348649614; stack<int> st; st.push(n+1),rt[n+1]=n+1,t[n+1]={b[n+1],0};
	roff(i,n,2) {
		while(h[st.top()]<=h[i]) st.pop();
		insert(i,rt[st.top()],b[h[i]+1],dp[st.top()]);
		st.push(i);
		dp[i]=calc_min(rt[i],a[i-1]);
		if(h[i]==0) dp[i]=dp[i+1];
	}
	cout<<dp[2];
	return 0;
}
```
