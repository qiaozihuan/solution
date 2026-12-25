我们看到这道题的第一思路多半是网络流判断能否流满，但是复杂度太大了，因此考虑模拟网络流。从最小割的角度考虑，我们对于每个平面，枚举它可能的点集作为和汇点相连的点（剩下的和源点相连），并作为 DP 状态即可。因为本题是带方向的网格图，所以每一行的点数量递减且都集中在一侧，相当于一个递减数列，情况不大于 $1000$ 种。搜索出来即可。

接下来设 $f_{i, j}$ 表示考虑到剖面 $i$，当前点集状态为 $j$ 是的最小割代价。设 $m$ 为第二维状态数，朴素转移是 $O(n m^2)$ 的，但是可以用分步转移优化，一次仅减少一个点，这样只用枚举减少哪一行，总复杂度为 $O(nmh)$。可以用 unordered_map 建立映射关系。

```cpp
#include <bits/stdc++.h>
#define lowbit(x) (x & (-x))
using namespace std;

const int N = 20010;
int T, n, h, w;

long long a[N][6][6], b[N][6][6], global_a[N], global_b[N], g_a[N][1010], g_b[N][1010], f[N][1010];
unordered_map < int, int > mp;
array < int, 6 > state[N], base; int cnt;
inline int Hash(array < int, 6 > arr)
{
	int res = 0;
	for(int i = 0; i < 6; ++i) res = res * 10 + arr[i];
	return res;
}
inline void search(int p, int lim)
{
	if(p == h)
	{
//		cerr << "-> "; for(int i = 0; i < h; ++i) cerr << base[i] << " "; cerr << '\n';
		state[++cnt] = base, mp[Hash(base)] = cnt; return ;
	}
	for(int i = 0; i <= lim; ++i) base[p] = i, search(p + 1, i), base[p] = 0;
}

inline void sol()
{
	cin >> n >> h >> w; cnt = 0, mp.clear();
	for(int i = 1; i <= n; ++i)
		for(int j = 0; j < h; ++j)
			for(int k = 0; k < w; ++k)
				cin >> a[i][j][k], global_a[i] += a[i][j][k];
	for(int i = 1; i <= n; ++i)
		for(int j = 0; j < h; ++j)
			for(int k = 0; k < w; ++k)
				cin >> b[i][j][k], global_b[i] += b[i][j][k];
	search(0, w);
	for(int i = 1; i <= n; ++i)
	{
		global_a[i] = global_b[i] = 0;
		for(int j = 1; j <= cnt; ++j) g_a[i][j] = g_b[i][j] = 0;
	}
	for(int i = 1; i <= n; ++i)
		for(int j = 1; j <= cnt; ++j)
			for(int x = 0; x < h; ++x)
				for(int y = 0; y < state[j][x]; ++y)
					g_a[i][j] += a[i][x][y], g_b[i][j] += b[i][x][y];
	for(int i = 1; i <= n + 1; ++i) memset(f[i], 0x3f, sizeof(f[i]));
	for(int i = 1; i <= cnt; ++i) f[1][i] = 0;
	for(int p = 1; p <= n; ++p)
	{
		for(int i = cnt; i >= 1; --i)
		{
			array < int, 6 > cur = state[i];
			for(int j = 0; j < h; ++j)
			{
				if(cur[j] - 1 >= 0 && (j == h - 1 || cur[j] > cur[j + 1]))
				{
					--cur[j]; int t_id = mp[Hash(cur)]; ++cur[j];
					if(f[p][i] < f[p][t_id]) f[p][t_id] = f[p][i];
				}
			}
//			cerr << p << " " << i << "  ";
//			for(int j = 0; j < h; ++j) cerr << cur[j] << " ";
//			cerr << " " << f[p][i] << '\n';
//			cerr << g_a[p][i] << " " << global_b[p] - g_b[p][i] << '\n';
			if(f[p][i] + g_a[p][i] + (global_b[p] - g_b[p][i]) < f[p + 1][i])
				f[p + 1][i] = f[p][i] + g_a[p][i] + (global_b[p] - g_b[p][i]);
		}
	}
	long long res = 9e18;
	for(int i = 1; i <= cnt; ++i) res = min(res, f[n + 1][i]);
	for(int i = 1; i <= n; ++i) res -= global_a[i];
	if(!res) cout << "TAK" << '\n';
	else cout << "NIE" << '\n';
}

int main()
{
//	freopen("text.in", "r", stdin);
//	freopen("prog.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> T;
	while(T--) sol();
	return 0;
}
/*

*/
```
