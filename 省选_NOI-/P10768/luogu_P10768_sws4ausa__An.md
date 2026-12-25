### [P10768 「CROI · R2」落月摇情](https://www.luogu.com.cn/problem/P10768)题解。
~~这道题目题面告诉我们，神题都是由神人造出的~~……
### 前言：
这题解区里的题解怎么一个个都没有仔细讲多路归并的**实现细节或这样写的原因**啊，那我只好写一篇题解了喵（~~如果不是被卡了 4 个小时，我也不写这篇题解了~~）。
### 题目大意：
给出 $n$ 个点及他们的权值 $a_i$，有 $\frac{n(n-1)}{2}$ 条边，每条边连接 $u,v$，权值为 $a_u \times a_v$。

要求你从中选出 $m$ 条边使得整张图联通且权值最小。
## 做法：
### Part1：求最小生成树。
这个其他题解已经很详细了，仔细想想也能理解，这里就不展开讲了喵。
### Part2：加边。
此时我们已经有了 $n-1$ 条边，显然只需再加入 $m-n+1$ 条边。

我们考虑使用多路归并。

初始边显然需要加入最小生成树的 $n-1$ 条边。
::::info[为什么]
我们在向优先队列中加入初始边时，初始边一定要是最优解，而我们前面求得的最小生成树的边一定最优（不然它就不会成为最小生成树树边）。
::::
::::warning[注意点]
由于本题的正负性，我们在多路归并时应当固定每一个 $i$ 然后去移动令一个值，这样才能保证正确性。
::::

好了！现在我们有初始边了，接下来只需要多路归并即可。

::::success[AC Code]
```
#include <bits/stdc++.h>
#include <ext/pb_ds/assoc_container.hpp>
#include <ext/pb_ds/hash_policy.hpp>
#define rep(i, a, b) for (register int i = (a); i <= (b); i++)
#define lop(i, a, b) for (register int i = (a); i < (b); i++)
#define dwn(i, a, b) for (register int i = (a); i >= (b); i--)
#define mp(a, b) make_pair(a, b)
#define pr pair<int, int>
#define fir first
#define sec second
#define pb emplace_back
#define iosfst ios::sync_with_stdio(false);cin.tie(0), cout.tie(0)
using namespace std;
using namespace __gnu_pbds;
const int N = 1e6 + 10;
int n, m, cnt1, cnt2, cnt3, cnt;
long long sum;
struct node{
	int a, id;
} p[N];
struct Wht{
	long long sum;
	int a, b;
};
gp_hash_table<int, bool> mp[N];
vector<pr> ans;
inline bool operator < (Wht x, Wht y) { return x.sum > y.sum; }
priority_queue<Wht> pq;
inline bool cmp(node x, node y) { return x.a < y.a; }
inline void solve1() {
	int mn = 1;
	rep (i, 1, n) if (mn != i) mp[p[i].id][p[mn].id]= mp[p[mn].id][p[i].id] = 1, ans.pb(mp(p[mn].id, p[i].id)), sum += 1ll * p[mn].a * p[i].a, pq.push({1ll * p[mn].a * p[i].a, i, mn});
	return;
}
inline void solve2() {
	int mx = n;
	rep (i, 1, n) if (mx != i) mp[p[i].id][p[mx].id] = mp[p[mx].id][p[i].id] = 1, ans.pb(mp(p[mx].id, p[i].id)), sum += 1ll * p[mx].a * p[i].a, pq.push({1ll * p[mx].a * p[i].a, i, mx});
	return;
}
inline void solve3() {
	int f0 = 0, f1 = n + 1;
	rep (i, 1, n) if (p[i].a < 0) f0 = i;
	dwn (i, n, 1) if (p[i].a > 0) f1 = i;
	rep (i, 2, f0) mp[p[i].id][p[n].id] = mp[p[n].id][p[i].id] = 1, ans.pb(mp(p[n].id, p[i].id)), sum += 1ll * p[i].a * p[n].a, pq.push({1ll * p[i].a * p[n].a, i, n});
	rep (i, f1, n - 1) mp[p[1].id][p[i].id] = mp[p[i].id][p[1].id] = 1, ans.pb(mp(p[1].id, p[i].id)), sum += 1ll * p[1].a * p[i].a, pq.push({1ll * p[i].a * p[1].a, i, 1});
	rep (i, f0 + 1, f1 - 1) mp[p[i].id][p[1].id] = mp[p[1].id][p[i].id] = 1, ans.pb(mp(p[1].id, p[i].id)), sum += 1ll * p[i].a * p[1].a, pq.push({1ll * p[i].a * p[1].a, i, 1});
	mp[p[1].id][p[n].id] = mp[p[n].id][p[1].id] = 1, sum += 1ll * p[1].a * p[n].a, ans.pb(mp(p[1].id, p[n].id)), pq.push({1ll * p[1].a * p[n].a, n, 1}), pq.push({1ll * p[1].a * p[n].a, 1, n});
	return;
}
signed main() {
	iosfst;
	cin >> n >> m;
    rep (i, 1, n) cin >> p[i].a, p[i].id = i, mp[i][i] = 1;
    sort(p + 1, p + n + 1, cmp);
	if (p[1].a >= 0) solve1();
	else if (p[n].a <= 0) solve2();
	else solve3();
	cnt = m - (n - 1);
	while (!pq.empty() && cnt) {
		Wht t = pq.top();
		pq.pop();
		int x = t.a, y = t.b;
		int pxid = p[x].id, pyid = p[y].id;
		int pxa = p[x].a, pya = p[y].a;
		if (!mp[pxid][pyid]) cnt--, ans.pb(mp(pxid, pyid)), sum += 1ll * pxa * pya, mp[pxid][pyid] = mp[pyid][pxid] = 1;
		if (y != 1 && pxa < 0) pq.push({1ll * pxa * p[y - 1].a, x, y - 1});
		if (y != n && pxa >= 0) pq.push({1ll * pxa * p[y + 1].a, x, y + 1});
	}
	cout << sum << '\n';
	lop (i, 0, ans.size()) cout << ans[i].fir << ' ' << ans[i].sec << '\n';
	return 0;
}

```

::::

#### 闲话
我整整交了 51 发，爆卡 4 小时：

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/htu9d216.webp)

太讷了！
