何移位。

我们考察一个 $4.236^n\log L$ 的暴力做法：预处理一层的每一种独立集，设 $dp_{i,j}$ 为第 $i$ 层为第 $j$ 个独立集的方案数。矩乘即可。

考虑优化状态。是不是独立集只和上下两个的交有关，因此一个循环移位等价类一定 $dp$ 值相同。打个表发现循环移位等价类只有 $211$ 种。这个转移就相当于把暴力的一个等价类里的压到一起，其系数也应该是这个等价类的转移系数之和。把每个等价类挂在其最小的数上是有道理的实现。

随便写跑的飞快。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define M 998244353
int n, k;

inline int roll(int m) {
	int res = m >> 1;
	if (m & 1)
		res |= (1 << (k - 1));
	return res;
}
set<int> unq[1 << 17];
int mnv[1 << 17], b[1 << 17], cnt, res, tot;

struct mat {
	int a[222][222];
	mat() {
		memset(a, 0, sizeof(a));
	}
	void clr() {
		for (int i = 0; i < cnt; i++)
			a[i][i] = 1;
	}
	int *operator [](int x) {
		return a[x];
	}
};

mat operator *(const mat &l, const mat &r) {
	mat res;
	for (int i = 0; i < cnt; i++)
		for (int j = 0; j < cnt; j++)
			for (int k = 0; k < cnt; k++)
				(res.a[i][k] += l.a[i][j] * r.a[j][k]) %= M;
	return res;
}

mat pw(mat a, int t) {
	mat res;
	res.clr();
	for (int i = 0; i < 60; i++) {

		if (t & (1ll << i))
			res = res * a;
		a = a * a;
	}
	return res;
}

main() {
	cin >> n >> k;
	for (int i = 0; i < (1 << k); i++) {
		if ((i & 1) && (i & (1 << (k - 1))))
			continue;
		if (i & (i << 1))
			continue;
		if (i & (i >> 1))
			continue;
		int r = i;
		for (int j = 0; j <= k; j++)
			unq[i].insert(r), r = roll(r);
		mnv[i] = *unq[i].begin(), tot++;
		if (mnv[i] == i)
			b[cnt++] = i;
	}
	if (n == 1) {
		cout << tot;
		return 0;
	}
	mat T;
	for (int i = 0; i < cnt; i++)
		for (int j = 0; j < cnt; j++)
			for (int k : unq[b[j]])
				T.a[i][j] += !(b[i] & k);
	T = pw(T, n - 1);
	for (int i = 0; i < cnt; i++) {
		int col = 0;
		for (int j = 0; j < cnt; j++)
			col += T.a[i][j];
		res += col % M * unq[b[i]].size();
	}
	cout << res % M;
}
```
