# P6893 题解

[Problem Link](https://www.luogu.com.cn/problem/P6893)

**题目大意**

> 有 $n$ 种物品，分为连续的和离散的：
>
> - 对于连续的物品，取 $w$ 的体积，代价为 $\int_0^w (t_0-x\Delta t)\mathrm dx=t_0w-\dfrac 12\Delta t w$。
> - 对于离散的物品，每取一个，占据 $w$ 的体积，第 $i$ 个的代价为 $t_0-(i-1)\Delta t$。
>
> 求恰好取 $m$ 的体积时可能获得的最大代价。
>
> 数据范围 $n\le 250,m\le 10^4$。

**思路分析**

先考虑对离散物品做背包，朴素暴力把每个物品拆成 $\dfrac mw$ 个物品跑背包是 $\mathcal O(nm^2)$ 的，但注意到对于体积相同的物品，我们只要权值最大的 $\dfrac mw$ 个，这样总的物品数就是调和级别的，时间复杂度 $\mathcal O(m^2\log n)$，常数较小，足以通过本题。

然后考虑连续的物品，我们只要考虑其占据的体积总和是 $[0,m]$ 之间整数的情况即可。

容易发现连续物品占据的体积和代价的关系是一个凸壳，那么我们实际上就是要求若干二次函数的闵可夫斯基和。

考虑闵可夫斯基和的结论，我们可以把二次函数拆成充分多段一次函数，然后按斜率排序。

注意到在拆分出的一次函数数量足够多的时候，这等价于把每个二次函数导数 $\ge \lambda$ 的一段占据 $x$ 轴的长度求出来，记为 $f(\lambda)$。

那么我们二分找到 $f(\lambda)=i$ 的点即可知道连续物品占据体积为 $i$ 时的最大代价和，事实上，这等价于在 $f(\lambda)\in[0,i]$ 范围内与 $y$ 轴围成的面积。

时间复杂度 $\mathcal O(m^2\log n+mn\log V)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=255,MAXW=1e4+5;
const ll inf=1e18;
const double V=1e8,eps=1e-7;
struct info { int t,d; } a[255];
vector <info> itm[MAXW];
ll dp[MAXW];
int tot,W,n;
double check(double k) { //how many f(x)>=k
	double ans=0;
	for(int i=1;i<=n;++i) if(a[i].t>=k) {
		if(!a[i].d) return inf;
		ans+=(a[i].t-k)/a[i].d;
	}
	return ans;
}
signed main() {
	cin>>tot>>W;
	for(int w,t,d;tot--;) {
		char p; cin>>p;
		if(p=='D') cin>>w>>t>>d,itm[w].push_back({t,d});
		else cin>>t>>d,a[++n]={t,d};
	}
	memset(dp,-0x3f,sizeof(dp)),dp[0]=0;
	for(int w=1;w<=W;++w) if(itm[w].size()) {
		vector <int> vals;
		for(auto p:itm[w]) for(int i=1;i<=W/w;++i) vals.push_back(p.t-p.d*(i-1));
		sort(vals.begin(),vals.end(),greater<int>()),vals.resize(W/w);
		for(int v:vals) for(int i=W;i>=w;--i) dp[i]=max(dp[i],dp[i-w]+v);
	}
	if(!n&&dp[W]<-inf) return puts("impossible"),0;
	double ans=-inf;
	for(int w=0;w<=W;++w) if(dp[w]>=-inf) {
		double l=-V,r=V;
		while(r-l>eps) {
			double mid=(l+r)/2;
			if(check(mid)>=W-w) l=mid;
			else r=mid;
		}
		double tmp=dp[w]+(W-w)*r;
		for(int i=1;i<=n;++i) if(a[i].t>=r&&a[i].d) {
			double s=(a[i].t-r)/a[i].d;
			tmp+=(a[i].t*s-a[i].d*s*s/2)-s*r;
		}
		ans=max(ans,tmp);
	}
	printf("%.8lf\n",ans);
	return 0;
}
```
