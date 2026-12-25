这道题爆搜即可，场切了，细节比较多，但自认为远没有达到紫的难度，大概在青题难度。

# Thoughts：

首先在 $ k $ 进制下由低到高依次考虑每一位，这是一类规模递减的子问题，考虑 **dfs**。

与 $ 10 $ 进制类似的，对于 $ n^\prime = d_{m - 1} d_{m - 2} \cdots d_i $，一定有 $ n^\prime \equiv d_i \pmod k $。

所以将备选的 $ d_i $ 也就是 $ a_i $ 按 $ \!\bmod k $ 的剩余系 $ [0,k) $ 进行分类。

显然当所有低位均已确定之后，当前位可以填的数一定属于同一个剩余系。

**dfs** 的终止条件可以是 $ \exist a_i = n^\prime $，也可以是 $ n^\prime = 0 $，但后者还需要特判 $ n = 0 $ 的情况。

还有一个就是由于 $ a_i $ 可以是负的，所以可能造成无限递归的情况，记忆化剪掉这些无解的情况即可。

# Analyses：

> 总时间复杂度 $ \Theta (\Omega) $，$ \Omega = $ 玄学。
>
> 总空间复杂度 $ \Theta (D \log_K{N}) $。

:::success[Code]

```cpp
/* construct : JUL 19'26 */
/* construct : JUL 22'26 */
// #pragma		GCC		optimize(1)
#include	<iostream>
#include	<vector>
#include	<set>
#define		int		long long
using namespace std;
constexpr int maxk = 1e6+4;
constexpr int maxd = 804;

set<int> vis;
int k, q, d, m, n;
vector<int> a[maxk];

int dfs (int n)
{
	if (vis.count(n))
		return 0;
	vis.emplace(n);
	for (auto i : a[(n % k + k) % k]) if (n == i || dfs ((n - i) / k))
	{
		cout << i;
		if (n != ::n)
			cout << ' ';
		return 1;
	}
	return 0;
}

signed main (void)
{
	// freopen ("C\\d1p2.2-26.in", "r", stdin);
	cin >> k >> q >> d >> m;
	for (int x, i = 1; i <= d; i++)
	{
		cin >> x;
		a[(x % k + k) % k].emplace_back(x);
	}
	while (q--)
	{
		// cerr << "> ";
		cin >> n;
		vis.clear();
		if (dfs (n))
			cout << endl;
		else
			puts ("IMPOSSIBLE");
	}
	return 0;
}
```

:::
