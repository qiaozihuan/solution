主观难度评价（参考 LCA 的题目难度向度，$[1, 7]$ 代表从红到黑）：

$$
\textcolor{FF6347}{难度：6} \\
\textcolor{FF8C00}{冷度：-} \\
\textcolor{F8D000}{科技度：-} \\
\textcolor{32CD32}{特异度：5} \\
\textcolor{20B2AA}{刻意度：-} \\
\textcolor{1E90FF}{硬度：5} \\
\textcolor{EE82EE}{码度：6}
$$

---

不是很难的题目。

假设 $n = m = 5 \times 10^4, B = \sqrt{n}$。题面中说了 $O(n \sqrt{n} \log a)$ 可以通过，则考虑序列分块并分所求区间是否跨块两种情况讨论。

先考虑询问。

如果跨块，则区间的形式是“一段后缀、若干整块、一段前缀”。每个块只有 $O(\log a)$ 个前后缀是有用的，因此可以考虑双指针取答案，左指针枚举后缀所在的块，右指针枚举最后一个整块，然后再用一次双指针枚举前后缀即可；复杂度 $O(\sqrt{n} \log a)$。

如果不跨过块，则一块内只有 $O(B)$ 中可能的区间长度，预处理出每种长度中 $\text{or}$ 和最大的一个区间，然后对于每个询问二分查找即可。复杂度 $O( \sqrt{n} \log n)$。

再考虑修改。对于跨块的情况，重新算关键前后缀即可，复杂度 $O(\sqrt{n})$；对于不跨块的情况，重新算出 $O(B)$ 个最优区间即可。由于固定右端点之后只有 $\log a$ 个左端点可能最优，因此此部分复杂度不超过 $O(\sqrt{n}\log a)$。

那么这题就做完了。对于可能的卡常，视实际情况下调 $B$ 即可。

```cpp
/* 省选：2026.3.7 */
/* K_crane x N_cat */
#include <bits/stdc++.h>
#define lowbit(x) ((x) & (-(x)))
using namespace std;

const int N = 50010, B = 400, V = 35;
typedef pair < int, int > PAIR;
int n, m, a[N], org[N];
struct Query {int type, p, k, ans, id;} q[N];
inline bool cmp_k(Query u, Query v) {return u.k < v.k;}
inline bool cmp_id(Query u, Query v) {return u.id < v.id;}

int b, id[N], ln[N], rn[N]; // 分块 
// 本题对区间跨块、不跨块两种情况分别计算一次，取最小值 

namespace Sol_I
{
	// 区间跨块，枚举 O(BlogA) 个左端点，双指针即可 
	
	vector < PAIR > tmp[2][B]; int or_sum[B], cnt[B][V];
	// 从左边，右边开始，有用的终点集合以及 or 和 
	inline void rebuild(int ID)
	{
		for(int i = 0; i <= 1; ++i) tmp[i][ID].clear();
		or_sum[ID] = 0; memset(cnt[ID], 0, sizeof(cnt[ID]));
		for(int i = ln[ID]; i <= rn[ID]; ++i)
		{
			or_sum[ID] |= a[i];
			for(int j = 0; j <= 30; ++j) cnt[ID][j] += (bool)((1 << j) & a[i]);
		}
		for(int i = ln[ID], sum = 0; i <= rn[ID]; ++i)
		{
			if((sum | a[i]) != sum)
			{
				sum |= a[i];
				tmp[0][ID].push_back({i, sum});
			}
		}
		for(int i = rn[ID], sum = 0; i >= ln[ID]; --i)
		{
			if((sum | a[i]) != sum)
			{
				sum |= a[i];
				tmp[1][ID].push_back({i, sum});
			}
		}
	}
	
	int buc[V];
	inline void solve()
	{
		for(int i = 1; i <= id[n]; ++i) rebuild(i); // 初始化 
		for(int i = 1; i <= m; ++i)
		{
			if(q[i].type == 1) a[q[i].p] = q[i].k, rebuild(id[q[i].p]);
			else
			{
				int base = 0; // base 表示整块之间的 or 和 
				for(int l_id = 1, r_id = 0; l_id <= id[n]; ++l_id)
				{
					while(r_id + 1 <= id[n] && (r_id + 1 <= l_id || (base | or_sum[r_id + 1]) < q[i].k))
					{
						++r_id; base |= or_sum[r_id];
						for(int j = 0; j <= 30; ++j) buc[j] += cnt[r_id][j];
					}
					for(int j = 0; j <= 30; ++j)
					{
						buc[j] -= cnt[l_id][j];
						if(!buc[j]) base &= (INT_MAX ^ (1 << j));
					}
					
					auto pter = tmp[0][r_id + 1].begin();
					for(auto pt = tmp[1][l_id].rbegin(); pt != tmp[1][l_id].rend(); ++pt)
					{
						if((base | (pt -> second)) >= q[i].k) q[i].ans = min(q[i].ans, rn[r_id] - (pt -> first) + 1);
						else if(r_id != id[n])
						{
							while(pter != tmp[0][r_id + 1].end() && (base | (pt -> second) | (pter -> second)) < q[i].k) ++pter;
							if(pter != tmp[0][r_id + 1].end())
							{
								q[i].ans = min(q[i].ans, (pter -> first) - (pt -> first) + 1);
							}
						}
					}
				}
			}
		}
	}
}

namespace Sol_II
{
	// 处理答案在同一个块的情况 
	vector < PAIR > tmp[N]; int pt[N];
	PAIR rec[N], sta[N], mp[B]; int tot, top;
	inline void rebuild(int L, int R)
	{
		// 重新计算关键区间 
		for(int i = L; i <= R; ++i) tmp[i].clear();
		vector < PAIR > current;
		for(int i = L; i <= R; ++i)
		{
			current.push_back({i, 0});
			for(PAIR &pii : current) pii.second |= a[i];
			int lst = -1;
			for(int j = (int)current.size() - 1; j >= 0; --j)
			{
				PAIR pii = current[j];
				if(pii.second != lst) lst = pii.second, tmp[i].push_back(pii);
			}
			current = tmp[i];
			reverse(current.begin(), current.end());
		}
		int len = R - L + 1;
		for(int i = 1; i <= len; ++i) mp[i] = {-1, i}; // 桶排序 
		for(int i = L; i <= R; ++i)
			for(PAIR pii : tmp[i])
				mp[i - pii.first + 1] = max(mp[i - pii.first + 1], {pii.second, i - pii.first + 1});
//		for(int i = 1; i <= len; ++i) cerr << mp[i].first << " " << mp[i].second << '\n';
		top = 0;
		for(int i = len; i >= 1; --i)
		{
			while(top && sta[top].first <= mp[i].first) --top;
			if(mp[i].first != -1) sta[++top] = mp[i];
		}
		for(int i = 1; i <= top / 2; ++i) swap(sta[i], sta[top - i + 1]);
	}
	inline void solve()
	{
		for(int i = 1; i <= m; ++i) q[i].id = i;
		for(int ID = 1; ID <= id[n]; ++ID)
		{
			// 枚举每个块 
			rebuild(ln[ID], rn[ID]);
			
			/*
			cerr << ID << '\n';
			for(int i = 1; i <= tot; ++i) cerr << "A " << rec[i].first << " " << rec[i].second << '\n';
			for(int i = 1; i <= top; ++i) cerr << "B " << sta[i].first << " " << sta[i].second << '\n';
			*/
			
			for(int i = 1; i <= m; ++i)
			{
				if(q[i].type == 1 && id[q[i].p] == ID)
				{
					a[q[i].p] = q[i].k;
					rebuild(ln[ID], rn[ID]);
				}
				else
				{
					int l = 1, r = top, ps = -1;
					while(l <= r)
					{
						int mid = (l + r) >> 1;
						if(sta[mid].first >= q[i].k) ps = mid, r = mid - 1;
						else l = mid + 1;
					}
					if(ps != -1) q[i].ans = min(q[i].ans, sta[ps].second);
				}
			}
		}
		sort(q + 1, q + m + 1, cmp_id);
	}
}

int main()
{
//	freopen("text.in", "r", stdin);
//	freopen("prog.out", "w", stdout);
	ios::sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m;
	for(int i = 1; i <= n; ++i) cin >> a[i], org[i] = a[i];
	for(int i = 1; i <= m; ++i)
	{
		cin >> q[i].type;
		if(q[i].type == 1) cin >> q[i].p >> q[i].k;
		else cin >> q[i].k, q[i].ans = N;
	}
	
	// 建块 
	b = 185;
	for(int i = 1; i <= n; ++i) id[i] = ((i - 1) / b + 1);
	for(int i = 1; i <= n; ++i) rn[id[i]] = i;
	for(int i = n; i >= 1; --i) ln[id[i]] = i;
	
	Sol_I::solve();
	for(int i = 1; i <= n; ++i) a[i] = org[i];
	Sol_II::solve();
	
	for(int i = 1; i <= m; ++i) if(q[i].type == 2) cout << ((q[i].ans == N) ? -1 : q[i].ans) << '\n';
	return 0;
}
/*
5 2
9 8 10 3 5 
1 4 10
2 10
*/
```
