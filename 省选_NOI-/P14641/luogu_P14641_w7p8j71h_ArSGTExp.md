我们如果忽略 $0 \leq x < n$ 这条限制那么你很容易可以得到一个做法：我们先把一个点设置为 $0$，然后对于每次操作对方赋值 $a_i = x$，我们随意抓一个没有赋值的 $a_j$ 让它变成 $-\frac{xn^i}{n^j}$（显然一定可以完成操作且不会使用 $-1$）。这个东西可以做 Sub3。

加上限制推广，我们考虑对于每个点遍历一遍所有剩余位置尝试填入一个小于 $n$ 的数值，但是你面临的两个问题是，首先你不一定每次可以填进去，第二你时间爆了。

这告诉我们暴力的做是不行的，但是由于现在的处理手法极度暴力，我们可以尝试思考更优雅的结构。

有一个很好的事情是我们知道中心点 $\frac{p - 1}{2}$ 的 $n^i \equiv \pm 1 \pmod p$（由 $n^{p - 1} \equiv 1 \pmod p$ 得出）。

我们对着这个，考虑配对 $i$ 和 $i + \frac{p - 1}{2}$。这时显然需要一开始干掉的位置就是 $p - 1$。

- $n^{\frac{p - 1}{2}} \equiv 1 \pmod p$

此时假设对面送了个 $i$，我们的对应位置是 $j$，填入 $y$。我们得到的一对的和是 $n^{\min(i, j)} (x + y)$ 最开始想要的是配 $0$，但由于 $p - x$ 不一定 $\in [0, n - 1]$ 你就倒闭了，填入其它一些东西又没什么意义。此时唯一可能有希望的方向是填入 $n - 1 - x$。你发现最后你得到的是一个 $(n - 1)$ 倍的等比数列求和 $\frac{n^{\frac{p - 1}{2}} - 1}{n - 1}$，得到的就是 $0$。

- $n^{\frac{p - 1}{2}} \equiv -1 \pmod p$

此时显然你给对面的数无脑填 $x$ 就赢了。

如果 $p = 2$ 那么 $n = 1$ 第一步就赢了，所以不特别处理。

```cpp
#include <iostream>
#define int long long
using namespace std;
int qp(int d, int z, int p) {
	if(z == 0) return 1;
	int t = qp(d, z >> 1, p);
	if(z & 1) return (((t * t) % p) * d) % p;
	return (t * t) % p;
}
signed main() {
	int p, n;
	cin >> p >> n;
	cout << p - 1 << " 0" << endl;
	if(qp(n, (p - 1) >> 1, p) == 1) {
		for(int i = 0; i <= p - 1; i += 2) {
			int ps, x;
			cin >> ps >> x;
			if(ps >= ((p - 1) >> 1)) ps -= (p - 1) >> 1;
			else ps += (p - 1) >> 1;
			cout << ps << ' ' << n - 1 - x << endl;
		}
	}
	else {
		for(int i = 0; i < p - 1; i += 2) {
			int ps, x;
			cin >> ps >> x;
			if(ps >= ((p - 1) >> 1)) ps -= (p - 1) >> 1;
			else ps += (p - 1) >> 1;
			cout << ps << ' ' << x << endl;
		}
	}
	return 0;
}
```
