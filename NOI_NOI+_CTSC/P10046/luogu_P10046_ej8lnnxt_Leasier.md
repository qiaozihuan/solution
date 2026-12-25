~~拒绝反悔贪心，从我做起。~~

------------

设最终走的哈密顿回路为 $p_1 \to p_2 \to \cdots \to p_n \to p_1$。

首先我们可以把绝对值拆开，变成 $\max(a_{p_i} - b_{p_{i \bmod n + 1}}, b_{p_{i \bmod n + 1}} - a_{p_i})$，即我们要让相邻的 $a, b$ 一正一负**匹配**。

考虑建两个点 $S, T$。当 $a_i$ 贡献为正则从 $S$ 连出一条边，否则向 $S$ 连入一条边；当 $b_i$ 贡献为正则从 $T$ 连出一条边，否则向 $T$ 连入一条边。

首先特判欧拉回路是一个自环的情况：此时答案为 $|\displaystyle\sum_{i  = 1}^n (a_i - b_i)|$。

否则，考虑一个 $i$ 对应 $a_i, b_i$ 的正负性对 $S$ 的入度减出度的影响：

- $(+, +)$：$\Delta = 1$。
- $(+, -) / (-, +)$：$\Delta = 0$。
- $(-, -)$：$\Delta = -1$。

于是问题变为：

- 有 $n$ 类物品，每类有权值为 $1, 0, -1$ 的三个物品，从每类物品中选一个，使得权值之和为 $0$，且贡献之和最大。

至此，一个直接的想法是 $O(n^2)$ 背包。

在此基础上的一个经典做法是随机打乱后钦定前缀权值之和 $O(\sqrt{n})$ 来做背包，时间复杂度为 $O(n \sqrt{n})$。

还有一种想法是，考虑把物品分为权值为 $\pm 1$ 的两类，不难发现此时答案关于它们选的数量是**凸**的，于是二分数量后跑 [[AGC018C] Coins](https://www.luogu.com.cn/problem/AT_agc018_c) check 即可。

时间复杂度为 $O(n \log^2 n)$。

代码：
```cpp
#include <iostream>
#include <algorithm>
#include <queue>
#include <vector>
#include <cstdlib>

using namespace std;

typedef long long ll;

typedef struct {
	int a;
	ll b;
} Node;

int a[100007], b[100007];
ll pre[100007], suf[100007];
Node c[100007];
priority_queue<int, vector<int>, greater<int> > q1;
priority_queue<ll, vector<ll>, greater<ll> > q2;

bool operator <(const Node a, const Node b){
	return a.a - a.b > b.a - b.b;
}

inline ll check(int n, int k){
	if (k == 0 || k * 2 > n) return 0x8000000000000000ll;
	ll cur = 0, ans = 0x8000000000000000ll;
	while (!q1.empty()) q1.pop();
	for (int i = 1; i <= n; i++){
		cur += c[i].a;
		q1.push(c[i].a);
		if (i > k){
			cur -= q1.top();
			q1.pop();
		}
		pre[i] = cur;
	}
	cur = 0;
	while (!q2.empty()) q2.pop();
	for (int i = n; i >= 1; i--){
		cur += c[i].b;
		q2.push(c[i].b);
		if (i + k <= n){
			cur -= q2.top();
			q2.pop();
		}
		suf[i] = cur;
	}
	for (int i = k; i + k <= n; i++){
		ans = max(ans, pre[i] + suf[i + 1]);
	}
	return ans;
}

int main(){
	int n, l = 0, r, pos;
	ll sum1 = 0, sum2 = 0;
    cin >> n;
	r = n / 2;
	for (int i = 1; i <= n; i++){
		int p, q;
		cin >> a[i] >> b[i];
		p = a[i] - b[i];
		sum1 += p;
		p = abs(p);
		sum2 += p;
		q = a[i] + b[i];
		c[i].a = q - p;
		c[i].b = -(ll)q - p;
	}
	sort(c + 1, c + n + 1);
	while (l <= r){
		int mid = (l + r) >> 1;
		if (check(n, mid) >= check(n, mid + 1)){
			r = mid - 1;
			pos = mid;
		} else {
			l = mid + 1;
		}
	}
	cout << max(llabs(sum1), check(n, pos) + sum2);
	return 0;
}
```
