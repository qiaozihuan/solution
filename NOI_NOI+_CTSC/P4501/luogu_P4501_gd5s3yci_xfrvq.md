题意：给定一条 $1,2,\cdots,n$ 的链，每条边双向带权。有多次相互独立询问，每次增加若干条边 $(0,a_i,l_i)$。问在新图上，跑以 $0$ 为源点的 Bellman-Ford 算法，产生松弛的次数。

由于图的特殊形态，显然无论何时，对于一条新加边，会用到它的点都是一段区间，将其称作一段颜色。这里的 Bellman-Ford 算法过程，就是链上若干颜色段的相互扩张侵蚀。

一条新加边最多给一个点贡献一次松弛，到达一个点的机会也只有一次。显然颜色段只会扩张，假如在某端被别的颜色踩掉，说明它在这端已经不优，只能继续等着被踩了。

因此考虑数一个颜色最多能贡献到的线段长度，即数两端最远能贡献到的点。这个可以二分，考虑判断：对于 $x\le y$，$y$ 是新增边端点，$x$ 的最短路是否可能被 $y$ 更新。$y\le x$ 同理。

先找出区间 $[2x-y,y]$，这个区间满足：到达 $x$ 的时间不晚于 $y$。假如 $y$ 是这个区间新增边中到 $x$ 距离最小的，那么可以贡献到 $x$。

为了防止数重，我们需要给距离相等的点也安排顺序。最后就是：

+ $t\in(2x-y,y),dis(t,x)=dis(y,x)$：此时 $y$ 不行，因为 $t$ 代替 $y$ 先贡献到 $x$ 了。
+ $dis(2x-y,x)=dis(y,x)$：两端同时到达 $x$，此时我们认为只有左端可以贡献。因此这里 $y$ 不行，但 $y\le x$ 的情况中 $y$ 可以。

设 $d_i$ 为新加边边权，$w_i$ 为链 $1\to i$ 长度。容易把 $dis(t,x)$ 拆成：$t\le x$ 时 $d_t+w_x-w_t$，$t\ge x$ 时 $d_t+w_t-w_x$。区间最小 $dis$ 直接对 $d_t-w_t,d_t+w_t$ 建 ST 表即可。

注意这里 ST 表只对 $k$ 个特殊点建，区间查询仍需一次 `lower_bound` 找边界。总复杂度 $O(n\log^2n)$。

```cpp
using ll = long long;

const int N = 2e5 + 5;

int n,m,q,P[N],D[N];
ll a[N];

struct ST{
	int n; ll st[20][N];
	
	void ins(ll x){ st[0][++n] = x; }
	
	void init(){
		for(int j = 1;j < 20;++j)
			for(int i = 1;i + (1 << j) - 1 <= n;++i)
				st[j][i] = min(st[j - 1][i],st[j - 1][i + (1 << (j - 1))]);
		n = 0;
	}
	
	ll qry(int l,int r){
		l = max(l,1),r = min(r,m);
		if(l > r) return 1e18;
		int i = __lg(r - l + 1);
		return min(st[i][l],st[i][r - (1 << i) + 1]);
	}
} TL,TR;

#define lf(x) lower_bound(P + 1,P + m + 1,x) - P
#define rg(x) upper_bound(P + 1,P + m + 1,x) - P - 1

bool chkL(int x,int y){
	ll v = D[y] + a[y] - a[x];
	if(TL.qry(lf(2 * x - y + 1),rg(x)) + a[x] <= v) return 0;
	if(TR.qry(lf(x),rg(y - 1)) - a[x] <= v) return 0;
	return TL.qry(lf(2 * x - y),rg(2 * x - y)) + a[x] > v;
} 

bool chkR(int x,int y){
	ll v = D[y] + a[x] - a[y];
	if(TR.qry(lf(x),rg(2 * x - y - 1)) - a[x] <= v) return 0;
	if(TL.qry(lf(y + 1),rg(x)) + a[x] <= v) return 0;
	return TR.qry(lf(2 * x - y),rg(2 * x - y)) - a[x] >= v;
} 

int fndL(int y){
	int L = 1,R = y,x;
	while(L < R) x = (L + R) / 2,chkL(x,y) ? R = x : L = x + 1;
	return R;
} 

int fndR(int y){
	int L = y,R = n,x;
	while(L < R) x = (L + R + 1) / 2,chkR(x,y) ? L = x : R = x - 1;
	return L;
}

int main(){
	n = read(),q = read();
	for(int i = 2;i <= n;++i) a[i] = read() + a[i - 1];
	while(q--){
		m = read();
		for(int i = 1;i <= m;++i) P[i] = read(),D[P[i]] = read();
		sort(P + 1,P + m + 1);
		for(int i = 1;i <= m;++i)
			TL.ins(D[P[i]] - a[P[i]]),TR.ins(D[P[i]] + a[P[i]]);
		TL.init(),TR.init();
		ll ans = 0;
		for(int i = 1;i <= m;++i) ans += fndR(P[i]) - fndL(P[i]) + 1;
		printf("%lld\n",ans);
	}
	return 0;
}
```
