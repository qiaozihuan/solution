简单题，难度在于如何读懂这个翻译后的题面。

为了以防你没看懂来读题解，明确以下两个事实。

- 两个 Puyo 组成的对只是下落的时候要一起下落，但是并没有粘连在一起。

- 操作过程中的 **Puyo 可以在边界以外，但是最终状态外面不能留有 Puyo**。

有了这两个东西就好做了。由于题目保证有解，于是不需要考虑最终状态不合法的情况。

考虑操作过程中我们上面的构造一般不会影响下面的构造，于是考虑自底向上操作。

考虑一个通解，我们在一列上放一个 A 再放 $5$ 个 B 就可以不影响下方构造的同时得到一个 A，于是对每一个位置都做一遍即可。

但是这样每个位置需要三次操作，共计 $3NM=1200$ 次操作，显然爆炸了。

考虑上面那个构造过于铺张浪费了。发现我们进行上述构造的过程中，列与列之间是无关的。于是我们考虑单独一列的情况。

不难发现，自底向上构造的过程中，如果剩余高度 $>1$，那么对于这个位置和上面的位置可以单独用一个 Puyo 对解决。这样，一列只需要一次通解就可以了。

扩展到多列的时候也是同理，只不过仍然需要注意自底向上构造，注意一下同行构造时候先构造通解再构造对子的情况，这样可以防止通解把对子消了。

那么现在重新算一下。平均下来，一列只有一个通解，其他的一次操作可以解决两个位置，总共大约为 $\frac{N(M-1)}{2}+3M=240$ 次操作。


```cpp
#include <bits/stdc++.h>
using namespace std;
int n, m, k;
int mp[30][30];
list<tuple<int, int, int, int>> ans, f, g;
int c;
int main()
{
	cin >> n >> m >> k;
	for (int i = 1; i <= n; i++)
		for (int j = 1; j <= m; j++)
			cin >> mp[i][j];
	for (int i = n; i; i -= 2)
	{
		f.clear(), g.clear();
		for (int j = 1; j <= m; j++)
			if (mp[i][j])
				if (mp[i - 1][j]) g.emplace_back(1, j, mp[i - 1][j], mp[i][j]);
				else c = (mp[i][j] == 1 ? 2 : 1), f.emplace_back(1, j, c, mp[i][j]), f.emplace_back(1, j, c, c), f.emplace_back(1, j, c, c);
		ans.splice(ans.end(), f);
		ans.splice(ans.end(), g);
	}
	cout << ans.size() << '\n';
	for (auto [a, b, c, d] : ans) cout << a << ' ' << b << ' ' << c << ' ' << d << '\n';
	return 0;
}
```
