[原题传送门](https://www.luogu.com.cn/problem/P13693)
# 题意
定义一个集合 $S$ 的 $\operatorname{mex}$ 为最小的 $i \ge 1 \land i \notin S$。给定 $q$ 次询问，每次给出 $[l, r]$，要求将其划分为 $k$ 个连续段使得每个连续段的 $\operatorname{mex}$ 相等。求可能 $k$ 的个数。
# 闲话
这题真的只有紫？
# 分析
## 壹：题意转化
首先求 $k$ 个数完全等价于求最大的 $k$，因为有了 $k$ 的划分方案，合并相邻两个段就可以得到 $k - 1$ 的方案。

由于合并相邻两个段 $R_1, R_2$ 时，$\operatorname{mex}_{R1 \cup R2} = \operatorname{mex}_{R_1} = \operatorname{mex}_{R_2}$，所以说我们进一步推得这些连续段的 $\operatorname{mex}$ 都等于整个区间 $[l, r]$ 的 $v\operatorname{mex}$。
## 贰：关于 $\operatorname{mex}$
我们定义名词“极小 $\operatorname{mex}$ 区间”。一个区间 $[l, r]$ 是“极小 $\operatorname{mex}$ 区间”当且仅当 $\forall [l', r'] \sub [l, r], \operatorname{mex}_{[l', r']} \ne \operatorname{mex}_{[l, r]}$。

考察这个东西的性质，发现一个序列中这个东西的个数是 $O(n)$ 的。
> 证明：首先 $v_l = v_r$ 不可能成为答案。因此考虑将所有区间分为 $v_l > v_r$ 和 $v_l < v_r$ 两类。只考虑第一类的个数。
>
> 如果 $[l, r]$ 是 “极小 $\operatorname{mex}$ 区间”，那么我们有 $\operatorname{mex}_{[l, r]} > v_l > v_r$，否则把 $v_l$ 删了一定更优。
>
> 而且显然 $\operatorname{mex}_{[l, r - 1]} = v_r$。
>
> 下面讨论 $v_l > v_{r'}$ 前提下，$r'$ 的位置。
>
> 对于 $r' \in [l, r), [l, r']$ 一定不符合要求。因为 $\operatorname{mex}_{[l, r']} \le \operatorname{mex}_{[l, r - 1]} = v_r < v_l$，所以此时令 $l' = l + 1$，则 $\operatorname{mex}_{[l', r']} = \operatorname{mex}_{[l, r']}$，更优。
>
> 然后对于 $r' > r$，也一定不符合要求。因为 $\operatorname{mex}_{[l, r']} \ge \operatorname{mex}_{[l, r]} > v_l > v_r'$，此时删去 $r'$ 更优。
>
> 于是对于一个左端点，最多有 $O(1)$ 个满足条件的右端点。证毕。

于是我们考虑求出所有的“极小 $\operatorname{mex}$ 区间”——类似于扫描线。首先 $O(n)$ 跑出来 $\forall r, [1, r]$ 的 mex，储存在数组 $val$ 中。

然后考虑右移左端点 $l$。我们记 $nxt_l$ 表示 $l$ 以后下一个 $a_i = a_l$ 的位置 $i$。则对于 $r \ge nxt_l$ 完全不受影响。考虑 $r < nxt_l$。

又因为 $\operatorname{mex}_{[l, r]} < a_l$ 的点也不受影响，我们只需考虑 $\operatorname{mex}_{[l, r]} > a_l$ 的位置 $r$。把这些 $val_r$ 改为 $a_l$ 即可。

考虑颜色段均摊。不难发现 $r$ 增加时，$\operatorname{mex}_{[l, r]}$ 不降。所以要修改的一定是一段结尾是 $nxt_l$ 的后缀，把这段后缀推平即可。复杂度保证为一个 $\log$。

但是这和“极小 $\operatorname{mex}$ 区间”有什么关系？我们发现，对于每一个被推平的颜色段 $[a, b]$ 颜色为 $c$，有 $[l, a]$ 为一个“极小 $\operatorname{mex}$ 区间”且这么算出来不重不漏。
> 证明：显然 $l$ 增大与 $a$ 减小均会影响区间的 $\operatorname{mex}$，因而不会多算；同时对于别的区间一定可以通过缩右端点或增左端点使得区间 $\operatorname{mex}$ 不变。因而是正确的。

不过注意：这里的颜色段一定是极长的，要不然你就会多算一些“极小 $\operatorname{mex}$ 区间”。做的时候需要特意判一下。

然后我们就在 $O(n \log n)$ 复杂度算出了这个“极小 $\operatorname{mex}$ 区间”。
## 叁：求解答案
求这玩意有啥用？

发现：答案最优一定是分成了一堆不交的“极小 $\operatorname{mex}$ 区间”，剩下的数随便跟在哪个区间都行。

又有性质：“极小 $\operatorname{mex}$ 区间”互不包含。因而排序以后左端点增加时右端点一定增加。

那么有贪心思路：选择一个 $r$ 最小（即 $l$ 最小，因为上面性质）且和当前选完的区间无交的区间，作为新的一段。正确性显然。

考虑用倍增优化这个贪心。我们设排完序后编号为 $i$ 的区间往后跳一步得到的区间（即向后选择时，得到的第一个区间）为 $f_{i, 0}$。

进一步 $f_{i, j}$ 表示跳 $2 ^ j$ 步得到的结果。然后就可以 $O(n \log n)$ 了。

不过你需要离线下来然后把区间 $\operatorname{mex}$ 相同的一起处理（
# 代码
实现超级无敌麻烦，调了大半天。下了无数个样例还写了对拍呜呜呜呜呜。
```
#include <iostream>
#include <cstdio>
#include <cstring>
#include <vector>
#include <algorithm>
#include <set>
#define IT set<Range>::iterator
using namespace std;
const int N = 6e5 + 10, NN = 2e6 + 10;
int a[N], n;
struct Query { int l, r, id, totmex; }ask[N];
int box[N], now, frmx[N], lstseen[N], nxt[N];
vector<Query> que[N];
struct Range
{
	int l, r;
	mutable int val;
};
vector<Range> minmex[N];
bool operator < (const Range &A, const Range &B) { return A.l < B.l; }
struct ODT
{
	set<Range> s;
	inline IT split(int x)
	{
		IT it = s.lower_bound({x, 0, 0});
		if (it != s.end() && it->l == x) return it;
		it--;
		int l = it->l, r = it->r, val = it->val;
		s.erase(it), s.insert({l, x - 1, val});
		return s.insert({x, r, val}).first;
	}
	inline void assign(int l, int r, int x)
	{
		IT itr = split(r + 1), itl = split(l);
		s.erase(itl, itr), s.insert({l, r, x});
	}
	inline int ask(int pos)
	{
		IT it = s.upper_bound({pos, 0, 0});
		it--;
		return it->val;
	}
	inline void perform(int pos)
	{
		IT itr, itl, ited;
		if (nxt[pos] == n + 1) itr = s.end();
		else itr = split(nxt[pos]);
		--itr, itl = split(pos), ited = ++itr, itr--;
		int lb = nxt[pos], lstval = (itr->val);
		for (IT it = itr; ((it->val) > a[pos]); it--)
		{
			if ((it->val) != lstval) it++, minmex[it->val].push_back({pos, it->l, it->val}), it--, lstval = (it->val);
			ited = it, lb = min(lb, it->l);
			if (it == itl) break;
		}
		IT temp = itr;
		if (ited != ++temp) minmex[ited->val].push_back({pos, ited->l, ited->val});
		s.erase(ited, ++itr);
		if (lb < nxt[pos]) s.insert({lb, nxt[pos] - 1, a[pos]});
	} // 就这里细节超级无敌多，需要判断相邻区间不相同才能更新 minmex，而且最后结尾可能还需要进行一次更新
	inline void output()
	{
		cout << "A NEW OUTPUT\n";
		for (Range temp : s) cout << temp.l << " " << temp.r << " " << temp.val << "\n";
	} // 调试用函数
}odt;
int f[NN][30];
int final[N];
vector<int> solve(int nn, vector<int> &v, int q, vector<pair<int, int>> &queries)
{
	n = nn;
	for (int i = 0; i < n; i++) a[i + 1] = v[i];
	for (int i = 0; i < q; i++) 
	{
		int l = queries[i].first, r = queries[i].second;
		ask[i + 1] = {l, r, i + 1, 0}, que[l].push_back({l, r, i + 1, 0});
	}
	// Part 1 : init : get 1 - i mex & nxt
	now = 1;
	int lst = 1;
	for (int i = 1; i <= n; i++) nxt[i] = n + 1;
	for (int i = 1; i <= n; i++) 
	{
		box[a[i]]++, nxt[lstseen[a[i]]] = i, lstseen[a[i]] = i;
		while (box[now]) now++;
		frmx[i] = now;
		if (i > 1 && frmx[i] != frmx[i - 1]) 
			odt.s.insert({lst, i - 1, frmx[i - 1]}), lst = i;
	}
	odt.s.insert({lst, n, frmx[n]});
	// Part 2 : work : get min mex ranges
	for (int l = 1; l <= n; l++)
	{
		for (Query temp : que[l])
			ask[temp.id].totmex = odt.ask(temp.r);
		odt.perform(l);
	}
	for (int l = 1; l <= n; l++) if (a[l] != 1) minmex[1].push_back({l, l, 1}); // 上面的过程已经把 a[i] = 1 的全部加入了，只需加入剩下的长度为一的就行
	for (int i = 1; i <= n; i++) sort(minmex[i].begin(), minmex[i].end(), [](Range A, Range B) { return A.l < B.l; });
	sort(ask + 1, ask + q + 1, [](Query A, Query B) { return (A.totmex != B.totmex) ? (A.totmex < B.totmex) : A.l < B.l; });
	// Part 3 : calc : get the ans
	int view = 1;
	for (int i = 1; i <= n; i++) // for each mex
	{
		if (!minmex[i].size()) continue;
		int pos = 0, lim = minmex[i].size();
		for (int j = 0; j < lim; j++) 
		{
			while (pos < lim && minmex[i][pos].l <= minmex[i][j].r) pos++;
			if (pos == lim) f[j][0] = lim + 1;
			else f[j][0] = pos;
		}
		// init for 倍增法
		pos = 0;
		for (int j = 1; (1 << j) <= lim; j++)
			for (int ii = 0; ii + (1 << j) < lim; ii++)
			{
				if (f[ii][j - 1] == lim + 1) f[ii][j] = lim + 1;
				else if (f[ii][j - 1] + (1 << j - 1) < lim) f[ii][j] = f[f[ii][j - 1]][j - 1];
				else f[ii][j] = lim + 1; // 好好处理无解情况
			}
		int begi = __lg(lim);
		while (view <= q && ask[view].totmex == i)
		{
			while (minmex[i][pos].l < ask[view].l) pos++;
			int ret = 1, u = pos;
			for (int d = begi; d >= 0; d--)
				if (u + (1 << d) < lim && f[u][d] < lim && minmex[i][f[u][d]].r <= ask[view].r) 
					u = f[u][d], ret += (1 << d);
			final[ask[view].id] = ret;
			view++; 
		} // 倍增跳
	}
	vector<int> ILOVEYOU;
	for (int i = 1; i <= q; i++) ILOVEYOU.emplace_back(final[i]);
	return ILOVEYOU;
}
```
