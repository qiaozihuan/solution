显然要求每个人胜率都为 $\frac{1}{k}$。考虑最大值所在的集合，如果投到最大值就赢了，所以要给他配 $k - 1$ 个当前最小值平衡，这样如果他投到最大值就赢，否则就输。

如果第一个人 $\frac{1}{k}$ 概率赢了，那么就没有再考虑的必要了，否则拥有次大值的人一定要以 $\frac{1}{k - 1}$ 的概率赢，因为 $\frac{1}{k - 1} \times \frac{k - 1}{k} = \frac{1}{k}$ 刚好满足条件。方法同上。

之后一直这么做就行，有解当且仅当 $\frac{k(k + 1)}{2} \le n$。特判 $k = 1$。

```cpp
#include <iostream>
#include <cstring>
#include <algorithm>
#include <vector>
#include <cassert>
using namespace std;

int main()
{
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	
	int k, n;
	cin >> k >> n;vector<int> nums;
	if (k == 1)
	{
		cout << n << ' ';
		for (int i = 1; i <= n; i ++ ) cout << i << ' ';cout << '\n';
	}
	else if (k * (k + 1) / 2 > n) cout << "NO" << '\n';
	else
	{
		int pos = 1;
		for (int i = k; i >= 2; i -- )
		{
			cout << i << ' ';
			for (int j = pos; j <= pos + i - 2; j ++ ) cout << j << ' ';
			cout << n - (k - i) << ' '; cout << '\n';
			pos += i - 1;
		}
		cout << (n - k + 1) - pos + 1 << ' ';
		for (int i = pos; i <= n - k + 1; i ++ ) cout << i << ' ';
		cout << '\n';
	}
	
	return 0;
}
```
