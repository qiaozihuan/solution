在[博客](https://ericzcchat.github.io/2026/07/31/%E6%B4%9B%E8%B0%B7-P3696-Bushiroad%E7%9A%84%E5%81%B6%E5%83%8F%E6%B4%BE%E5%AF%B9%E9%A2%98%E8%A7%A3/#more)使用更佳

这题还有[双倍经验](https://www.luogu.com.cn/problem/P14404)

### 思路分析

显然的这是一个贪心的题目，但是我们应该用怎样的顺序去配对呢？

我们把中场和结束时的序列合在一起，对于他们以人气值进行排序，然后记中场的数据权值为 `1`，结束的数据权值为 `-1`。

显然的我们无论怎么去配对，都要保证权值前缀和始终大于等于 `0`（形似括号序列）。

接下来我们就考虑怎么贪心：

对于一个结束时的人气值 $P_{b_i}$，若存在 $T_{a_j}=T_{b_i}$ 且 $j<i$，那么它显然可以贪心直接与前面的同校的匹配，匹配后我们需要更改前缀和数组，将 $[j,i - 1]$ 的前缀和 `-1`，我们希望减少前缀和修改的位置个数，这样就可能让后面更多的同校与前面的能匹配，所以它对应的中场人气值 $P_{a_j}$ 尽可能大，于是我们可以用栈来维护每个学校的中场人气值。

若操作完毕后出现前缀和为 `0` 的位置怎么办？显然地，若 $sum_i=0$，那么对于 $[1,i]$ 中未匹配的点都无法通过后面的再匹配了，只能消耗代价进行匹配。

所以我们只用一个线段树维护前缀和的最小值即可。

### 代码实现

```cpp
#include<bits/stdc++.h>
#define int long long
#define PII pair<int, int>

using namespace std;

int n;
struct DATA
{
	int x, y;
	int op;
	
	bool operator < (const DATA t) const
	{
		if(x == t.x) return (op > t.op);
		return x < t.x;
	}
} a[400010];
vector<int> g[200010];
int pl[200010], pr[200010], R[200010];
bool vis[400010];
int mn[1600010], tg[1600010];
int ans;

void pushdown(int id, int l, int r)
{
	if(tg[id] > -1e7)
	{
		if(mn[id] >= 1e15) mn[id] = tg[id];
		else mn[id] += tg[id];
		if(l != r)
		{
			if(tg[id * 2] > -1e7) tg[id * 2] += tg[id];
			else tg[id * 2] = tg[id];
			if(tg[id * 2 + 1] > -1e7) tg[id * 2 + 1] += tg[id];
			else tg[id * 2 + 1] = tg[id];
		}
		tg[id] = -1e15;
	}
}

void updata(int id, int l, int r, int nl, int nr, int val)
{
	if(nl > nr) return;
	pushdown(id, l, r);
	if(l >= nl && r <= nr)
	{
		if(tg[id] > -1e7) tg[id] += val;
		else tg[id] = val;
		pushdown(id, l, r);
		return;
	}
	int mid = l + r >> 1;
	if(mid >= nl) updata(id * 2, l, mid, nl, nr, val);
	if(mid < nr) updata(id * 2 + 1, mid + 1, r, nl, nr, val);
	pushdown(id * 2, l, mid), pushdown(id * 2 + 1, mid + 1, r);
	mn[id] = min(mn[id * 2], mn[id * 2 + 1]);
}

PII query_mn(int id, int l, int r)
{
	pushdown(id, l, r);
	if(l == r) return {l, mn[id]};
	int mid = l + r >> 1;
	pushdown(id * 2, l, mid), pushdown(id * 2 + 1, mid + 1, r);
	if(mn[id * 2 + 1] == mn[id]) return query_mn(id * 2 + 1, mid + 1, r);
	else return query_mn(id * 2, l, mid);
}

signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	memset(mn, 0x3f, sizeof(mn));
	memset(tg, -0x3f, sizeof(tg));
	memset(pr, -1, sizeof(pr));
	cin >> n;
	for(int i = 1;i <= n;i ++) cin >> a[i].y >> a[i].x, a[i].op = 1;
	for(int i = 1;i <= n;i ++) cin >> a[i + n].y >> a[i + n].x, a[i + n].op = -1;
	sort(a + 1, a + 2 * n + 1);
	int sum = 0, gl = 1;
	for(int i = 1;i <= 2 * n;i ++)
	{
		sum += a[i].op;
		if(sum < 0)
		{
			cout << -1;
			return 0;
		}
		updata(1, 1, n * 2, i, i, sum);
		if(a[i].op == 1)
		{
			if(pr[a[i].y] == g[a[i].y].size() - 1) g[a[i].y].push_back(i), R[a[i].y] ++;
			else g[a[i].y][pr[a[i].y] + 1] = i;
			pr[a[i].y] ++;
		}
		else
		{
			while(pr[a[i].y] >= pl[a[i].y] && vis[g[a[i].y][pr[a[i].y]]]) pr[a[i].y] --;
			if(g[a[i].y].size() > pl[a[i].y] && pr[a[i].y] >= pl[a[i].y])
			{
				updata(1, 1, 2 * n, g[a[i].y][pr[a[i].y]], g[a[i].y][pr[a[i].y]], 1e13);
				updata(1, 1, 2 * n, i, i, 1e13);
				updata(1, 1, 2 * n, g[a[i].y][pr[a[i].y]] + 1, i - 1, -1);
				vis[g[a[i].y][pr[a[i].y]]] = vis[i] = 1;
				pr[a[i].y] --;
			}
		}
		PII t = query_mn(1, 1, 2 * n);
		if(t.second == 0)
		{
			int cnt = 0;
			for(int j = gl;j <= t.first;j ++)
			{
				if(!vis[j]) cnt ++, pl[a[j].y] += (a[j].op == 1);
				vis[j] = 1;
			}
			ans += cnt / 2;
			updata(1, 1, 2 * n, gl, t.first, 1e13);
			gl = t.first + 1;
		}
	}
	int cnt = 0;
	for(int j = gl;j <= 2 * n;j ++) if(!vis[j]) cnt ++;
	ans += cnt / 2;
	cout << ans;
	return 0;
}
```
