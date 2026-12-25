呜呜。我真的是一只很坏的世界机器吗 /wq

基本上明示要在差分数组上考虑了，设深度数组为 $a$，不妨视 $a_0=a_{n+1}=0$，设差分数组 $d_i=a_i-a_{i-1}$，题目的限制也就是 $d_0=0$，$d_i\in\{-1,0,1\}$，且最后 $d$ 的总和为 $a_{n+1}=0$，并且全程不能凸出地表，也就是说前缀和恒 $\ge 0$。

我去这不是括号序列吗，把 $1$ 看成左括号，$-1$ 看成右括号，$0$ 就是啥也不放，现在就变成要选一些位置放括号，要求括号串合法，权值为所有左括号位置的 $p$ 后缀和 $-$ 所有右括号位置的 $p$ 后缀和。

这是经典的价值反悔贪心问题，具体地说，开一个大根堆 $Q$ 存能作为左括号的权值，对于当前扫到的 $s_i$，如果堆顶 $>s_i$ 说明有利可图，答案加上 $\max Q-s_i$，同时弹出堆顶；为了留有反悔的余地，由于 $(\max Q-s_i)+(s_i-s_j)=\max Q-s_j$，还要把 $s_i$ 放入 $Q$ 中。同时 $i$ 这个位置本来也就能作为左括号，因此要再把 $s_i$ 放入 $Q$ 一次。

注意 $i$ 的循环范围是 $1\sim n+1$，因为位置 $n+1$ 本身可以作为免费的右括号。

时间复杂度 $\mathcal O(n\log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N = 2.5e5 + 5;
int n, s[N], ans; priority_queue<int> Q;
signed main() {
	ios::sync_with_stdio(0), cin.tie(0);
	cin >> n;
	for (int i = 1; i <= n; i++) cin >> s[i];
	for (int i = n; i; i--) s[i] += s[i + 1];
	for (int i = 1; i <= n + 1; i++) {
		if (Q.size() && Q.top() > s[i]) ans += Q.top() - s[i], Q.pop(), Q.push(s[i]);
		Q.push(s[i]);
	}
	cout << ans;
}
```
