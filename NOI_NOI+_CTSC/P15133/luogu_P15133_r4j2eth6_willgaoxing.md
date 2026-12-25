### Subtask 1,2,3
直接按题意进行滑动窗口。复杂度 $O(nq)$。
### Subtask 4
~~上面的方法卡卡就过了。~~

对询问进行差分：$f(l,r,k)=pre(r,k)-pre(l+k-2,k)$。

可以 $O(n^2)$ 预处理 $pre$。
### Subtask 5
同上面的方法，但预处理时不需要枚举 $k$，直接做一遍整个序列的滑动窗口就可以了。所以可以 $O(n)$ 预处理。
### Subtask 6,7,8,9
经典套路：$\min_{j\in [l,r]}a_j=\sum_{v\in S}[a_{l\sim r}\ge v]$（$S$ 为 $a$ 的值域）。

定义 $b_{v,i}=[a_i\ge v]$。那么一个窗口的最小值大于等于 $v$，等价于其落在 $b_v$ 的某个连续 1 段中。

定义 $[L_i,R_i]$ 为包含 $i$ 且 $a_i$ 为最小值的极长区间。

那么 $[L_i,R_i]$ 会在矩阵的某些行中作为极长连续 1 段出现。

而一共会有连续 $t_i=a_i-\max(a_{L_i-1},a_{R_i+1})$ 行。

于是原问题被转为给定 $n$ 个区间 $[L_i,R_i]$，权值为 $t_i$。还有 $2q$ 个询问 $(x,k)$，求所有区间与 $[1,x]$ 的交集长度 $len$ 并累加 $t_i\cdot \max(len-k+1,0)$。

此时分情况讨论。

1. $L_i>x$
   
>贡献为 $0$。

2. $R_i\le x$
> 交集长度为 $R_i-L_i+1$。我们要统计 $len-k+1>0$ 的部分，解得 $len\ge k$。
> 
> 故条件为：$R_i\le x,R_i-L_i+1\ge k$。
>  
> 贡献为：$t_i(R_i-L_i+1)-(k-1)t_i$。
> 
> 就是二维数点问题。
> 
> 两个树状数组存 $t_i,t_i(R_i-L_i+1)$ 的前缀和，下标为 $R_i$。
> 
> 将区间和询问分别按 $R_i-L_i+1$ 和 $k$ 进行降序排序。遍历询问时不断加入 $len\ge k$ 的区间，查询树状数组上位置 $x$ 的前缀和。

3. $R_i>x$
   
> 交集长度：$x-L_i+1-k+1=x-k+2-L_i>0$
> 
> 解得 $L_i\le x-k+1$。
> 
> 条件：$R_i>x,L_i\le x-k+1$。
> 
> 贡献：$(x-k+2)t_i-t_iL_i$。
> 
> 维护 $t_i,t_iL_i$ 的前缀和，下标为 $L_i$。
> 
> 将区间和询问分别按 $R_i$ 和 $x$ 进行降序排序。遍历询问时不断加入 $R_i>x$ 的区间，查询树状数组上位置 $x-k+1$ 的前缀和。

:::success[AC Code]
```cpp showLineNumbers
#include <bits/stdc++.h>

using namespace std;
using ll = long long;
const int maxn = 1e5 + 10;
struct Op {
	ll l, r, t;
	bool operator < (const Op &o) const {
		return r - l > o.r - o.l;
	}
} op[maxn];
struct Query {
	int id, w, r, k;
	bool operator < (const Query &o) const {
		return k > o.k;
	}
} q[maxn*2];
int a[maxn], stk[maxn], top;
ll ans[maxn];
int n, m, tot;
struct BIT {
	ll b[maxn];
	void init() { memset(b, 0, sizeof(b)); }
	int lowbit(int x) { return x & (-x); }
	void add(int x, ll v) {
		while (x <= n) b[x] += v, x += lowbit(x);
	}
	ll ask(int x) {
		ll ans = 0;
		while (x) ans += b[x], x -= lowbit(x);
		return ans;
	}
} t1, t2;
bool cmp1(Op a, Op b) { return a.r > b.r; }
bool cmp2(Query a, Query b) { return a.r > b.r; }
int main() {
	cin >> n >> m;
	for (int i = 1; i <= n; i++) cin >> a[i];
	for (int i = 1; i <= n; i++) {
		while (top && a[stk[top]] > a[i]) op[stk[top--]].r = i - 1;
		op[i].l = stk[top] + 1;
		stk[++top] = i;
	}
	while (top) op[stk[top--]].r = n;
	for (int i = 1; i <= n; i++) op[i].t = a[i] - max(a[op[i].l-1], a[op[i].r+1]);
	for (int i = 1; i <= m; i++) {
		int l, r, k;
		cin >> l >> r >> k;
		if (l + k - 2 >= k) q[++tot] = {i, -1, l + k - 2, k};
		q[++tot] = {i, 1, r, k};
	}
	sort(op + 1, op + n + 1);
	sort(q + 1, q + tot + 1);
	for (int i = 1, j = 1; i <= tot; i++) {
		while (j <= n && op[j].r - op[j].l + 1 >= q[i].k) {
			t1.add(op[j].r, op[j].t);
			t2.add(op[j].r, op[j].t * (op[j].r - op[j].l + 1));
			j++;
		}
		ans[q[i].id] += (t2.ask(q[i].r) - (q[i].k - 1) * t1.ask(q[i].r)) * q[i].w;
	}
	sort(op + 1, op + n + 1, cmp1);
	sort(q + 1, q + tot + 1, cmp2);
	t1.init(); t2.init();
	for (int i = 1, j = 1; i <= tot; i++) {
		int tmp = q[i].r - q[i].k + 1;
		while (j <= n && op[j].r > q[i].r) {
			t1.add(op[j].l, op[j].t);
			t2.add(op[j].l, op[j].t * op[j].l);
			j++;
		}
		ans[q[i].id] += ((tmp + 1) * t1.ask(tmp) - t2.ask(tmp)) * q[i].w;
	}
	for (int i = 1; i <= m; i++) cout << ans[i] << "\n";
	return 0;
}
```
