**考察：哈希。**

一开始写了线段树，没想到用哈希。

发现维度之间互不影响，于是可以转化为两个一维做。

那么以 $X$ 这一维为例。

问题变成了，给定一些区间 $[l,r]$。对于每个区间，可以选择保留或替换为 $[0,l)\cup(r,X]$。求所有区间的交的最大值。

我们离散化，考虑其中的小区间，也就是不含端点的区间。

假若有集合 $S$ 包含了其中的一些小区间，且想要让他们的长度之和作为这一维的答案，当且仅当存在区间集合 $A,B$，满足 $A\cup B$ 为全集且 $\forall x \isin S$ 不被 $A$ 中的区间包含，而被 $B$ 中的区间包含。因为如果成立，直接将 $A$ 中的区间取反即可。

换句话说，$S$ 中的所有小区间被这 $n$ 个区间的包含情况一致，才能合并。

使用异或哈希维护可以做到 $O(n)$。

::::success[代码]
``` cpp line-numbers
#include<bits/stdc++.h>
#define endl '\n'
// #define MSOD

using namespace std;
using ll = long long;
using ull = unsigned long long;

mt19937_64 rd(time(0));

const int N = 5e5 + 5;

int n, X, Y;
ll ansx, ansy;
ull pre[N * 2];
vector<pair<int, int>> vx, vy;
unordered_map<ull, ll> mp;
void TEST() {
	cin>>n>>X>>Y;
	for(int i = 1 ; i <= n ; i ++) {
		int a, b, c, d;
		cin>>a>>b>>c>>d;
		vx.emplace_back(a, c);
		vy.emplace_back(b, d);
	}
	vx.emplace_back(0, X);
	vy.emplace_back(0, Y);
	vector<int> p;
	for(auto [l, r] : vx) p.push_back(l), p.push_back(r);
	sort(begin(p), end(p), less<int>());
	p.erase(unique(begin(p), end(p)), end(p));
	for(auto [l, r] : vx) {
		int L = lower_bound(begin(p), end(p), l) - begin(p);
		int R = lower_bound(begin(p), end(p), r) - begin(p);
		ull tmp = rd();
		pre[L] ^= tmp, pre[R] ^= tmp;
	}
	ull now = 0;
	for(int i = 0 ; i < (int)p.size() - 1 ; i ++) {
		now ^= pre[i];
		mp[now] += p[i + 1] - p[i];
		ansx = max(ansx, mp[now]);
	}
	memset(pre, 0, sizeof pre);
	p.clear();
	mp.clear();
	for(auto [l, r] : vy) p.push_back(l), p.push_back(r);
	sort(begin(p), end(p), less<int>());
	p.erase(unique(begin(p), end(p)), end(p));
	for(auto [l, r] : vy) {
		int L = lower_bound(begin(p), end(p), l) - begin(p);
		int R = lower_bound(begin(p), end(p), r) - begin(p);
		ll tmp = rd();
		pre[L] ^= tmp, pre[R] ^= tmp;
	}
	now = 0;
	for(int i = 0 ; i < (int)p.size() - 1 ; i ++) {
		now ^= pre[i];
		mp[now] += p[i + 1] - p[i];
		ansy = max(ansy, mp[now]);
	}
	cout<<ansx * ansy<<endl;
	return;
}

signed main() {
	ios::sync_with_stdio(false), cout.tie(0), cin.tie(0);
	int TC = 1;
#ifdef MSOD
	cin>>TC;
#endif
	while(TC --) TEST();
	return 0;
}
```
::::
