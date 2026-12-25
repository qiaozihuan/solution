[前置知识](https://oi-wiki.org/ds/kdt/)。

### 思路
K-D Tree 模板题。

题目的要求是要求出所有满足 $a\times x + b \times y < c$ 的巧克力的 $w$ 之和。我们考虑将这些 $(x,y)$ 点对弄到平面上。那么当我们一个矩形的四个角上的节点都可以被取到的时候，这个矩形内的所有节点都可以被取到。因此我们考虑建出一棵 K-D Tree，每个节点维护一个矩形和这个矩形内所有巧克力的 $w$ 之和。每次询问从根节点开始判断当前节点的矩形内的所有节点是否全部满足，如果是就直接返回当前节点的矩形内的所有 $w$ 值之和，否则就判断一下是否全部不满足，是的话就退出，不然就判断一下当前节点是否满足并计算贡献，然后继续递归左右儿子。

最后复杂度在数据随机的情况下是能过的，具体不会证。但是可以刻意构造数据卡掉。
### 代码
```cpp
#include<bits/stdc++.h>

using namespace std;

const int N = 5e4 + 5;

int n, m, rot;

struct Point {
	int x[2], w;
} a[N], b[N];

struct Node {
	int ls, rs, L[2], R[2], sum;
	Point p;
} tr[N];

int now, idx;

__inline__ bool cmp(Point x1, Point x2) {
	return x1.x[now] < x2.x[now];
}

#define ls(p) (tr[p].ls)
#define rs(p) (tr[p].rs)
#define mid (l + r >> 1)

__inline__ void Push_Up(int p) {// 处理出每个节点表示的矩形的四个角和矩形内的w和
	tr[p].sum = tr[ls(p)].sum + tr[rs(p)].sum + tr[p].p.w;

	for(int i = 0; i <= 1; i ++) {
		tr[p].L[i] = tr[p].p.x[i];
		tr[p].R[i] = tr[p].p.x[i];

		if(ls(p)) {
			tr[p].L[i] = min(tr[p].L[i], tr[ls(p)].L[i]);
			tr[p].R[i] = max(tr[p].R[i], tr[ls(p)].R[i]);
		}

		if(rs(p)) {
			tr[p].L[i] = min(tr[p].L[i], tr[rs(p)].L[i]);
			tr[p].R[i] = max(tr[p].R[i], tr[rs(p)].R[i]);
		}
	}
}

int Build(int l, int r, int op) {// 交替建树，即每次选取不同的维度划分
	if(l > r)
		return 0;

	int p =  ++ idx;
	now = op;
	nth_element(a + l, a + mid, a + r + 1, cmp);
	tr[p].p = a[mid];
	ls(p) = Build(l, mid - 1, op ^ 1);
	rs(p) = Build(mid + 1, r, op ^ 1);
	Push_Up(p);
	return p;
}

__inline__ bool out(int p, Point x) {// 是否全部不满足
	return min(tr[p].L[0] * x.x[0], tr[p].R[0] * x.x[0]) + min(tr[p].L[1] * x.x[1], tr[p].R[1] * x.x[1]) >= x.w;
}

__inline__ bool in(int p, Point x) {// 是否全部满足
	return max(tr[p].L[0] * x.x[0], tr[p].R[0] * x.x[0]) + max(tr[p].L[1] * x.x[1], tr[p].R[1] * x.x[1]) < x.w;
}

int Query(int p, Point x) {// 查询
	if(!p || out(p, x))// 先判断没贡献
		return 0;

	if(in(p, x))// 如果全部满足返回所有w之和
		return tr[p].sum;

	int res = 0;

	if(tr[p].p.x[0] * x.x[0] + tr[p].p.x[1] * x.x[1] < x.w)// 判断当前节点是否有贡献
		res += tr[p].p.w;

	return res + Query(ls(p), x) + Query(rs(p), x);// 返回左右儿子的贡献加当前节点的贡献
}

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);

	cin >> n >> m;

	for(int i = 1; i <= n; i ++)
		cin >> a[i].x[0] >> a[i].x[1] >> a[i].w;

	rot = Build(1, n, 0);

	for(int i = 1; i <= m; i ++)
		cin >> b[i].x[0] >> b[i].x[1] >> b[i].w,
		cout << Query(rot, b[i]) << '\n';

	return 0;
}
```
