提供一个纯 STL 做法。

在每次插入一个区间后，我们认为每次插入的区间的颜色为前面的区间长度和加上 $1$，就是区间左端点的机器被启动的时间。我们需要一个 set，维护每个颜色块的左端点和颜色 $(l_i, c_i)$。右端点 $r_i$ 可以由下一个元素的左端点减去 $1$ 得到，所以下文就以此表示颜色区间。初始时插入 $(0, 0)$, $(1, 0)$ 和 $(n + 1, 0)$。

接下来我们看插入一个区间时会发生什么。若两个区间 $(l_i, c_i)$ 和 $(l_j, c_j)$ 有交集，$c_i < c_j$，且 $k$ 位于交集中。即可计算 $j$ 上一次启动的时间为 $c_i + k - l_i$，这一次启动的时间为 $c_j + k - l_j$。则中间间隔的时间是 $c_j - c_i + l_i - l_j - 1$。发现其与 $k$ 无关。所以可以用一个 map 来记录和上一次启动间隔时间为 $x$ 的启动有几次。每次往键值为 $c_j - c_i + l_i - l_j - 1$ 的点上加上交集的长度。注意在 $c_i = 0$ 时不要加入贡献。

关键是如何更新 set 中的元素。若新插入的区间为 $(l_i, c_i)$，先计算与其有交的所有区间从左到右为 $(l_1, c_1), (l_2, c_2), ...(l_k, c_k)$。并进行几种情况的分类讨论。但都需要往 set 中加入 $(l_i, c_i)$。

- 如果 $(l_1, c_1)$ 把 $(l_i, c_i)$ 包含。若 $r_1 \neq r_i$，则加入 $(r_i + 1, c_1 + r_i + 1 - l_1)$ (除非 $c_1 = 0$ 时加入 $(r_i + 1, 0)$，后面一种情况同理需要特判这种情况)。注意把原来的区裂成两半时右边的区间颜色会变化，因为颜色的意义是左端点被启动的时间，自然会变化。并计算交集贡献。
- 否则，计算 $(l_1, c_1)$ 的贡献，但如果不被 $(l_i, r_i)$ 包含则不删除。计算 $(l_2, c_2)$ 至 $(l_{k - 1}, c_{k - 1})$ 的贡献，并删除，因为绝对会被包含。计算 $(l_k, c_k)$ 的贡献，若不被包含则需加入 $(r_i + 1, c_k + r_i + 1 - l_k)$。

看第二种情况的时间复杂度可能看似最坏为 $O(nm \log n)$。但第二种情况每次至少删除一个区间，每访问一次就会删一些。均摊下来总时间复杂度为 $O((m + n) \log n)$

在插入完区间后，可以先记当 $s = 0$ 时的答案即总贡献为 $S$。将输入的所有 $s_i$ 离线并排序。每次扫到 $s_i$ 时，将 map 中键值小于 $s_i$ 的贡献减掉，就可以得到最终答案。

不要用 `upper_bound(s.begin(), s.end())`，要用 `s.upper_bound()`，~不然会三个小时狼狈到只能问小助手~。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long LL; 
const int N = 2e5 + 7;
int n, m, q, cnt;
LL sum, ans[N];
set<pair<int, LL> > s;
map<LL, LL> mp;
pair<LL, int> p[N];
signed main() {
	ios :: sync_with_stdio(false);
	cin.tie(0), cout.tie(0);
	cin >> n >> m >> q;
	s.insert({0, 0}); s.insert({n + 1, 0});
	s.insert({1, 0});
	LL t = 1;
	vector<pair<int, LL> > v;
	LL t0;
	int l0, r0;
	pair<int, LL> tmp1;
	for(int cs = 1; cs <= m; cs ++) {
		int l, r; cin >> l >> r;
		auto it = s.upper_bound(make_pair(l, (LL)1e18));
		if((*it).first > r) {
			auto it1 = it; it1 --;
			t0 = (*it1).second;
			l0 = (*it1).first;
			if(t0) mp[t - t0 + l0 - l - 1] += r - l + 1, sum += r - l + 1;
			tmp1 = {r + 1, t0};
			if(t0) tmp1.second += r + 1 - l0;
			if((*it).first != r + 1) s.insert(tmp1);
			if(l0 == l) s.erase(it1);
			s.insert({l, t});
		} else {
			v.clear();
			it = s.lower_bound(make_pair(l, 0ll));
			auto itr = s.upper_bound(make_pair(r, (LL)1e18));
			itr --;
			set<pair<int, LL> >::iterator it2;
			for(auto i = it; i != itr; i ++) {
				t0 = (*i).second;
				l0 = (*i).first;
				it2 = i; it2 ++;
				r0 = (*it2).first - 1;
				if(t0) mp[t - t0 + l0 - l - 1] += r0 - l0 + 1, sum += r0 - l0 + 1;
				v.push_back(*i);
			}
			v.push_back(*itr);
			t0 = (*itr).second, l0 = (*itr).first;
			if(t0) mp[t - t0 + l0 - l - 1] += r - l0 + 1, sum += r - l0 + 1;
			tmp1 = {r + 1, (*itr).second};
			if((*itr).second) tmp1.second += r + 1 - l0;
			bool flg = true;
			itr ++; 
			if((*itr).first == r + 1) flg = false;
			int r0 = (*it).first - 1;
			if(l <= r0) {
				it --; 
				t0 = (*it).second; l0 = (*it).first; 
				if(t0) mp[t - t0 + l0 - l - 1] += r0 - l + 1, sum += r0 - l + 1;
			}
			for(auto tmp : v) s.erase(tmp);
			if(flg) s.insert(tmp1);
			s.insert({l, t});
		}
		t += r - l + 1;
	}
	for(int i = 1; i <= q; i ++) cin >> p[i].first, p[i].second = i;
	sort(p + 1, p + 1 + q);
	auto it = mp.begin();
	for(int i = 1; i <= q; i ++) {
		while(it != mp.end() && (*it).first < p[i].first) {
			sum -= (*it).second; 
			it ++;
		}
		ans[p[i].second] = sum;
	}
	for(int i = 1; i <= q; i ++) cout << ans[i] << " ";
	return 0;
}
```
