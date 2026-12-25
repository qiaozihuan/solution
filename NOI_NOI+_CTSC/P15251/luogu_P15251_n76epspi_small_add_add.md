~~嘤嘤嘤掉橙了赶紧发片题解~~

首先由于 $V\leq 1e4$ , 所以很容易想到检查一个数是否自由，我们其实只用检查 $1-100$ 中有没有数的平方整除它。

又因为后面有单点修改和区间查询，所以考虑用 $100$ 个树状数组维护被 $1^2-100^2$ 整除的数的个数前缀和。

(听起来空间复杂度有点吓人，但其实开的下)。修改非常简单，看下面代码就行。

最后查询时，我们考虑容斥，新开一个数组 $cnt$ ，**先令 $cnt[i]$ 表示在当先被查询区间内随意选出两个数，他们的 $\gcd$ 有 $i^2$ 的组数**。

显然，如果 $[l,r]$ 内有 $t$ 个数被 $i^2$ 整除，$cnt[i]=t \times (t+1)/2$ 。

当然这时 $cnt$ 所表示的集合之间有重复，我们考虑 **再令 $cnt[i]$ 表示只被 $i^2$ 整除的组数**。$cnt[i]$ 会和哪些集合发生重复？

显然是 $cnt[i\times j] (j>1)$，考虑如何转移。我们假设所有 $cnt[j](j>i)$ 都已经处理完毕  (不用担心这样假设实现不了，实际上就是换个计算顺序的事)，所以新的 $cnt[i]=cnt[i]- \sum cnt[i\times j](j>1)$ 。

最后的答案就是：总组数 $len\times (len+1)/ 2)$ 减去 不是自由数的组数 $\sum cnt[i]$。其中 $len$ 表示区间长度。时间复杂度严格小于 $O(KN \log N+M(K \log N+K^2))$，$K=100$。


::::success[Code]{open}
```cpp
#include<bits/stdc++.h>
#define lowbit(x) ((x)&-(x))
#define int long long
using namespace std;
int const N = 3e5+5;
int const K = 205;
int n, m;
struct TreeArray {
	int a[N];
	void add(int i, int c) {
		a[i] += c;
		int x = i;
		while (x + lowbit(x) <= n) {
			x += lowbit(x);
			a[x] += c;
		}
	}
	int query(int x, int y) {
		int cntx = a[x - 1], cnty = a[y];
		while (y - lowbit(y) >= 1) {
			y -= lowbit(y);
			cnty += a[y];
		}
		x--;
		while (x - lowbit(x) >= 1) {
			x -= lowbit(x);
			cntx += a[x];
		}
		return cnty - cntx;
	}
} tr[K];
int w[N], cnt[K];
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cin >> n >> m;
	for (int i = 1; i <= n; i++) {
		cin >> w[i];
		for (int j = 2; j <= 100; j++)
			if (w[i] % (j * j) == 0)
				tr[j].add(i, 1);
	}
	while (m--) {
		char op;
		cin >> op;
		if (op == 'U') {
			int i, x;
			cin >> i >> x;
			for (int j = 2; j <= 100; j++)
				if (w[i] % (j * j) == 0)
					tr[j].add(i, -1);
			w[i] = x;
			for (int j = 2; j <= 100; j++)
				if (w[i] % (j * j) == 0)
					tr[j].add(i, 1);
		} else if (op == 'Q') {
			int l, r;
			cin >> l >> r;
			for (int i = 2; i <= 100; i++) {
				int tmp = tr[i].query(l, r);
				cnt[i] = tmp * (tmp + 1) / 2;
			}
			for (int i = 100; i >= 2; i--)
				for (int j = 2; i * j <= 100; j++)
					cnt[i] -= cnt[i * j];
			int ans = 0;
			for (int i = 2; i <= 100; i++)
				ans += cnt[i];
			int len=r-l+1;
			ans=len*(len+1)/2-ans;
			cout << ans << '\n';
		}
	}
	return 0;
}
```
