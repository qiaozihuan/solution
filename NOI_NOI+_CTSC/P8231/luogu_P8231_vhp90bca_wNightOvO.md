### [P8231 AGM2022资格赛 农场](https://www.luogu.com.cn/problem/P8231)

这一题和[P1527 国家集训队 矩阵乘法](https://www.luogu.com.cn/problem/P1527)很类似，整体二分加扫描线，先用二位前缀和把原来的田地的小麦算上，即令 $b_i \gets \sum_{i=x_1}^{x_2}\sum_{j=y_1}^{y_2}a_{i,j}-b$，我们只需要判断这个矩形内的修改总和是否大于 $b$ 即可，若修改的总和比 $b$ 大则说明不行，这样整体二分之后问题就转换为单点加区间求和的一个问题，扫描线即可。

容易分析时间复杂度为 $O((nm+q)\log n\log q)$。

```
#include <iostream>
#include <cstdio>
#include <cstring>
#include <algorithm>
using namespace std;
typedef long long LL;

const int MAX_N = 510, MAX_Q = 5e4+10, MAX_P = 1e5+10;

struct Ques {
	int x1, y1, x2, y2, qid;
	LL k;
	
	Ques (int x1_ = 0, int y1_ = 0, int x2_ = 0, int y2_ = 0, int qid_ = 0, LL k_ = 0):
		x1(x1_), y1(y1_), x2(x2_), y2(y2_), qid(qid_), k(k_) {}
}qs[MAX_Q+MAX_P], tl[MAX_Q+MAX_P], tr[MAX_Q+MAX_P];

int n, m, qc, qt, qp, ans[MAX_Q];
LL a[MAX_N][MAX_N];

namespace bit {
	int n;
	LL t[MAX_N];
	
	void init (int nn_) {
		n = nn_;
		memset(t, 0, sizeof t);
	}
	
	void add (int xy, LL val) {
		if(xy <= 0) return;
		for(int i = xy; i <= n; i += i & -i) {
			t[i] += val;
		}
	}
	
	LL query (int xy) {
		LL ret = 0;
		for(int i = xy; i > 0; i -= i & -i) {
			ret += t[i];
		}
		return ret;
	}
}

struct Node {
	int x, y, k;
	
	Node (int x_ = 0, int y_ = 0, int k_ = 0):
		x(x_), y(y_), k(k_) {}
}rec[MAX_Q*2+MAX_P*2];

LL gs[MAX_Q+MAX_P];

void solve (int opt_l, int opt_r, int L, int R) {
	if(L == R) {
		for(int i = opt_l; i <= opt_r; i ++) {
			if(qs[i].qid > 0) {
				if(L > qt) ans[qs[i].qid] = -1;
				else ans[qs[i].qid] = L;
			}
		}
		return;
	}
	int ql = 0, qr = 0, MID = (L + R + 1) >> 1, rcnt = 0;
	for(int i = opt_l; i <= opt_r; i ++) {
		if(qs[i].qid == 0) {
			if(qs[i].x2 <= MID) {
				tl[++ ql] = qs[i];
				rec[++ rcnt] = Node(qs[i].x1, qs[i].y1, qs[i].k);
			}
			else {
				tr[++ qr] = qs[i];
			}
		}
		else {
			rec[++ rcnt] = Node(qs[i].x1-1, i, -1);
			rec[++ rcnt] = Node(qs[i].x2, i, -2);
		}
	}
	sort(rec+1, rec+1+rcnt, [](const Node &u, const Node &v)->bool {
		if(u.x ^ v.x) return u.x < v.x;
		return u.k > v.k;
	});
	for(int i = 1; i <= rcnt; i ++) {
		if(rec[i].k >= 0) {
			bit::add(rec[i].y, rec[i].k);
		}
		else {
			const int o = rec[i].y;
			if(rec[i].k == -1) {
				gs[o] -= bit::query(qs[o].y2) - bit::query(qs[o].y1-1);
			}
			else {
				gs[o] += bit::query(qs[o].y2) - bit::query(qs[o].y1-1);
				if(gs[o] > qs[o].k) {
					tl[++ ql] = qs[o];
				}
				else {
					qs[o].k -= gs[o];
					tr[++ qr] = qs[o];
				}
			}
		}
	}
	for(int i = 1; i <= rcnt; i ++) {
		if(rec[i].k >= 0) {
			bit::add(rec[i].y, -rec[i].k);
		}
		else {
			gs[rec[i].y] = 0;
		}
	}
	for(int i = opt_l; i <= opt_l+ql-1; i ++) qs[i] = tl[i-opt_l+1];
	for(int i = opt_l+ql; i <= opt_r; i ++) qs[i] = tr[i-opt_l-ql+1];
	if(ql > 0) solve(opt_l, opt_l+ql-1, L, MID-1);
	if(qr > 0) solve(opt_l+ql, opt_r, MID, R);
}

int main () {
	scanf("%d%d",&n,&m);
	for(int i = 1; i <= n; i ++) {
		for(int j = 1; j <= m; j ++) {
			scanf("%lld",&a[i][j]);
			a[i][j] += a[i-1][j] + a[i][j-1] - a[i-1][j-1];
		}
	}
	scanf("%d",&qc);
	for(int i = 1; i <= qc; i ++) {
		int x1, y1, x2, y2;
		LL b;
		scanf("%d%d%d%d%lld",&x1,&y1,&x2,&y2,&b);
		b = a[x2][y2] - a[x2][y1-1] - a[x1-1][y2] + a[x1-1][y1-1] - b;
		qs[i] = Ques(x1, y1, x2, y2, i, b);
	}
	scanf("%d",&qt);
	for(int i = 1; i <= qt; i ++) {
		int x, y, z, p;
		scanf("%d",&p);
		for(int j = 1; j <= p; j ++) {
			scanf("%d%d%d",&x,&y,&z);
			qs[qc+(++qp)] = Ques(x, y, i, 0, 0, z);
		}
	}
	for(int i = 1; i <= qp; i ++) {
		swap(qs[i], qs[i+qc]);
	}
	bit::init(n+2);
	solve(1, qc+qp, 0, qt+1);
	for(int i = 1; i <= qc; i ++) {
		printf("%d ",ans[i]);
	}
	return 0;
}
```
