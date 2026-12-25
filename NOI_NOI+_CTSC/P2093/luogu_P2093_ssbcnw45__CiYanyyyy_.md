## Main Meaning

有 $n$ 个点的坐标 $(x_i, y_i)$，$m$ 次询问，每次输入 $(px, py)$ 和 $k$，求离点 $(px, py)$ 第 $k$ 远点的**编号**。

## Solution

二维平面？直接使用 Kd Tree。

最远的点可以直接查询，但是 $k$ 远点不行。于是考虑用小根堆维护。在查询过程中若一个节点的答案比堆顶答案更优，那么直接将堆顶弹出，替换掉，答案即为堆顶元素的编号。

剩下的就是 Kd Tree 板子了，应该没有不会的吧（逃

```cpp
/*Code By Manipula*/
#include <bits/stdc++.h>
#define endl '\n'
#define INF 0x3f3f3f3f
#define int long long
#define fi first
#define sc second
#define lb lower_bound
#define YES printf("YES\n")
#define Yes printf("Yes\n")
#define NO printf("NO\n")
#define No printf("No\n")
#define debug(...) fprintf(stderr, __VA_ARGS__)
#define Debug(fmt, arg...) fprintf(stderr, fmt, ##arg)
#define DEBUG() debug("In Function [%s] Line %lld\n", __FUNCTION__, __LINE__) 

const int N = 4e5 + 5;

struct Point {
	int x[2], id;
	
	Point() {}
	Point(int _x, int _y, int id) : id(id) { x[0] = _x; x[1] = _y; }
} order[N];

struct QWQ {
	int dis, id;
	
	QWQ(int dis = 0, int id = 0) : dis(dis), id(id) {  }
	
	bool operator < (const QWQ &rhs) const { 
		return dis > rhs.dis || (dis == rhs.dis && id < rhs.id); 
	}
};

std::priority_queue<QWQ> q;

int TEXT, n, rt, tot, ans;

namespace KDT {
	struct Node {
		int ls, rs, L[2], R[2];
		Point P;
		
		#define ls(p) (tr[p].ls)
		#define rs(p) (tr[p].rs)
	} tr[N];
	
	void init() {
		tr[0].L[0] = tr[0].L[1] = INF;
		tr[0].R[0] = tr[0].R[1] = -1;
	}
	
	void pushup(int p) {
		auto L = tr[ls(p)], R = tr[rs(p)];
				
		for (int i = 0; i <= 1; i++) {
			tr[p].L[i] = tr[p].R[i] = tr[p].P.x[i];
			
			if (ls(p)) tr[p].L[i] = std::min(tr[p].L[i], L.L[i]);
			if (rs(p)) tr[p].L[i] = std::min(tr[p].L[i], R.L[i]);
			if (ls(p)) tr[p].R[i] = std::max(tr[p].R[i], L.R[i]);
			if (rs(p)) tr[p].R[i] = std::max(tr[p].R[i], R.R[i]);
		}
	}
	
	int Add() { return ++tot; }
	
	int Rebuild(int l, int r, int WD) {
		if (l > r) return 0;
		int mid = (l + r) >> 1, p = Add();
		
		std::nth_element(order + l, order + mid, order + r + 1, [&](Point A, Point B) { return A.x[WD] < B.x[WD]; });
		tr[p].P = order[mid];
		
		ls(p) = Rebuild(l, mid - 1, WD ^ 1);
		rs(p) = Rebuild(mid + 1, r, WD ^ 1);
		pushup(p);
		
		return p;
	}
	
	int dis(Point P1, Point P2) { return pow(P1.x[0] - P2.x[0], 2) + pow(P1.x[1] - P2.x[1], 2); }
	int mxdis(Node P1, Point P2) {
		int A = (P1.L[0] - P2.x[0]) * (P1.L[0] - P2.x[0]);
		int B = (P1.R[0] - P2.x[0]) * (P1.R[0] - P2.x[0]);
		int C = (P1.L[1] - P2.x[1]) * (P1.L[1] - P2.x[1]);
		int D = (P1.R[1] - P2.x[1]) * (P1.R[1] - P2.x[1]);
		
		return std::max(A, B) + std::max(C, D);
	}
	
	void Query(int p, Point P) {
		if (!p) return;
		
		QWQ Q = QWQ(dis(tr[p].P, P), tr[p].P.id);
		
		if (Q < q.top()) q.pop(), q.push(Q);
				
		int dL = -1, dR = -1;
				
		if (ls(p)) dL = mxdis(tr[ls(p)], P);
		if (rs(p)) dR = mxdis(tr[rs(p)], P);
		
		if (dL > dR) {
			if (dL >= q.top().dis) Query(ls(p), P);
			if (dR >= q.top().dis) Query(rs(p), P);
		}
		else {
			if (dR >= q.top().dis) Query(rs(p), P);
			if (dL >= q.top().dis) Query(ls(p), P);
		}
	}
}

signed main() {
	// freopen(".in", "r", stdin);
	// freopen(".out", "w", stdout);
	
	scanf("%lld", &n);
	
	KDT::init();
	
	for (int i = 1; i <= n; i++)
		scanf("%lld%lld", &order[i].x[0], &order[i].x[1]), order[i].id = i;
	
	rt = KDT::Rebuild(1, n, 0);
	
	scanf("%lld", &TEXT);
	
	while (TEXT--) {
		int x, y, k; scanf("%lld%lld%lld", &x, &y, &k);
		
		while (!q.empty()) q.pop();
		for (int i = 1; i <= k; i++) q.push(QWQ(-1, 0));
		
		KDT::Query(rt, Point(x, y, 0));
		
		printf("%lld\n", q.top().id);
	}
	
	return 0;
}
```
