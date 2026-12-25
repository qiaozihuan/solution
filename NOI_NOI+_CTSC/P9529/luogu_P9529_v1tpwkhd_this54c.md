依旧神秘交互。

开题毫无头猪，直接思考 $m=2$。~~虽然只能拿 $0$ 分。~~

此时是比较显然的。我们需要划分两个集合。我们发现对于一个新的团子，如果它不能划分到第一个集合，就只能在第二个集合了（废话）。而判断能否划分到第一个集合就只需要通过一次交互函数判断这个集合的补集是否能构成一个完整的串。

扩展到 $m$ 任意的部分。

一种显然的做法依旧是去动态维护钦定的 $m$ 个序列，从头往后尝试插入直到能够插入。

我们发现，这样插入的过程中，第 $i$ 行序列的颜色集合一定是第 $i-1$ 行序列颜色集合的子集，因为假设 $i$ 出现了一个 $i-1$ 没出现的颜色，它一定会在 $i-1$ 合法并被插入。

于是，合法是有单调性的。然后我们可以直接对插入的行二分，判定的时候直接把从 $1$ 到 $mid$ 的序列加一起判定即可。

算一下这个东西的交互次数是 $nm\log m$ 的，在最后一个点刚好卡满了 $50000$ 次交互。

代码非常好写。

```cpp
#include <bits/stdc++.h>
using namespace std;
void Solve(int n, int m);
int Query(const std::vector<int>& x);
void Answer(const std::vector<int>& a);
vector<int> ans[30];
bool f[10010];
vector<int> buf;
void Solve(int n, int m)
{
	for (int i = 1; i <= n * m; i++)
	{
		int l = 1, r = m;
		while (l < r)
		{
			int mid = (l + r) >> 1;
			buf.clear(); memset(f, 0, sizeof f);
			for (int i = 1; i <= mid; i++)
				for (int x : ans[i])
					f[x] = 1;
			f[i] = 1;
			for (int i = 1; i <= n * m; i++)
				if (!f[i])
					buf.push_back(i);
			if (m - Query(buf) > mid) l = mid + 1;
			else r = mid;
		}
		ans[l].push_back(i);
	}
	for (int i = 1; i <= m; i++) Answer(ans[i]);
}
```
