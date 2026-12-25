这个平方取模是没有办法直接线段树区间修改的。

而题目给出了 $P$ 的可能值，这启示我们找到这些 $P$ 后面的规律。

大部分题目都是靠找循环节后转化为环上修改，于是我们考虑对于一个数 $x$，不断地进行 $x\leftarrow x^2 \bmod p$ 有什么规律。通过对 $[1,P)$ 的数进行打表可知，每个数开始是杂乱变化的，最后经过很少的次数进入到循环中，且循环节的长度也很小。

自然容易想到：对于没有进入循环的点暴力跳；否则，如果当前线段树维护的这整个区间都已经进入了循环，那么我们就打上标记，表示整个环向后移动一步。而这个环上每个点的值，可以通过 ``pushup`` 得到。

时间复杂度有题解已经分析过，这里不多说，感觉挺均摊的。

--------

这里提供一份有详细注释的代码供参考，难点在于 ``pushup`` 和 ``update`` 函数的讨论、实现。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N = 1e5 + 5;
int n, m, p, a[N]; 
bool vis[N];
int cg(int x) { return x * x % p; }
int lcm(int x, int y) { return x * y / __gcd(x, y); }
struct node {
	int l, r, add; // sum 表示没有进入循环节时候的 sum = b[0]
	int siz, b[61], now; bool tag; // 循环节长度，整个区间按照原序走x循环节的值 当前位置 是否进入  
} T[N << 4];
void move(int p, int x) { T[p].now = (T[p].now + x) % T[p].siz; T[p].add += x; } // 循环位置修改 
void pushdown(int p) {
	if(T[p].add) {
		move(p << 1, T[p].add); move(p << 1 | 1, T[p].add);
		T[p].add = 0;
	}
}
void pushup(int p) {
	if(!T[p << 1].tag or !T[p << 1 | 1].tag) // 还未进入 
		T[p].tag = 0, T[p].b[0] = T[p << 1].b[T[p << 1].now] + T[p << 1 | 1].b[T[p << 1 | 1].now];
	else {
		T[p].siz = lcm(T[p << 1].siz, T[p << 1 | 1].siz); T[p].tag = 1; // 更新循环节
		for(int i = 0;i <= T[p].siz; ++i) // % -1
	T[p].b[i] = T[p << 1].b[(i + T[p << 1].now) % T[p << 1].siz] + T[p << 1 | 1].b[(i + T[p << 1 | 1].now) % T[p << 1 | 1].siz];
		T[p].now = 0; // now no moving
	}
} 
void update(int p, int l, int r) {
	if(l <= T[p].l and T[p].r <= r) {
		if(T[p].tag) move(p, 1);
		else { // 没有进入循环节 
			if(T[p].l == T[p].r) { // most important
				int x = T[p].b[0];
				if(vis[x]) T[p].b[0] = cg(x);  // 还是只能暴力修改 
				else { // 刚好已经进入环 
					for(int i = cg(x); true ;i = cg(i)) { // 使得 b[0] = b[size]  
						T[p].b[++T[p].siz] = i;
						if(T[p].b[T[p].siz] == x) break ;
					}
					T[p].tag = 1; T[p].now = 1 % T[p].siz;
				}
			} else { // 直接下传 
				update(p << 1, l, r); update(p << 1 | 1, l, r); // 继续暴力修改 
				pushup(p);
			}
		}
		return ;
	}
	int mid = T[p].l + T[p].r >> 1; pushdown(p);
	if(l <= mid) update(p << 1, l, r); if(r > mid) update(p << 1 | 1, l, r);
	pushup(p);
}
void build(int p, int l, int r) {
	T[p].l = l, T[p].r = r, T[p].siz = T[p].now = 0; // b[0] 是开始的 sum 
	if(l == r) { T[p].b[0] = a[l]; return ; }
	int mid = l + r >> 1;
	build(p << 1, l, mid); build(p << 1 | 1, mid + 1, r); pushup(p);
} 
int query(int p, int l, int r) {
	if(l <= T[p].l and T[p].r <= r) return T[p].b[T[p].now];
	int mid = T[p].l + T[p].r >> 1, ans = 0; pushdown(p);
	if(l <= mid) ans += query(p << 1, l, r); if(r > mid) ans += query(p << 1 | 1, l, r);
	return ans;
}
int in[N];
void topo() { queue <int> q;
	for(int i = 0;i < p; ++i) in[cg(i)] ++;
	for(int i = 0;i < p; ++i) if(!in[i]) q.push(i);
	while(!q.empty()) {
		int p = q.front(); q.pop();
		int to = cg(p); vis[p] = 1; // 一定不在环上
		if(--in[to] == 0) q.push(to);
	}
}
signed main() {
	cin >> n >> m >> p;
	for(int i = 1;i <= n; ++i) scanf("%d", &a[i]); build(1, 1, n);
	topo(); // 预处理循环节 
	while(m--) {
		int op, l, r; scanf("%d %d %d", &op, &l, &r);
		if(op == 1) update(1, l, r);
		else printf("%d\n", query(1, l, r));
	}
	return 0;
}
```
