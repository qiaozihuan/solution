直接观察样例。

好吧，这样例怎么一点用都没有，甚至还不能轻易看懂。

经过一些思考🤔，我们想到如果投出 $n$，就不用再考虑其他骰子的点数，因为此时我们是必胜的。

利用这一点，我们再为带有 $n$ 的这颗骰子分配最小的 $k - 1$ 个数。容易想到这颗骰子的获胜概率率是 $\frac{1}{k}$，当且仅当投出 $n$ 时可以获胜。

类似的，将 $n - 1$ 与当前最小的 $k - 2$ 个数给第二颗骰子。当且仅当第一颗骰子不投出 $n$，且这颗骰子投出 $n - 1$ 可以用它获胜。概率是 $\frac{k - 1}{k} \times \frac{1}{k - 1} = \frac{1}{k}$。

以此类推，构造出前 $k - 1$ 颗骰子，第 $k$ 颗骰子自然被分配到最后剩下的所有数。由于前面的骰子胜率都是 $\frac{1}{k}$，第 $k$ 颗的胜率为 $1 - \frac{k - 1}{k} = \frac{1}{k}$。这也就达到了题目的要求。

这一方案需要的总面数是 $\sum_{i = 1}^{k}i = \frac{k(k + 1)}{2}$，即 $n < \frac{k(k + 1)}{2}$ 时无解。

::::info[代码]
```
#include <bits/stdc++.h>
#define ll long long
using namespace std;
ll k, n, pos;
signed main()
{
	cin >> k >> n;
	if (n < k * (k + 1) / 2)
	{
		cout << "NO";
		return 0;
	}
	for (int i = 1, j = n, p = k; i <= k - 1; i++, j--, p--)
	{
		cout << p << " ";
		for (int f = 1; f <= p - 1; f++)
		{
			pos++;
			cout << pos << " ";
		}
		cout << j << "\n";
	}
	cout << n - k * (k + 1) / 2 + 1 << " ";
	for (int j = pos + 1; j <= n - k + 1; j++)
	{
		cout << j << " ";
	}
	return 0;
}

```
::::
