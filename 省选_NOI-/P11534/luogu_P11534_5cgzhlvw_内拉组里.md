一道 **ODT** 好题。

# Subtask 1

暴力模拟。这里关于处理 $ s_i $ 的细节题目说的比较模糊。

比如说对于机器 $ i $，相邻两次使用分别是在第 $ j $ 天和第 $ k $ 天，$ j \lt k $，那么需要满足 $ k - j + 1 \ge s_i $。

然后用 $ lst_i $ 记录上一次使用机器 $ i $ 的时间，按顺序遍历每一个部件的生产流程即可。

## Analyses：

> 总时间复杂度 $ \Theta (N M Q) $。
>
> 总空间复杂度 $ \Theta (M) $。

***

# Subtask 2

显然不能每次询问都遍历一遍整个制造流程，观察发现 $ s_i $ 只在判断同一台机器的相邻两次使用时间差的阈值处有贡献。

即暴力代码实质上是在统计所有的时间差中超过 $ s_i $ 的个数。

不难先预处理出所有的时间差，然后排个序二分即可。

## Analyses：

> 总时间复杂度 $ \Theta (N M + (N + Q) \log{N M}) $。
>
> 总空间复杂度 $ \Theta (N M) $。

***

# Fullmark

这里有一个重要的性质。

比如说上一个部件运行了 $ [l,r] $，下一个部件又运行了 $ [l,r] $，那么 $ [l,r] $ 中每台机器的相邻两次使用时间差都是相同的。

所以不难想到可以以区间为单位，除去大量重复计算时间差的过程。而对于不完全重合的区间，不难想到类似浮水法。

于是，~~通过查看算法标签可得~~，正解可以使用 **ODT**。

将每一个部件的制造工序作为一段区间，再加上一个时间戳 $ stp $，塞进 **ODT**。

令当前时间戳为 $ cnt $，当加入一条线段 $ [L,R] $ 与集合中已有的线段 $ [l,r] $ 有交时，分类讨论两条线段的关系。

- $ L \le l \le r \le R $，重合的是 $ [l,r] $，时间差为 $ (l - L + cnt) - stp $，$ [l,r] $ 直接删除。

- $ L \le l \le R \le r $，重合的是 $ [l,R] $，时间差为 $ (l - L + cnt) - stp $。

	其中 $ [l,r] $ 只保留 $ (R,r] $ 一段，时间差为 $ stp + R - l + 1 $。

- $ l \le L \le r \le R $，重合的是 $ [L,r] $，时间差为 $ cnt - (L - l + stp) $。

	$ [l,r] $ 只保留 $ [l,L) $ 一段，由于左端点没变，故时间差不变，还是 $ stp $。

- $ l \le L \le R \le r $，重合的是 $ [L,R] $，时间差为 $ cnt - (L - l + stp) $。

	$ [l,r] $ 被分割为 $ [l,L) $ 和 $ (R,r] $ 两段，时间差分别为 $ stp $ 和 $ stp + R - l + 1 $。

不难发现，时间差是一样的，重合的永远是 $ [\max(L,l),\min(R,r)] $。

简单的说，就是批量加入 $ [\max(L,l),\min(R,r)] $ 个大小为 $ l - L + cnt - stp $ 的时间差。

由于值域比较大，可以用 **map** 统计每一个时间差的数量，然后做一遍后缀和，询问时直接在 **map** 上二分 $ s_i $ 即可。

## Analyses：

> 总时间复杂度 $ \Theta (M \log{N} + Q \log{M}) $。
>
> 总空间复杂度 $ \Theta (M) $。

:::success[Code]

```cpp
/* construct : OCT 26-27'26 */
/* construct : NOV 09-10'26 */
#include	<algorithm>
#include	<iostream>
#include	<vector>
#include	<set>
#include	<map>
#define		int		long long
using namespace std;
using pii = pair<int,int>;
using t3i = tuple<int,int,int>;
constexpr int inf = 0x3f3f3f3f3f3f3f3f;
constexpr int maxn = 2e5+4;

namespace Subtask1
{
	int n, m, q;
	int s[maxn];
	pii sg[maxn];
	int lst[maxn];
	
	signed main (void)
	{
		cin >> n >> m >> q;
		for (int i = 1; i <= m; i++)
		{
			auto &[l, r] = sg[i];
			cin >> l >> r;
		}
		for (int i = 1; i <= q; i++)
		{
			cin >> s[i];
			int ans = 0;
			int cnt = 0;
			for (int j = 1; j <= m; j++)
			{
				auto [l, r] = sg[j];
				for (int k = l; k <= r; k++)
				{
					cnt++;
					if (lst[k] && cnt - lst[k] > s[i])
						ans++;
					lst[k] = cnt;
				}
			}
			cout << ans << ' ';
		}
		cout << endl;
		return 0;
	}
}

namespace Subtask2
{
	int s[maxn];
	int lst[maxn];
	vector<int> dt;
	int n, m, q, cnt;
	
	signed main (void)
	{
		cin >> n >> m >> q;
		for (int l, r, i = 1; i <= m; i++)
		{
			cin >> l >> r;
			for (int j = l; j <= r; j++)
			{
				cnt++;
				if (lst[j])
					dt.emplace_back(cnt - lst[j]);
				lst[j] = cnt;
			}
		}
		// for (int i = 1; i <= m; i++)
		// 	cnt += sg[i].second - sg[i].first + 1;
		// cerr << cnt << endl;
		// return 0;
		// fputs (cerr, "a");
		sort (dt.begin(), dt.end());
		// for (auto i : dt)
		// 	cout << i << ' ';
		// cout << endl;
		for (int i = 1; i <= q; i++)
		{
			cin >> s[i];
			cout << dt.end() - upper_bound (dt.begin(), dt.end(), s[i]) << ' ';
			// for (auto it = upper_bound (dt.begin(), dt.end(), s[i]); it != dt.end(); it++)
			// 	cout << *it << ' ';
			// cout << endl;
		}
		cout << endl;
		return 0;
	}
}

namespace Fullmark
{
	int n, m, q;
	int s[maxn];
	pii sg[maxn];
	
	signed main (void)
	{
		cin >> n >> m >> q;
		for (int i = 1; i <= m; i++)
		{
			auto &[l, r] = sg[i];
			cin >> l >> r;
		}
		for (int i = 1; i <= q; i++)
			cin >> s[i];
		set<t3i> time;
		time.emplace(sg[1].first, sg[1].second, 0);
		int cnt = sg[1].second - sg[1].first + 1;
		map<int,int> buc;
		buc[inf] = 0;
		for (int i = 2; i <= m; i++)
		{
			auto [L, R] = sg[i];
			// cout << R - L + 1 << " : ";
			auto it = time.upper_bound(tie (R, inf, inf));
			if (it != time.begin())
			{
				it--;
				while (L <= get<1> (*it))
				{
					auto [l, r, stp] = *it;
					if (L <= l && r <= R)		// [l,r]
					{
						buc[l - L + cnt - stp] += r - l + 1;
						// if (l - L + cnt - stp > 9)
						// {
						// 	for (int i = l; i <= r; i++)
						// 		cout << i << ' ';
						// }
					}
					else if (L <= l)			// [l,R]
					{
						buc[l - L + cnt - stp] += R - l + 1;
						time.emplace(R + 1, r, stp + R - l + 1);
						// if (l - L + cnt - stp > 9)
						// {
						// 	for (int i = l; i <= R; i++)
						// 		cout << i << ' ';
						// }
					}
					else if (r <= R)			// [L,r]
					{
						buc[l - L + cnt - stp] += r - L + 1;
						time.emplace(l, L - 1, stp);
						// if (l - L + cnt - stp > 9)
						// {
						// 	for (int i = L; i <= r; i++)
						// 		cout << i << ' ';
						// }
					}
					else						// [L,R]
					{
						buc[l - L + cnt - stp] += R - L + 1;
						time.emplace(l, L - 1, stp);
						time.emplace(R + 1, r, stp + R - l + 1);
						// if (l - L + cnt - stp > 9)
						// {
						// 	for (int i = L; i <= R; i++)
						// 		cout << i << ' ';
						// }
					}
					if (it != time.begin())
						time.erase(it--);
					else
					{
						time.erase(it);
						break;
					}
				}
			}
			time.emplace(L, R, cnt);
			cnt += R - L + 1;
			// cout << endl;
		}
		vector<pii> ans;
		for (auto i : buc)
			ans.emplace_back(i);
		for (int i = ans.size() - 1; i; i--)
			ans[i - 1].second += ans[i].second;
		// for (auto [x, y] : ans)
		// 	cout << x << ' ' << y << endl;
		for (int i = 1; i <= q; i++)
			cout << upper_bound (ans.begin(), ans.end(), pii (s[i], inf))->second << ' ';
		cout << endl;
		return 0;
	}
}

signed main (void)
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	
	// freopen ("int.in", "r", stdin);
	// freopen ("int.out", "w", stdout);
	return Fullmark::main ();
}

/*
10 20 1
2 10
7 7
3 9
1 4
4 10
1 7
2 6
6 10
9 9
3 9
2 8
1 5
4 5
1 4
1 8
4 5
1 6
10 10
1 8
5 7
9

ans : 32

      1  2  3  4  5  6  7  8  9 10
9 :      2  3  4  5  6  7  8  9 10
1 :                     7
7 :         3  4  5  6  7  8  9
4 :   1 --- 3  4
7 :            4  ----------------
7 :   -------------------
5 :      2  3  4  5  6
5 :                  6  7  -------
1 :                           9
7 :         -------- 6  7  8  9
7 :     --- 3  4  5  6  7  8
5 :  --- 2  3  4  5
2 :            4  5
4 :   1  2  3  4
8 :   1  2  3  4  5  -------
2 :            4  5
6 :   -------  4  5 ---
1 :                            ---
8 :   1  2  3  4  5  6 -----
3 :               5  6  7

*/
/*
20 20 1
3 16
8 17
17 18
6 16
7 7
3 19
8 13
4 15
5 7
1 18
17 18
3 13
1 10
6 10
2 8
11 18
1 14
9 18
3 16
4 15
15

ans : 79

       1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20
14 :         3  4  5  6  7  8  9 10 11 12 13 14 15 16
10 :                        8  9 10 11 12 13 14 15 16 17
 2 :                                                  17 18
11 :                  ----  8  9 10 11 12 13 14 15 16
 1 :                     7
17 :         -------  6  7  8  9 10 11 12 13 14 15 16 ----- 19
 6 :                        8  9 10 11 12 13
12 :            ----------  8  9 10 11 12 13 -----
 3 :               5  6  7
18 :   1  2  ----  5  6  7 --------------------------------
 2 :                                                  17 18
11 :         --------------------------------
10 :   ----  3  4  5  6  7  8  9 10
 5 :                  6  7  8  9 10
 7 :      2  3  4  5  6  7  8
 8 :                                -----------------------
14 :   ----------------------------------------
10 :                           9 10 11 12 13 14 -----------
14 :         ----------------------------------------
12 :            4  5  6  7  8  9 10 11 12 13 14 15

*/
```

:::
