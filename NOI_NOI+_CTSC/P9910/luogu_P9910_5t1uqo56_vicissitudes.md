学 DS(数据结构) 真的会学傻。

# 计算贡献

我们考虑一对数 $i$，$j$ 什么时候对答案有贡献。

发现要满足 $i < j \wedge a_i > a_j$ 并且 $j$ 为 $\arg \min[j, n]$，即后缀最小值。

我们维护出所有的后缀最小值的集合 $S$，那么答案即为 $\sum_{i \in U, j \in S} [a_i > a_j \wedge i < j]$。其中 $U$ 为全集，$S$ 为后缀最小值集合。

每丢一个数进入 $S$，就要询问一次。所以是一个多次的二维数点问题。用树套树可以在线解决。

当然，如果 $i > j$ 那么一定有 $a_i > a_j$。所以容斥一下，式子变为 $\sum_{i \in A, j \in S} ([a_i > a_j] - [i > j])$。其中 $A = \complement_U S$。

至于如何维护 $S$，发现 $i$ 在 $S$ 里的时间是个区间。加入 $S$ 的时间为他后面比他小的数的删除时间的最大值。直到他被删。这个可以用一个树状数组维护。

# 维护集合

对于新加入 $S$ 的数 $j$，我们计算他对 $A$ 的贡献：

$$ans += \sum_{i \in A, j \in S} ([a_i > a_j] - [i > j])$$

注意到如果 $i$ 和 $j$ 如果都属于 $S$，则不会产生贡献，所以只考虑对 $A$ 的贡献即可。

对于被删除的数 $j$，我们分讨一下。

* $j \in S$，此时我们把他对 $A$ 的贡献减掉。


$$ans -= \sum_{i \in A, j \in S} ([a_i > a_j] - [i > j])$$

* $j \notin S$，此时我们把他对 $S$ 里的数的贡献减掉。

这里的方式同加入的贡献一样，同样会容斥一下。

$$ans -= \sum_{j \in A, i \in S} ([a_j > a_i] - [j > i])$$

注意下标。

我们需要知道 $S$ 和 $A$ 中 $a_i$ 和 $i$ 的信息，开 $4$ 棵树状数组维护即可。

$5$ 棵树状数组，时间 $O(n\log n + q\log n)$。

细节有点多。

```cpp
#include <bits/stdc++.h>
#define ll long long

using namespace std;

const int N = 2e5 + 10, M = 450;

ll a[N], x[N], del[N], add[N];

vector<int> in[N], out[N];

struct bit_tree {
	ll c[N], n;
	void init(int x) {
		n = x;
	} 
	void admax(int x, ll v) {
		for(; x <= n; x += x & -x) c[x] = max(c[x], v);
	}
	ll askmax(ll x) {
		ll res = 0;
		for(; x; x -= x & -x) res = max(res, c[x]);
		return res;
	}
	void adval(int x, int v) {
		for(; x <= n; x += x & -x) c[x] += v;
	}
	int askval(int x) {
		int res = 0;
		for(; x; x -= x & -x) res += c[x];
		return res;
	}
} tr, sa, si, aa, ai;

int vis[N];

int main() {
  	freopen("dizalo.in", "r", stdin);
  	freopen("dizalo.out", "w", stdout);
	int n, q;
	cin >> n >> q;
	for(int i = 1; i <= n; i ++) cin >> a[i];
	for(int i = 1; i <= q; i ++) {
		cin >> x[i];
		del[x[i]] = i;
	}
	for(int i = 1; i <= n; i ++) {
		if(!del[i]) del[i] = n + 1;//记录删除时间 
	}
	tr.init(n);
	sa.init(n), si.init(n);
	aa.init(n), ai.init(n);//预处理 
	for(int i = n; i >= 1; i --) {
		add[i] = tr.askmax(a[i]);
		tr.admax(a[i], del[i]);
		in[add[i]].push_back(i);
		out[del[i]].push_back(i);//处理加入 S 的时间 
		aa.adval(a[i], 1);
		ai.adval(i, 1);//将这个数放入 A 的集合中 
	}
	ll ans = n;
	for(int i = 0; i <= q; i ++) {
		for(int j : out[i]) {
			ans --;
			if(vis[j] == 1) {//在集合 S 中，减去贡献 
				ans -= aa.askval(n) - aa.askval(a[j]);
				ans += ai.askval(n) - ai.askval(j);
				vis[j] = -1;
				sa.adval(a[j], -1);
				si.adval(j, -1);
			} else {//不在集合 S 中，减去对 S 的贡献 
				ans -= sa.askval(a[j]);
				ans += si.askval(j);
				aa.adval(a[j], -1);
				ai.adval(j, -1); 
				vis[j] = -1;
			}
		}
		for(int j : in[i]) {//加入集合 S 中，计算贡献 
			if(vis[j] == -1) continue;//如果已经被删除，不管 
			aa.adval(a[j], -1);
			ai.adval(j, -1);
			sa.adval(a[j], 1);
			si.adval(j, 1);
			vis[j] = 1;
			ans += aa.askval(n) - aa.askval(a[j]);
			ans -= ai.askval(n) - ai.askval(j);
		}
		cout << ans << " ";
	}
	return 0;
}
```
