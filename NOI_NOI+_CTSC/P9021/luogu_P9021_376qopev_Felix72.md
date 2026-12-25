这个题的第一个难点在于自由度很高，操作方式是任意的，因此我们需要来点限制以此达到形式化的目的。如果现有一节点 $p$ 满足有且只有 $p$ 内的节点有标记，接下来要做的不外乎这些：

- 整体标记 $fa_p$；
- 整体标记 $son_p$ 集合的其中一个元素；
- 把 $p$ 清空。

当没有标记时，接下来要做的一定是：

- 整体标记某个 $p$。

整体标记的意思是对某个节点 $p$ 使得有且只有它的子树内有标记。

那么问题变成了特殊图的最短哈密顿回路，这个可以 DP。设 $f_{pos, dg, c}$ 表示 $pos$ 节点的所有后代都合法，自己现在的度数奇偶性是 $dg$，与无标记状态的联通情况是 $c$ 时的最小代价。用树形背包的方式转移。

```cpp
/* Good Game, Well Play. */
#include <bits/stdc++.h>
#define lowbit(x) ((x) & (-(x)))
using namespace std;

const int N = 200010;
int n, fa[N], f[N][2][2], siz[N]; vector < int > tr[N];
inline void init(int now)
{siz[now] = 1; for(int to : tr[now]) init(to), siz[now] += siz[to];}
inline void treedp(int now)
{
	f[now][0][0] = 0;
	for(int to : tr[now])
	{
		treedp(to); int tmp[2][2];
		memset(tmp, 0x3f, sizeof(tmp));
		for(int now_dg = 0; now_dg <= 1; ++now_dg)
		{
			for(int now_c = 0; now_c <= 1; ++now_c)
			{
				for(int to_dg = 0; to_dg <= 1; ++to_dg)
				{
					for(int to_c = 0; to_c <= 1; ++to_c)
					{
						if(to_dg == 0)
						{
							tmp[now_dg][now_c | to_c] = min(tmp[now_dg][now_c | to_c], f[now][now_dg][now_c] + f[to][to_dg][to_c] + (siz[now] - siz[to]) * 2);
							if(!to_c) continue;
							tmp[now_dg][now_c] = min(tmp[now_dg][now_c], f[now][now_dg][now_c] + f[to][to_dg][to_c]);
						}
						else
						{
							tmp[now_dg ^ 1][now_c | to_c] = min(tmp[now_dg ^ 1][now_c | to_c], f[now][now_dg][now_c] + f[to][to_dg][to_c] + (siz[now] - siz[to]));
						}
					}
				}
			}
		}
		for(int now_dg = 0; now_dg <= 1; ++now_dg)
			for(int now_c = 0; now_c <= 1; ++now_c)
				f[now][now_dg][now_c] = tmp[now_dg][now_c];
//		cerr << "-> " << now << " " << to << " : " << f[now][0][0] << " " << f[now][0][1] << " " << f[now][1][0] << " " << f[now][1][1] << '\n';
	}
	int tmp[2] = {(int)1e9, (int)1e9};
	for(int now_dg = 0; now_dg <= 1; ++now_dg)
		for(int now_c = 0; now_c <= 1; ++now_c)
			for(int ex = 1; ex <= 2; ++ex)
				tmp[(now_dg + ex) % 2] = min(tmp[(now_dg + ex) % 2], f[now][now_dg][now_c] + siz[now] * ex);
	for(int now_dg = 0; now_dg <= 1; ++now_dg) f[now][now_dg][1] = min(f[now][now_dg][1], tmp[now_dg]);
//	cerr << now << " : " << f[now][0][0] << " " << f[now][0][1] << " " << f[now][1][0] << " " << f[now][1][1] << '\n';
}

int main()
{
//	freopen("text.in", "r", stdin);
//	freopen("prog.err", "w", stderr);
//	freopen("prog.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n;
	for(int i = 2; i <= n; ++i) cin >> fa[i], tr[fa[i]].push_back(i);
	memset(f, 0x3f, sizeof(f));
	init(1), treedp(1); cout << f[1][0][1] << '\n';
	return 0;
}
/*
8
1 2 1 1 5 3 4
*/
```
