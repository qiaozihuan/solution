[前置知识](https://oi-wiki.org/ds/kdt/#%E9%82%BB%E5%9F%9F%E6%9F%A5%E8%AF%A2)。

[双倍经验](https://www.luogu.com.cn/problem/P2093)。

### 思路
由于是平面上插入一个点，很容易想到这是 K-D Tree。考虑 $P = 1$ 的版本，对于暴力，我们会遍历整棵 K-D Tree 上的所有节点，这显然过不了。但是我们会剪枝，不难发现，当一个子树的矩形不包括查询的节点的时候，我们是可以求出一个当前子树内查询出的答案的最小值，如果大于当前答案，我们显然不用递归这棵子树。同时，我们考虑每次优先递归可能答案最小值较小的一棵子树。考虑 $P > 1$ 的情况，只需要在查询的时候维护一个大根堆，里面维护最小的 $P$ 个值，每次只有子树内最小答案小于第 $P$ 大的答案时递归。

这样子，我们就可以得到一个复杂度玄学但能过得做法。

### 代码
```cpp
#include<bits/stdc++.h>
#define int long long

using namespace std;

const int N = 2e5 + 5;

struct Point {
	int x[2];
} a[N];

int b[5], sz;

struct Node {
	int L[2], R[2], op, sz, ls, rs;
	Point p;
} tr[N];

int n, q, K, P, len, que[N], idx, rt;

__inline__ int newnode() {
	if(len) {
		tr[que[len]] = {{0, 0}, {0, 0}, 0, 0, 0, 0, {0, 0}};
		return que[len --];
	}
	
	return ++ idx;
}

#define mid (l + r >> 1)
#define ls(p) (tr[p].ls) 
#define rs(p) (tr[p].rs)

__inline__ void up(int p) {
	if(!p) {
		return;
	}
	
	for(int i = 0; i < 2; i ++) {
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
	
	tr[p].sz = tr[ls(p)].sz + tr[rs(p)].sz + 1;
}

void er(int p, int &tot) {
	if(!p) {
		return;
	}
	
	if(ls(p)) {
		er(ls(p), tot);
	}
	
	a[++ tot] = tr[p].p;
	que[++ len] = p;
	
	if(rs(p)) {
		er(rs(p), tot);
	}
}

int now;

__inline__ bool cmp(Point x1, Point x2) {
	return x1.x[now] < x2.x[now];
}

int bu(int l, int r, int op) {
	if(l > r) {
		return 0;
	} 
	
	int p = newnode();
	now = op;
	nth_element(a + l, a + mid, a + r + 1, cmp);
	tr[p].p = a[mid];
	tr[p].op = op;
	ls(p) = bu(l, mid - 1, op ^ 1);
	rs(p) = bu(mid + 1, r, op ^ 1);
	up(p);
	return p;
}

__inline__ void check(int &p, int op) {
	if(tr[ls(p)].sz > tr[p].sz * 0.75 || tr[rs(p)].sz > tr[p].sz * 0.75) {
		int tot = 0;
		er(p, tot);
		p = bu(1, tr[p].sz, op);
	}
}

void ins(int &p, Point x, int op) {
	if(!p) {
		p = newnode();
		tr[p].p = x;
		up(p);
		return;
	}
	
	if(tr[p].p.x[op] > x.x[op]) {
		ins(ls(p), x, op ^ 1);
	}
	else {
		ins(rs(p), x, op ^ 1);
	}
	
	up(p);
	check(p, op);
}

__inline__ int gw(int p, Point x) {
	if(!p) {
		return 1e18;
	}
	
	int sum = 0;
	
	if(x.x[0] < tr[p].L[0]) {
		sum += pow(abs(tr[p].L[0] - x.x[0]), K);
	}
	
	if(x.x[0] > tr[p].R[0]) {
		sum += pow(abs(x.x[0] - tr[p].R[0]), K); 
	}
	
	if(x.x[1] < tr[p].L[1]) {
		sum += pow(abs(tr[p].L[1] - x.x[1]), K);
	}
	
	if(x.x[1] > tr[p].R[1]) {
		sum += pow(abs(x.x[1] - tr[p].R[1]), K); 
	}
	
	return sum;
}

void work(int x) {
	if(x != 1 && b[x] > b[x / 2]) {
		swap(b[x], b[x / 2]);
		work(x / 2);
	}
}

void work1(int x) {
	if(x * 2 + 1 <= sz && b[x * 2 + 1] > b[x] && b[x * 2 + 1] > b[x * 2]) {
		swap(b[x * 2 + 1], b[x]);
		work1(x * 2 + 1);
	}
	else if(x * 2 <= sz && b[x * 2] > b[x]) {
		swap(b[x * 2], b[x]);
		work1(x * 2);
	}
}

void qu(int p, Point x) {
	if(!p) {
		return;
	}
	
	int lw = gw(ls(p), x), rw = gw(rs(p), x);
	
	b[++ sz] = pow(abs(tr[p].p.x[0] - x.x[0]), K) + pow(abs(tr[p].p.x[1] - x.x[1]), K);
	work(sz);
	
	if(sz > P) {
		swap(b[sz], b[1]);
		sz --;
		work1(1); 
	}
	
	if(lw < rw) {
		if(sz < P || b[1] > lw) {
			qu(ls(p), x);
		}
		
		if(sz < P || b[1] > rw) {
			qu(rs(p), x);
		}
	}
	else {
		if(sz < P || b[1] > rw) {
			qu(rs(p), x);
		}
		
		if(sz < P || b[1] > lw) {
			qu(ls(p), x);
		}
	}
}

signed	 main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	cin >> n >> q >> K >> P;
	
	for(int i = 1; i <= n; i ++) {
		Point x;
		cin >> x.x[0] >> x.x[1];
		ins(rt, x, 0);
	}
	
	for(int i = 1; i <= q; i ++) {
		char op;
		Point x;
		cin >> op >> x.x[0] >> x.x[1];
		
		if(op == 'A') {
			ins(rt, x, 0);
		}
		else {
			sz = 0;
			qu(rt, x);
			sort(b + 1, b + P + 1);
			
			for(int i = 1; i <= P; i ++) {
				printf("%.4lf ", pow(b[i], 1.0 / K));
			}
			
			printf("\n");
		}
	}
	
	return 0;
}
```
