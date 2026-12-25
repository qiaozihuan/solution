被放在了 **NOIP 模拟赛 T1**，赛时没注意这个序列的生成方式，写了一个不基于随机的单 $\log$ 做法，虽然好像跑得很慢。

对于题目中给的式子，$\max$ 的部分和 $\min$ 的部分其实并没有本质区别，我们只考虑 $\max$ 的部分怎么计算，$\min$ 的部分其实是对称的，也就是要求：

$$
\sum_{l\in[l_1,r_1]}\sum_{r\in[l_2,r_2]}\max_{i=l}^r a_i
$$
首先特判掉答案为 $0$ 的询问，这是平凡的。

考虑一个弱化问题：假如限制是 $l,r\in[l_1,r_1]$，也就是限制 $l,r$ 在一个区间内，那么就相当于是询问这个区间内所有子区间的最大值之和。这个问题是相对经典的，考虑扫描线。枚举右端点 $r$，则对于任意左端点 $l$ 配合单调栈+线段树区间覆盖可以维护出 $[l,r]$ 的最大值，我们发现固定右端点为 $r$ 的答案就是 $\forall p\in[l,r]$，$[p,r]$ 的最大值之和，体现在线段树上就相当于询问一个区间和。那询问所有子区间呢？不难发现相当于是询问一个区间历史版本和，如果你做过 NOIP2022 的 T4 对这一步应该非常熟悉。

现在的问题和上面的其实区别不大，我们考虑差分成上面的问题，然后一样离线下来跑扫描线，具体地需要对询问区间关系分一下类。

- 如果询问的区间满足 $l_1\le l_2\le r_1\le r_2$，那么贡献为：$[l_1,r_2]$ 所有子区间的最大值之和，减去 $[l_1,l_2)$ 所有子区间的最大值之和，再减去 $(r_1,r_2]$ 所有子区间的最大值之和。
- 如果询问的区间满足 $l_1\le l_2\le r_2\le r_1$，那么贡献为：$[l_1,r_2]$ 所有子区间的最大值之和，减去 $[l_1,l_2)$ 所有子区间的最大值之和。

以上两种情况都是两个区间有交的情况，对于无交的情况（即 $l_1\le r_1<l_2\le r_2$，如下图），我们发现好像不太能按照上面方式差分。

![](https://cdn.luogu.com.cn/upload/image_hosting/px7z6b3l.png)

如果我们继续按照上述的方式扫描线，我们发现这个询问的答案应该是：

- 当扫描的右端点 $r\in[l_2,r_2]$ 时，对答案产生区间 $[l_1,r_1]$ 的历史版本和的贡献。

我们又注意到，历史和对右端点也是可差分的，所以这种询问我们应该计算：

- 右端点扫到 $r_2$ 时区间 $[l_1,r_1]$ 的历史版本和，减去右端点扫到 $l_2-1$ 时区间 $[l_1,r_1]$ 的历史版本和。

所以直接分情况将每种询问拆开，离线后扫描线即可。

扫描线时需要配合单调栈，线段树支持区间覆盖、询问区间历史和，如果你不会维护这个可以写成矩阵乘法然后拆出非常数项。

时间复杂度 $O((n+q)\log n)$，这里 $n$ 为序列长度，$q$ 为询问个数。

```cpp
#include<bits/stdc++.h>
#define int long long
#define For(i, a, b) for(int i = (a); i <= (b); i++)
#define Rof(i, a, b) for(int i = (a); i >= (b); i--)
#define deb(x) cerr << #x"=" << x << '\n';
using namespace std;
const int N = 1e5 + 5, mod = 1e9;
int n = 1e5, q, a[N], ans1[N], ans2[N];
vector<array<int, 4>> vec[N];  //l r w id
int qpow(int x, int y){
	int res = 1;
	while(y){
		if(y & 1) res = res * x % mod;
		x = x * x % mod; y /= 2;
	}
	return res;
}
struct node{
	int sum, hsum, len;
}tr[N << 2];
struct tag{
	int t1, t2, t3, t4;
	bool empty(){return t1 == 1 && !t2 && !t3 && !t4;}
}tg[N << 2];
#define ls now << 1
#define rs now << 1 | 1
void pushup(int now){
	tr[now].sum = tr[ls].sum + tr[rs].sum;
	tr[now].hsum = tr[ls].hsum + tr[rs].hsum;
	tr[now].len = tr[ls].len + tr[rs].len;
}
void build(int l, int r, int now){
	tr[now].len = r - l + 1;
	tr[now].sum = tr[now].hsum = 0;
	tg[now] = {1, 0, 0, 0};
	if(l == r) return;
	int mid = (l + r) >> 1;
	build(l, mid, ls); build(mid + 1, r, rs);
}
tag merge(tag a, tag b){
	tag c;
	c.t1 = a.t1 * b.t1;
	c.t2 = a.t1 * b.t2 + a.t2;
	c.t3 = a.t3 * b.t1 + b.t3;
	c.t4 = a.t3 * b.t2 + a.t4 + b.t4;
	return c;
}
node mul(node a, tag b){
	node c;
	c.sum = a.sum * b.t1 + a.len * b.t3;
	c.hsum = a.sum * b.t2 + a.hsum + a.len * b.t4;
	c.len = a.len;
	return c;
}
void pushdown(int now){
	if(!tg[now].empty()){
		tr[ls] = mul(tr[ls], tg[now]);
		tg[ls] = merge(tg[ls], tg[now]);
		tr[rs] = mul(tr[rs], tg[now]);
		tg[rs] = merge(tg[rs], tg[now]);
		tg[now] = {1, 0, 0, 0};
	}
}
void modify(int x, int y, tag w, int l, int r, int now){
	if(x <= l && r <= y){
		tr[now] = mul(tr[now], w);
		tg[now] = merge(tg[now], w);
		return;
	}
	pushdown(now); int mid = (l + r) >> 1;
	if(x <= mid) modify(x, y, w, l, mid, ls);
	if(y > mid) modify(x, y, w, mid + 1, r, rs);
	pushup(now);
}
int query(int x, int y, int l, int r, int now){
	if(x <= l && r <= y) return tr[now].hsum;
	pushdown(now); int mid = (l + r) >> 1, ans = 0;
	if(x <= mid) ans += query(x, y, l, mid, ls);
	if(y > mid) ans += query(x, y, mid + 1, r, rs);
	return ans;
}
#undef ls
#undef rs
int top, st[N];
void solve_mx(){
	st[top = 0] = 0;
	build(1, n, 1);
	For(i, 1, n){
		while(top && a[st[top]] < a[i]) top--;
		modify(st[top] + 1, i, {0, 0, a[i], 0}, 1, n, 1);
		modify(1, n, {1, 1, 0, 0}, 1, n, 1);
		st[++top] = i;
		for(auto [l, r, w, id] : vec[i]) ans1[id] += w * query(l, r, 1, n, 1);
	}
}
void solve_mn(){
	st[top = 0] = 0;
	build(1, n, 1);
	For(i, 1, n){
		while(top && a[st[top]] > a[i]) top--;
		modify(st[top] + 1, i, {0, 0, a[i], 0}, 1, n, 1);
		modify(1, n, {1, 1, 0, 0}, 1, n, 1);
		st[++top] = i;
		for(auto [l, r, w, id] : vec[i]) ans2[id] += w * query(l, r, 1, n, 1);		
	}
}
void Solve(){
	cin >> q;
	For(i, 1, n) a[i] = qpow(1023, i) ^ qpow(1025, i);
	For(i, 1, q){
		int l1, r1, l2, r2;
		cin >> l1 >> r1 >> l2 >> r2;
		l2 = max(l2, l1); if(l2 > r2) continue;
		if(l2 > r1){  //case1：无交
			vec[r2].push_back({l1, r1, 1, i});
			vec[l2 - 1].push_back({l1, r1, -1, i});
		}
		else{  //case2：相交
			vec[r2].push_back({l1, r2, 1, i});
			if(r2 > r1) vec[r2].push_back({r1 + 1, r2, -1, i});
			if(l2 > l1) vec[l2 - 1].push_back({l1, l2 - 1, -1, i});
		}
	}
	solve_mx(); solve_mn();
	For(i, 1, q) cout << ans1[i] - ans2[i] << '\n';
}
signed main(){
	// freopen("meteor.in", "r", stdin);
	// freopen("meteor.out", "w", stdout);
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int T = 1; //cin >> T;
	while(T--) Solve();
	return 0;
}
```
