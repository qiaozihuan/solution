算是独立切了一道紫题吧。线段树调久了。

从部分分入手。

## $n\le 10$

暴力建树。

## $n\le 50$

暴力建树不行了，我们考虑记录两个点在树上的信息。

记 $(x,y)$ 表示深度为 $x$，此深度中从左往右的第 $y$ 个点。$y$ 最大可以到 $2^x$，所以要用 ``long long``。

现在考虑从 $A$ 到 $B$ 最短路应该怎么走。（$A,B$ 的坐标可以）

+ 一定不会绕到更深的点。

+ 在横向行走之前，一定不会向上走。

证明应该是容易的，建议结合图推一下。

我们考虑先让深度大的点向父亲爬到深度相同的地方，然后枚举两个点一起向上的深度，就可以计算了。（实现可以给点按照 $x,2x,2x+1$ 编号）

## $n\le 10^3$

上面做法的瓶颈在于 $y$ 太大存不下。（所以有一种方法是压位高精）

+ 答案的最大值不超过 $2D$。

显然，$A$ 和 $B$ 一直向上跳到根节点是 $2D$。

首先，记录路径（向左/右儿子）表示出 $A$ 和 $B$。我们就需要对 ``L/R`` 操作进行转化。``L`` 为例，考虑找到前面最近的向右子树的路径，将其改为 ``L``，然后再将剩下后面的路径都改为向左。考虑使用栈来维护之。

然后我们将 $n\le 50$ 的做法依据答案最大值限制优化，从 $A$ 和 $B$ 的 LCA 处出发（设编号为 $1$），从上往下走向 $A$ 和 $B$，等到深度 $d$ 时的答案大于最大值 $2D$ 后，直接退出即可。
 
## $n\le 10^5$

上面的瓶颈在于预处理时不停地出栈入栈会达到 $O(n^2)$。

其实 ``L/R`` 操作的本质是查询前面最后的一个 0/1，然后区间修改。

所以想到使用线段树优化，最后单点查询 0/1，再按照上面的方法做就可以了。

或者我们用两个栈存储 0/1 的最后一个位置，需要时直接去栈顶即可。覆盖就直接在栈顶加。这种方法非常好码。

时间复杂度 $O(n\log n)$。代码很冗余不建议看。

-----

```cpp
#include <bits/stdc++.h>
#define lson p << 1
#define rson p << 1 | 1
#define pb push_back
using namespace std;
const int N = 2e5 + 5;
int n, m, depa, depb, cnta, cntb, ans; // 
char a[N], b[N];
int fn1[N], fn2[N];
stack <int> A, B;

struct node {
	int l, r, num1, num0;
	int m0, m1;
	int tag; // -1:不变   
} T[N << 2]; 
void pushdown(int p) {
	if(T[p].tag != -1) {
		T[p << 1].tag = T[p].tag; T[rson].tag = T[p].tag;
		if(T[p].tag == 0) 	
	T[lson].num0 = T[lson].r - T[lson].l + 1, T[lson].num1 = 0, T[lson].m0 = T[lson].r, T[lson].m1 = -1,
	T[rson].num0 = T[rson].r - T[rson].l + 1, T[rson].num1 = 0, T[rson].m0 = T[rson].r, T[rson].m1 = -1;
		else 
	T[lson].num1 = T[lson].r - T[lson].l + 1, T[lson].num0 = 0, T[lson].m1 = T[lson].r, T[lson].m0 = -1,
	T[rson].num1 = T[rson].r - T[rson].l + 1, T[rson].num0 = 0, T[rson].m1 = T[rson].r, T[rson].m0 = -1;
		T[p].tag = -1;
	}
}
void pushup(int p) {
	T[p].num0 = T[lson].num0 + T[rson].num0;
	T[p].num1 = T[lson].num1 + T[rson].num1;
	T[p].m0 = max(T[p << 1].m0, T[p << 1 | 1].m0);
	T[p].m1 = max(T[lson].m1, T[rson].m1);
}
void build(int p, int l, int r) {
	T[p].l = l, T[p].r = r, T[p].num1 = T[p].num0 = 0, T[p].tag = -1;
	T[p].m0 = T[p].m1 = -1;
	if(l == r) return ;	
	int mid = l + r >> 1; 
	build(p << 1, l, mid);
	build(p << 1 | 1, mid + 1, r);
}
void update(int p, int l, int r, int x) { // 区间覆盖 
	if(T[p].l >= l and T[p].r <= r) {
		T[p].tag = x;
		if(x == 0) T[p].num0 = T[p].r - T[p].l + 1, T[p].num1 = 0, T[p].m0 = T[p].r, T[p].m1 = -1;
		if(x == 1) T[p].num1 = T[p].r - T[p].l + 1, T[p].num0 = 0, T[p].m1 = T[p].r, T[p].m0 = -1;
		return ;
	}
	pushdown(p);
	int mid = T[p].l + T[p].r >> 1;
	if(l <= mid) update(p << 1, l, r, x);
	if(r > mid) update(p << 1 | 1, l, r, x);
	pushup(p);
}
int query(int p, int l, int r, int x) {
	if(x == -1) { // 单点查询 
		if(T[p].l == l and T[p].r == l) return (T[p].num0 ? 0 : 1);
		int mid = T[p].l + T[p].r >> 1;
		pushdown(p);
		if(l <= mid) return query(p << 1, l, r, x);
		else return query(p << 1 | 1, l, r, x);
	}  
	else { // 查询前驱 
		if(T[p].l >= l and T[p].r <= r) return (x == 0 ? T[p].m0 : T[p].m1);
		int mid = T[p].l + T[p].r >> 1;
		pushdown(p); int ans = 0;
		if(x == 0) {
			if(r > mid) ans = max(ans, query(p << 1 | 1, l, r, x));
			if(l <= mid) ans = max(ans, query(p << 1, l, r, x));
		}
		if(x == 1) {
            if(r > mid) ans = max(ans, query(p << 1 | 1, l, r, x));
			if(l <= mid) ans = max(ans, query(p << 1, l, r, x));
		}
        return ans;
	}
}
signed main() {
	scanf("%s %s", a + 1, b + 1);
	n = strlen(a + 1), m = strlen(b + 1);
	cnta = cntb = 0;
	build(1, 1, n);
	for(int i = 1;i <= n; ++i) {
		if(a[i] == '1') { ++cnta; update(1, cnta, cnta, 0); } 
		if(a[i] == '2') { ++cnta; update(1, cnta, cnta, 1); }
		if(a[i] == 'U') { --cnta; }
		if(a[i] == 'L') { // 查询前面第一个 R 
			int id = query(1, 1, cnta, 1);
			update(1, id, id, 0);
			update(1, id + 1, cnta, 1);
		} 
		if(a[i] == 'R') {
			int id = query(1, 1, cnta, 0);
			update(1, id, id, 1);
			update(1, id + 1, cnta, 0);
		}
	} // 区间修改为 1/2 + 单点修改 + 查询前面第一个 
	for(int i = 1;i <= cnta; ++i) A.push(query(1, i, i, -1)); 
	build(1, 1, m);
	for(int i = 1;i <= m; ++i) {
		if(b[i] == '1') { ++cntb; update(1, cntb, cntb, 0); } 
		if(b[i] == '2') { ++cntb; update(1, cntb, cntb, 1); }
		if(b[i] == 'U') { --cntb; }
		if(b[i] == 'L') { // 查询前面第一个 R 
			int id = query(1, 1, cntb, 1);
			update(1, id, id, 0);
			update(1, id + 1, cntb, 1);
		} 
		if(b[i] == 'R') {
			int id = query(1, 1, cntb, 0);
			update(1, id, id, 1);
			update(1, id + 1, cntb, 0);
		}
	}
	for(int i = 1;i <= cntb; ++i) { B.push(query(1, i, i, -1)); } 
	if(A.size() < B.size()) swap(A, B);
	ans = A.size() - B.size();  //cout << ans << " ";
	while(A.size() != B.size()) A.pop(); 
	cnta = A.size(), cntb = A.size();
	int tmp = A.size(); 
	while(!A.empty()) {
		fn1[cnta--] = A.top();
		fn2[cntb--] = B.top();
		A.pop(); B.pop();
	}
	for(int i = 1;i <= tmp; ++i) 
		if(fn1[i] != fn2[i]) { 
			int tmp1, tmp2; tmp1 = tmp2 = 1; int sum = 1e9; 
			for(int j = i;j <= tmp; ++j) {
				tmp1 = 2 * tmp1 + fn1[j]; tmp2 = 2 * tmp2 + fn2[j];
				if(abs(tmp2 - tmp1) > 1e6) break ; 
				sum = min(sum, abs(tmp2 - tmp1) + 2 * (tmp - j));
			}
			cout << ans + sum;
			return 0;
		}
	cout << ans;
 	return 0;
}
```
