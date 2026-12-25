套路题。

静态。首先有一个 naive 的贪心做法，每次找到小于当前重量的最大的还未删除的鱼并吃掉它，直到无鱼可吃或满足条件。考虑类似 P9530	[JOISC 2022] 鱼 2 和 CF1990F Polygonal Segments 的方式加速这一过程，我们可以看作每次不停进食直到重量大于第一个比当前重量大的鱼，那么此时能吃的鱼的范围进一步扩大，容易发现每次扩大范围时重量至少翻一倍，所以至多扩大 $O(\log V)$ 次，其中 $V$ 是值域。所以我们对鱼重量排序后建线段树，在树上二分出至少吃多少条鱼才能大于比当前重量大的第一条鱼，然后区间推平为 $0$，这样单次 $O(\log n)$，至多 $O(\log V)$ 轮，复杂度 $O(q\log n\log V)$。注意询问之间独立，需要记录当前询问修改过的节点集合并最后撤销修改。

动态则先离线求出所有加入过的鱼的集合，排序建线段树，插入一条鱼的时候把对应位置加上重量，删除则减去重量即可，同时维护一个加入的鱼的 `multiset`，用于查询后继。复杂度 $O(q\log (n+q)\log V)$。

细节有点多，具体实现上可以考虑：为了避免有关相同重量的鱼的分类讨论，我们给鱼排序离散化的时候赋予的编号需要互不相同；区间推平可以在线段树上二分的途中直接赋值。

```cpp
#include <bits/stdc++.h>
#define LL long long
#define ull unsigned long long
#define uint unsigned int
using namespace std;
const int N = 4e5 + 10;
int n, Q, tot, pos[N];
pair<LL, int> A[N];
struct Qry { int o; LL x, y; } qry[N];

int Ans;

namespace DS {
#define ls(x) (x << 1)
#define rs(x) (x << 1 | 1)
LL tr[N << 2]; int sz[N << 2]; bool vis[N << 2];
struct Info { int p, s; LL k; } stk[N << 2]; int tp;
void update(int p, int l, int r, int x, LL k) {
	if (l == r) { tr[p] += k; sz[p] += (k > 0 ? 1 : -1); return ; }
	int mid = (l + r) >> 1;
	if (x <= mid) update(ls(p), l, mid, x, k);
	else update(rs(p), mid + 1, r, x, k);
	tr[p] = tr[ls(p)] + tr[rs(p)]; sz[p] = sz[ls(p)] + sz[rs(p)];
}
void query(int p, int l, int r, int x, LL& k) {
	if (l > x || k <= 0) return ;
	if (!vis[p]) stk[++ tp] = {p, sz[p], tr[p]}, vis[p] = 1; 
	if (r <= x && (k >= tr[p] || l == r)) { 
		k -= tr[p]; Ans += sz[p]; tr[p] = sz[p] = 0; return ; 
	}
	int mid = (l + r) >> 1;
	query(rs(p), mid + 1, r, x, k); query(ls(p), l, mid, x, k);
	tr[p] = tr[ls(p)] + tr[rs(p)]; sz[p] = sz[ls(p)] + sz[rs(p)];
}

void Undo() {
	for (int i = 1; i <= tp; i ++)
		tr[stk[i].p] = stk[i].k, sz[stk[i].p] = stk[i].s, vis[stk[i].p] = 0;
	tp = 0; return ;
}

}

int main() {
	freopen(".in", "r", stdin); freopen(".out", "w", stdout);
	ios::sync_with_stdio(false); cin.tie(0), cout.tie(0);
	cin >> n; tot = n;
	for (int i = 1; i <= n; i ++) cin >> A[i].first, A[i].second = i;
	cin >> Q;
	for (int i = 1; i <= Q; i ++) {
		cin >> qry[i].o >> qry[i].x;
		if (qry[i].o == 1) cin >> qry[i].y;
		else if (qry[i].o == 2) ++ tot, A[tot].first = qry[i].x, A[tot].second = tot;
	}
	sort(A + 1, A + 1 + tot);
	for (int i = 1; i <= tot; i ++) pos[A[i].second] = i;
	multiset<pair<LL, int> > ms;
	for (int i = 1; i <= n; i ++) 
		ms.insert({A[pos[i]].first, pos[i]}), DS::update(1, 1, tot, pos[i], A[pos[i]].first);
	for (int i = 1, p = n; i <= Q; i ++) {
		auto [o, x, y] = qry[i];
		if (o == 1) {
			LL cur = x; Ans = 0;
			while (cur < y) {
				auto it = ms.lower_bound({cur, 0});
				int p = (it == ms.begin() ? 0 : prev(it)->second);
				LL nxt = (it == ms.end() || it->first >= y ? y : it->first + 1);
				LL delta = nxt - cur;
				DS::query(1, 1, tot, p, delta);
				if (delta > 0) break;
				cur = nxt - delta;
			}
			cout << (cur >= y ? Ans : -1) << "\n";
			DS::Undo();
		} else if (o == 2) {
			++ p, ms.insert({A[pos[p]].first, pos[p]}), 
			DS::update(1, 1, tot, pos[p], A[pos[p]].first);
		} else {
			auto it = ms.lower_bound({x, 0});
			assert(it != ms.end());
			DS::update(1, 1, tot, it->second, -x);
			ms.erase(it);
		}
	}
	return 0;
}
```
