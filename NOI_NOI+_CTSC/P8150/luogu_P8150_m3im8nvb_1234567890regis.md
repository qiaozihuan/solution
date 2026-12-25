模拟赛里最后 $5$ 分钟想到 $n+1$ 正解没写出来，祭。

怎么题解都没有 $\le n+1$ 解法？我来水一发。

讲个笑话：这题是紫，[2026 省选 D2T1](https://www.luogu.com.cn/problem/P15652) 是青。

## 题意

交互，猜数组，保证两两不同。

每次询问给出 $l, r$，它会回答 $\sum\limits_{i=l}^r a_i - \min\limits_{i=l}^r a_i$。

你还可以询问 $i$，它会回答 $a_i$，但这个询问只能用不超过两次。

最多询问 $\color{red}n+1$ 次即可满分。

## 解法

先考虑这个操作有什么性质。记 $f(l, r)=\sum\limits_{i=l}^r a_i - \min\limits_{i=l}^r a_i$。

为了得到 $a_i$，我们自然希望和项消掉，可以想到（分类讨论易证）：

- $f(l, r)-f(l, r-1)=\max(a_r, \min\limits_{i=l}^{r-1} a_i)$

我们很希望 $a_r$ **不是** $a_{l \cdots r}$ 的最小值，这样上面的值就是 $a_r$。更进一步，我们可以希望**全局最小值** $a_{idx}=mn \in \{a_l, \cdots, a_{r-1}\}$。

先找最小值再求值是不能通过的，考虑一起做。考虑 2026 省选 D2T1 解法：区间递归。

初始区间为 $[1, n]$。假设当前递归到区间 $[l, r] \ (l<r)$，递归前我们保证：

- $a_{1 \cdots l-1}$ 已知
- $a_{r+1 \cdots n}$ 已知
- 全局最小值 $a_{idx}$ 的下标 $idx \in [l, r]$

这时候，我们希望转移到 $[l+1, r]$ 或 $[l, r-1]$，就是说我们要找 $a_l$ 或 $a_r$ 中的一个，求出它的值，并且保证它不是全局最小值。

我们计算：

$x=f(l, n)-f(l+1, n)=\max(a_l, \min\limits_{i=l+1}^{n} a_i)$

$y=f(1, r)-f(1, r-1)=\max(a_r, \min\limits_{i=1}^{r-1} a_i)$。

我们发现假如 $x<y$，那么 $r$ 一定不是全局最小值，否则 $x \ge a_l \ge \min\limits_{i=1}^{r-1} a_i=y$ 矛盾，所以 $y=a_r$，这样我们就可以转移到 $[l, r-1]$。

如果 $x>y$ 则 $l$ 同理。

假如 $x=y$，那么容易发现 $a_l$ 与 $a_r$ 中一定有一个是全局最小值，否则 $x=a_l \neq a_r=r$ 矛盾。那么就做完了。此时只需要询问（`get`） $a_l$ 与 $a_r$，确定哪个是全局最小值。不妨设是 $a_l$，那么对 $i \in [l+1, r]$ 运用式子：

$f(1, i)-f(1, i-1)=\max(a_i, \min\limits_{i=1}^{i-1} a_i)=a_i$

即可求出 $a_i$。最后一步是因为 $l<i$ 且 $a_l<a_i$。这样就求出了整个数组，不用继续递归。

这样跑完区间递归，最后一定在全局最小值 $idx$ 左边的数只询问了一次 $f(i, n)$，在 $idx$ 右边的数只询问了一次 $f(1, i)$，总共最多为 $n-1+2=n+1$ 次查询。

## AC Code

注意不要开 `map`/`unordered_map`，会 MLE。

```cpp
#include <iostream>
#include <vector>
#define debug(x) cerr << #x << ": " << x << endl
using namespace std;

long long query(int l, int r);
int get(int k);

vector<int> recover(int n) {
#define int long long
	vector<int> pre(n + 1, -1), suf(n + 1, -1);
	vector<int> a(n + 1, 0);
	auto qrypre = [&](int x) -> long long {
        if (x == 1) return 0ll;
		if (pre[x] != -1) return pre[x];
		return pre[x] = query(1, x);
	};
	auto qrysuf = [&](int x) -> long long {
        if (x == n) return 0ll;
		if (suf[x] != -1) return suf[x];
		return suf[x] = query(x, n);
	};
	int l = 1, r = n;
	while (l < r) {
		long long u = qrypre(r), x = qrypre(r - 1);
		long long v = qrysuf(l), y = qrysuf(l + 1);
		if (u - x != v - y) {
			if (u - x > v - y) {
				a[r] = u - x;
				r--;
			}
			else {
				a[l] = v - y;
				l++;
			}
		}
		else {
			a[l] = get(l), a[r] = get(r);
			if (a[l] < a[r]) {
				for (int i = l + 1; i < r; i++)
					a[i] = qrypre(i) - qrypre(i - 1);
			}
			else {
				for (int i = l + 1; i < r; i++)
					a[i] = qrysuf(i) - qrysuf(i + 1);
			}
			break;
		}
	}
#undef int
	vector<int> vec;
	for (int i = 1; i <= n; i++) vec.push_back(a[i]);
	return vec;
}
```
