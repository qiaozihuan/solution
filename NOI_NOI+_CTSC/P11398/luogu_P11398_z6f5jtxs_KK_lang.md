**【sol】**

权值很奇怪，最后还求的是异或和，所以基本不具备快速处理的潜质，注意到 $\sum k$ 有保证，所以猜测复杂度带 $\sum k$。

这个东西记录的是前缀的信息，所以正着扫是容易处理众数、计算权值的。

而 $k$ 是后缀长度，如果想要有复杂度保证必须倒着扫，但是删除信息是不容易的，可能得带 $\log$，这就爆了。

考虑如何把倒着扫变成正着扫。对序列进行倍增分块，第一块长度 $\frac{n}{2}$，第二块长度 $\frac{n}{4}$，以此类推。提前处理出这 $\log n$ 个块的信息（每个数出现个数和众数），对于每次修改，直接改 $x$ 之后的所有块，复杂度 $O(\log n)$。

对于每次修改。从后往前处理每个块，在每个块内正着扫，可以利用预处理的信息。这样做的话浪费的长度只有 $k$ 所在的块，故最长扫描长度为 $2k$，所以单次复杂度成功做到 $O(k)$。

故复杂度为 $O(\sum k + m\log n)$，可以通过本题。也可以选择用分块做到 $O(\sum k + m\sqrt n)$，流程没有区别。

**【code】**

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

const int nr = 3e5 + 10;
const int lr = 25;
int n, m, a[nr], b[nr], pos[nr], tot, cnt[lr][nr], mx[lr], val[nr];

signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	int CASE; cin >> CASE;
	cin >> n >> m;
	for (int i = 1; i <= n; i++) cin >> a[i] >> b[i];
	while (pos[tot] < n) tot++, pos[tot] = n + pos[tot - 1] + 1 >> 1;
	for (int i = 1; i <= tot; i++)
	{
		mx[i] = mx[i - 1]; for (int j = 1; j <= n; j++) cnt[i][j] = cnt[i - 1][j];
		for (int j = pos[i - 1] + 1; j <= pos[i]; j++) 
			cnt[i][b[j]] += a[j], (cnt[i][b[j]] > cnt[i][mx[i]] || cnt[i][b[j]] == cnt[i][mx[i]] && b[j] > mx[i] ? mx[i] = b[j] : 0);
	}
	while (m--)
	{
		int op; cin >> op;
		if (op == 1)
		{
			int x, y; cin >> x >> y; a[x] += y;
			for (int i = 1; i <= tot; i++) if (pos[i] >= x)
				cnt[i][b[x]] += y, (cnt[i][b[x]] > cnt[i][mx[i]] || cnt[i][b[x]] == cnt[i][mx[i]] && b[x] > mx[i] ? mx[i] = b[x] : 0);
		}
		if (op == 2)
		{
			int q; cin >> q;
			int sum = 0, res = 0;
			for (int i = tot; i >= 1; i--)
			{
				int now = mx[i - 1];
				for (int j = pos[i - 1] + 1; j <= pos[i]; j++)
				{
					cnt[i - 1][b[j]] += a[j]; 
					cnt[i - 1][b[j]] > cnt[i - 1][now] || cnt[i - 1][b[j]] == cnt[i - 1][now] && b[j] > now ? now = b[j] : 0;
					val[j] = now * a[j]; 
				}
				for (int j = pos[i - 1] + 1; j <= pos[i]; j++) cnt[i - 1][b[j]] -= a[j];
				for (int j = pos[i]; j > pos[i - 1]; j--)
				{
					sum ^= val[j];
					if (sum == q) { res = n - j + 1; break; }
				}
				if (res) break;
			}
			cout << res << '\n'; 
		}
	}
	return 0;
}

```
