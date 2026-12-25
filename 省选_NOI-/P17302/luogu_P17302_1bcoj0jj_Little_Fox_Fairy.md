模拟费用流做法，有可能和某些做法是本质相同的，但用流子分析正确性可能更显然？

我们把所有的 $a,b,c$ 放到数轴上，对于两个相邻的点 $p_i$ 和 $p_{i+1}$，我们连双向边：从 $p_i$ 向 $p_{i+1}$ 连流量为正无穷，费用为 $p_{i+1} - p_i $ 的边；从 $p_{i+1} $ 向 $p_i$ 连流量为正无穷，费用为 $0$ 的边。

那么现在一张参数为 $c$ 的优惠券，作用到一个价格为 $x$ 的物品上，那么用的钱为 $\max(x-c,0)$，恰为数轴上两点的距离。

于是我们令源点 $S$ 为 $0$，每张优惠券连一条 $b_i$ 向 $c_i$ 的边，流量为 $1$，费用为 $0$；每个物品向汇点 $T$ 连一条流量为 $1$，费用为 $0$ 的边。问题转化为求这张图上的最小费用最大流，在模拟赛赛时可以获得和指数级暴力一个分🤣🤣🤣

考虑在这个图上分析一些性质。

对于一个相邻段 $[p_i,p_{i+1})$ 进行考虑，令 $A_i$ 表示 $a$ 中大于 $p_i$ 的个数，即数轴上有多少个在 $p_i$ 右边的 $a$；$B_i$ 表示有多少个优惠券跨过 $p_i$ 这个点，即有多少个 $j$ 满足 $b_j \le p_i < c_j$；$u_i$ 表示有多少流量走数轴上的边往右走，$v_i$ 表示有多少流量走数轴上的边往左走，$k_i$ 表示有多少流量走优惠券跨过这条边。

那么对于这条边，有式子：$A_i = u_i + k_i - v_i $，其中 $k_i \le B_i$。

只有数轴上往右走的边才会算贡献，即 $ (p_{i+1}-p_i)u_i $ 的贡献。

总的贡献即 $\sum (p_{i+1} - p_i) u_i $，要求这个东西的最小值。

注意到 $u_i = A_i - k_i + v_i \ge A_i - B_i$，那么答案的理论下界就应该是 $\sum (p_{i+1} - p_i) \max(A_i - B_i ,0) $。

我们可以构造一种方法使得答案达到这个下界。

令 $k_i = B_i$ 即直接把所有的有效优惠券全部顶满，然后令 $u_i = \max(A_i - B_i ,0),v_i = \max(B_i - A_i ,0) $。

此时有 $u_i + B_i - v_i = A_i$，每一组都满足要求。

这样得到的流可能会有环，但是你发现把环上费用全为 $0$，删了不影响，所以答案可以取到下界 $\sum (p_{i+1} - p_i) \max(A_i - B_i ,0) $。

于是你直接模拟即可，时间复杂度 $O( (n+m) \log (n+m) )$。

::::info[Code]
```cpp
#include<bits/stdc++.h>
#define int long long 
#define siz(u) ((int)(u.size()))
#define pb push_back
#define eb emplace_back
#define pii pair<int,int>
#define rep(i,a,b) for (int i=(a);i<=(b);i++)
#define Rep(i,a,b) for (int i=(a);i>=(b);i--)
using namespace std;
namespace fast_IO {
    // fast_IO...
} using namespace fast_IO;
const int N=5e5+10;

int n,m,a[N],b[N],c[N];
string s;
vector<int> e[N];
void solve() {
	cin>>n>>m;
	vector<pii> seq;
	rep(i,1,n) cin>>a[i],seq.eb(a[i],-1);
	rep(i,1,m) cin>>b[i];
	rep(i,1,m) {
		cin>>c[i];
		if (c[i]>b[i]) seq.eb(b[i],-1),seq.eb(c[i],1);
	}
	sort(seq.begin(),seq.end());
	int res=0,sum=n,lst=0;
	rep(i,0,siz(seq)-1) {
		res+=(seq[i].first-lst)*max(sum,0ll);
		sum+=seq[i].second;
		while (i+1<seq.size() and seq[i+1].first==seq[i].first) i++,sum+=seq[i].second;
		lst=seq[i].first;
	}
	cout<<res<<endl;
	return ;
}
signed main() {
	int _;cin>>_;
	while (_--) solve();
	return 0;
} 
::::
