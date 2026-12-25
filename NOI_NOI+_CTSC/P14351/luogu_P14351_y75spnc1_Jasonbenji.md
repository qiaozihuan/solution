# 题解：P14351

## Part Zero：前提记号

原问题等价于 $\{1,2,3,\dots,2n\}$ 这些数两两配对，我们记 $w_i=j$ 表示 $i$ 与 $j$ 配对，并且配对的两个数共同分享同一个颜色 $col_i=col_j$。

每次询问相当于向一个集合 $S$ 加入或删去一个数，并返回操作后集合内不同颜色的数量。

## Part One：分析询问

考虑执行询问 `Query(x)`。我们只改变了 $col_x$，影响不了其他颜色，因此“不同颜色数量”的变化就只和拥有颜色 $col_x$ 的 $x$ 和 $w_x$ 有关。通过一个简单的计数器我们能够知道此时 $x$ 是否在 $S$ 内，但由于不知道 $w_x$ 的取值，我们无法直接得知另一个人是否在 $S$ 内，只能通过询问结果间接推导，即：若值改变了，则说明该颜色是否在 $S$ 内完全由 $x$ 说了算，说明 $w_x$ 还未加入 $S$，即 $w_x\notin S$，否则反之。

## Part Two：一分为二

有了这个观察，我们容易将原序列拆成两个分别包含每种颜色各一次的两个独立序列，即，$i$ 从 $1$ 到 $2n-1$ 依次 `Query(i)`，如果颜色数未改变则 $i$ 为第一次出现，放入一个序列 $a_{[1,n]}$，否则说明之前出现过，此为第二次，放入另一个 $b_{[1,n]}$。对于最后一个 $2n$，不需要再询问，直接加入 $b_{[1,n]}$ 就行（因为它一定是第二次出现）。

于是我们得到了分别包含每个颜色恰好一次的两个序列 $a_{[1,n]},b_{[1,n]}$。并且 $a$ 中的每个元素都已经加入 $S$。

## Part Three：分而治之

现在问题等价于将 $a_{[1,n]}$ 和 $b_{[1,n]}$ 的每个元素分别建立匹配关系。如果能够以线性的代价将它拆成若干个规模减半的同类型子问题就可以在线性对数次操作解决。

由于交互器自适应，你如何打乱 $a$ 的顺序其实不关键，实际上将原问题分为两个子问题等价于在 $a$ 中划分一条线，左侧 $a_{[1,m]}$，右侧 $a_{[m+1,n]}$，我们只是想要将 $b$ 的每个元素准确的划分到与 $a$ 种对应元素相同的一侧。

我们进入这个问题的时候 $a$ 里面每个元素是否在 $S$ 里的状态是固定的。我们可以将左侧的所有元素依次查询一遍，这样 $a$ 就被分成不同状态的左右两侧，递归下去同样满足该条件，且能用于区分与 $b$ 里元素的匹配关系。

我们依次查询 $b$ 里的每个元素，如果查询前后颜色数改变了，就说明与其匹配的是 $a$ 中还未加入 $S$ 一侧当中的一个元素，否则反之。而与 Part Two 类似，在最后一个元素处不需要再查询，而是可以直接通过左右两侧的数的数量去确定。

也就是说，假如取 $m=np$，则该次分治消耗了 $np+n-1$ 次操作。

## Part Four：参数调整

下面考虑如何确定 $p$ 最优。操作次数由递归式给出（$\operatorname{T}(1)=0$）：

$$\operatorname{T}(n)=\operatorname{T}(np)+\operatorname{T}(n-np)+np+n-1$$

存在用数学推导得出的方法，但是显然不是最容易的方法，我们可以采用调参法。

```cpp
#include <bits/stdc++.h>

using namespace std;

constexpr int N = 43000;

int dp[N + 1];

int main() {
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	int n = N;
	dp[1] = 0;
	for (int i = 2; i <= n; i++) {
		int x = i * /*?*/ + 0.5;
		int y = i - x;
		dp[i] = dp[x] + dp[y] + (i + x - 1);
	}
	cout << dp[n] + n * 2 - 1 << '\n';
	return 0;
}
```

在 `?` 处填入一个浮点数 $p$，不断尝试直到输出的值不超过 $1000000$ 即可。或者可以采用三分法，即在外层套一个浮点数三分寻找最低点。最终得出一个合法的 $p=0.38$。

## Part Five：代码实现

```cpp
#include <bits/stdc++.h>

using namespace std;

int Query(int x);
void Answer(int x, int y);

constexpr int N = 43000;

int n, with[N * 2 + 1], now;
int ca, a[N + 1], cb, b[N + 1];
int cp, p[N + 1], cs, s[N + 1];
bool in[N * 2 + 1];

int query(int x) {
	in[x] ^= 1;
	return Query(x);
}

inline void solve(int l, int r) {
	if (l == r)
		return;
	int len = r - l + 1;
	int pre = len * 0.38 + 0.5;
	int mid = l + pre - 1;
	for (int i = l; i <= mid; i++)
		now = query(a[i]);
	for (int i = l; i < r; i++) {
		int nxt = query(b[i]);
		if (now == nxt) {
			if (in[a[l]])
				p[++cp] = b[i];
			else
				s[++cs] = b[i];
		} else {
			if (!in[a[l]])
				p[++cp] = b[i];
			else
				s[++cs] = b[i];
			now = nxt;
		}
	}
	if (cp == pre)
		s[++cs] = b[r];
	else
		p[++cp] = b[r];
	for (int i = l; i <= mid; i++)
		b[i] = p[cp--];
	for (int i = r; i > mid; i--)
		b[i] = s[cs--];
	solve(l, mid);
	solve(mid + 1, r);
}

void Solve(int N) {
	n = N;
	now = 0;
	for (int i = 1; i <= n << 1; i++)
		in[i] = false;
	for (int i = 1; i < n << 1; i++) {
		with[i] = 0;
		int nxt = query(i);
		if (nxt != now) {
			a[++ca] = i;
			now = nxt;
		} else
			b[++cb] = i;
	}
	b[++cb] = n << 1;
	solve(1, n);
	for (int i = 1; i <= n; i++)
		Answer(a[i], b[i]);
}
```
