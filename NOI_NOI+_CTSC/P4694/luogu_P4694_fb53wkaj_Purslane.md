# Solution

大概是我做过的第一道模拟费用流的题目？科技树太稀疏了 /ll

很容易发现，设 $f(k)$ 为恰好刻 $k$ 张光盘的最小费用。

那么显然有 $f(k+1) - f(k) \ge f(k) - f(k-1)$，否则，第 $k$ 张光盘的价格将比第 $k+1$ 张更大，这样会与“最小费用”的定义相矛盾。

于是 $f(k)$ 关于 $k$ 具有凸性，可以使用 wqs 二分将“恰好 $k$ 张”的问题转化为“不限制张数”的问题，不过这时候我们可以考虑把每个 $a_i$（其实 $b_i$ 也可以）减去 $k$。

考虑建立费用流模型。建立两个点集，分别表示 $\{a\}$ 和 $\{b\}$。对于 $1 \le i \le j \le n$，我们连上 $a_i$ 指向 $b_j$，容量为 $1$ 费用为 $0$ 的边。

源点向 $a_i$ 连容量为 $1$ 费用为 $a_i-k$ 的边。$b_i$ 向汇点连容量为  $1$ 费用为 $b_i$ 的边。

在这个网络上跑费用流是完全不现实的（如果使用后缀优化建图，复杂度也得是 $O(nmf) = O(n^3)$ 的。）。而且注意你求的其实是“最小费用任意流”，而并不是最小费用最大流，所以普通的网络流算法不能直接套用。

考虑模拟费用流，不断地加入 $b_i$ 向 $t$ 的边。这时候我们应该在残量网络上找到一条总边权是负的、从 $s$ 到 $t$ 的路或者一个简单的，从 $t$ 到 $t$ 的负环（从 $s$ 到 $s$ 也可以，但是你发现这样实际上不会对新加的边产生任何的影响，所以可以归纳的证明，这样的负环并不存在。不过你可能还会好奇能否找到一条 $s \to t \to s$ 的环，经过了你新加的边。但是考虑每一条 $s$ 到 $t$ 的路径都得是负的，否则不如不选这条路径；所以你这样会少加一个负数，不优，不如直接选上包含新加的边的负路径。）

于是可能存在的负环或者负路径只有两种（假设你加入 $b_i$）：

- $s \to a_j \to b_i \to t$，$j \le i$。

- $t \to b_j \to a_k \to b_i \to t$，其中原有的 $a_k$ 匹配了 $b_j$。

我们对这个负环或者负路径进行一次操作，实际效果是：

- 将 $b_i$ 与一个未匹配的 $a_j$ 匹配。

- 把之前一个匹配的 $b_j$ 换为 $b_i$。

直接使用反悔贪心维护即可。

代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=5e5+10;
int n,k,a[MAXN],b[MAXN];
pair<int,int> solve(int del) {
	int cnt=0,tans=0;
	priority_queue<int> qa,qb;
	ffor(i,1,n) {
		qa.push(-a[i]+del);
		int val1=0,val2=0;
		if(!qa.empty()) val1=-qa.top()+b[i];
		if(!qb.empty()) val2=-qb.top()+b[i];
		if(min(val1,val2)>=0) continue ;
		if(val1<=val2) cnt++,qa.pop(),tans+=val1;	
		else qb.pop(),tans+=val2;
		qb.push(b[i]);
	}
	return {cnt,tans};
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>k; ffor(i,1,n) cin>>a[i]; ffor(i,1,n) cin>>b[i];
	int ans=-1,l=0,r=2000000000;
	while(l<=r) {
		int mid=l+r>>1;
		auto pr=solve(mid);
		if(pr.first<=k) ans=pr.second+k*mid,l=mid+1;
		else r=mid-1;
	}
	cout<<ans;
	return 0;
}
```
