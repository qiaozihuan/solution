对于倍增一无所知。

原问题是一个简单的贪心。按照 $r$ 排序即可。

所以你会不由自主地往这个贪心上面去想。你要干什么呢？从前往后考虑每个区间，钦定必选后判断是否能选出 $\geq k$ 个。

我们要维护钦定某个必选，以及撤销。然后你发现你做不下去了。按照 $r$ 排序后钦定某个必选，很难快速维护。这个做法没啥前途。

但是你肯定是要按照贪心的顺序考虑每一个的。不妨先离散化，考虑假如我们有某一种神秘的东西，可以维护区间 $[i,j]$ 内最多选多少个。那是不是就做完了？因为我们可以用 `set` 维护目前没被钦定的段，每次钦定是 $O(1)$ 个区间分裂，可以直接维护答案。

那你怎么维护这个区间答案呢。考虑倍增。事实上这个套路应该算经典了。求出 $f_{i,j}$ 表示从 $i$ 开始，选了 $2^j$ 个不交区间，到达的最小的区间右端点在哪。这样就可以 $O(\log n)$ 查询。

每次只涉及到 $O(1)$ 次区间查询，总复杂度 $O(n \log n)$。

代码：

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <queue>
#include <vector>
#include <set>
#include <cstring>
#include <string>
using namespace std;

const int N = 2e5 + 5;

int n, l[N], r[N], f[N][20], k;
vector<double> v;
int ans;

inline int query(int x, int y)
{
	if (x > y) return 0;
	int now = x, ans = 0;
	for (int i = 19; i >= 0; i--)
	{
		if (f[now][i] <= y)
		{
			ans += (1 << i);
			now = f[now][i] + 1;
		}
	}
	return ans;
}

vector<pair<pair<int, int>, bool>> er;

struct Node
{
	int l, r;
	Node() = default;
	Node(int l, int r) : l(l), r(r) {}
	bool operator<(const Node& x) const noexcept
	{
		return l < x.l;
	}
};
set<Node> st;

int main()
{
	ios::sync_with_stdio(0), cin.tie(0);
	cin >> n >> k;
	for (int i = 1; i <= n; i++) cin >> l[i] >> r[i], v.emplace_back(l[i] + 0.1), v.emplace_back(r[i] - 0.1);
	sort(v.begin(), v.end());
	for (int i = 1; i <= n; i++)
	{
		l[i] = lower_bound(v.begin(), v.end(), l[i] + 0.1) - v.begin() + 1;
		r[i] = lower_bound(v.begin(), v.end(), r[i] - 0.1) - v.begin() + 1;
	}
	memset(f, 0x3f, sizeof f);
	for (int i = 1; i <= n; i++)
	{
		f[l[i]][0] = min(f[l[i]][0], r[i]);
	}
	for (int i = 2 * n - 1; i >= 1; i--) f[i][0] = min(f[i][0], f[i + 1][0]);
	for (int j = 1; j <= 19; j++)
	{
		for (int i = 1; i <= 2 * n; i++)
		{
			if (f[i][j - 1] <= 2 * n) f[i][j] = f[f[i][j - 1] + 1][j - 1];
		}
	}
	ans = query(1, 2 * n);
	if (ans < k)
	{
		cout << "-1\n";
		return 0;
	}
	st.insert(Node(1, 2 * n));
	vector<int> res;
	for (int i = 1; i <= n; i++)
	{
		if (res.size() == k) break;
		if (st.begin()->l > l[i]) continue;
		auto it = --st.upper_bound(Node(l[i], r[i]));
		if (it->l <= l[i] && it->r >= r[i])
		{
			int nres = ans - query(it->l, it->r) + query(it->l, l[i] - 1) + 1 + query(r[i] + 1, it->r);
			if (nres >= k)
			{
				res.emplace_back(i);
				ans = nres;
				auto rr = *it;
				st.erase(it);
				if (rr.l < l[i])
				{
					st.insert(Node(rr.l, l[i] - 1));
				}
				if (r[i] < rr.r)
				{
					st.insert(Node(r[i] + 1, rr.r));
				}
			}
		}
	}
	for (auto& x : res) cout << x << "\n";
	return 0;
}
```
