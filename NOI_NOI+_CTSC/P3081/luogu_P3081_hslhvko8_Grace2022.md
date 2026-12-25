## 题意
给定 $n$ 条不相交线段，线段的两端分别是 $(x_1, y_1)$、$(x_2, y_2)$，左闭右开（即右端点为空心点）。令 $(p,q)$ 为贝茜当前位置。从第 $1$ 条线段的右端点 $p = {x_2}_1, q = {y_2}_1$ 开始，找到与 $x = p$ 相交、交点纵坐标小于 $q$ 且交点纵坐标最大的线段 $i$，并令 $p = {x_2}_i, q = {y_2}_i$，一直持续这个过程直到不存在这样的 $i$，最后输出贝茜到过的线段数量。

$1 \le n \le 10^5$，坐标范围为 $[0, 10^9]$。

## 思路
设线段 $i$ 当横坐标为 $x$ 时的纵坐标为 $calc(x, i)$，若 $x$ 超出了线段 $i$ 的范围 $calc(x, i) = 0$。

设线段 $i$ 的右端点为 $(p, q)$。

要找到当前线段 $i$ 之下的满足条件的线段 $id$，需要满足以下条件：
- $id$ 的非右端点部分包含了 $i$ 的右端点。即 ${x_1}_{id} \le q \lt {x_2}_{id}$。
- $id$ 与 $x = p$ 的交点的纵坐标比 $i$ 右端点小。即 $calc(p, id) \lt q$。
- $id$ 在满足以上条件下，$calc(p, id)$ 最大。

由最后一点很容易想到李超线段树（因为李超线段树就是干这事得）。如何保证 $id$ 满足条件？

注意到题目保证了线段之间不相交。这意味着，所有在 $x = p$ 下比 $i$ 高的线段一定不会在后续被贝茜走到，否则一定会产生线段相交。可以想象一下，在贝茜往右走的过程中，一定会掉到比她矮的线段上，而原本比她高的线段要被走到只能变得比现在的线段更矮，还要保证覆盖到线段右端点，就会产生相交了。

由此，遇到比 $q$ 更高的线段直接排除掉即可。我们解决了第二点。

第一点的左边界很好处理，让线段以 $x_1$ 从小到大排序，如果要找的当前线段的左端点都比 $p$ 大，说明后面的线段都无法对线段 $i$ 产生贡献。第一点的右边界是自然而然被处理的，因为要是线段右端点比 $p$ 小了，在李超线段树里根本不会被计算到。

综上所述，以线段左端点横坐标从小到大排序，从左到右遍历线段，判掉比 $q$ 高的线段并挨个加入李超线段树，直到遍历到的线段的左端点比 $p$ 大，开始计算当前李超线段树里 $x = p$ 的最高点所在线段，并更新 $p$、$q$、答案计数 $ans$。

注意这里坐标范围很大需要动态开点。

时间复杂度 $O(n \log ^2 V)$，空间复杂度 $O(n \log V)$。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ld long double //注意精度问题 
#define LL long long  
const int N = 1e5 + 5, M = 1e9 + 1;
struct node{
	int x1, y1, x2, y2;
}a[N];
struct line{
	ld k, b;
}P[N];
int cntd;
struct Treenode{
	int ls, rs, id;
}tree[N * 50];
inline ld calc(int x, int id){
	if(id == 0) return 0;
	return P[id].k * x + P[id].b;
}
inline void upd(int id, int rt, int l, int r){
	if(tree[rt].id == 0){
		tree[rt].id = id;
		return;
	}
	int mid = l + r >> 1;
	if(calc(mid, tree[rt].id) < calc(mid, id)) swap(id, tree[rt].id);
	if(calc(l, tree[rt].id) < calc(l, id)) upd(id, tree[rt].ls, l, mid);
	if(calc(r, tree[rt].id) < calc(r, id)) upd(id, tree[rt].rs, mid + 1, r);
}
void Update(int L, int R, int C, int &rt, int l, int r){
	if(rt == 0) rt = ++cntd;
	if(L <= l && r <= R){
		upd(C, rt, l, r);
		return;
	}
	int mid = l + r >> 1;
	if(L <= mid) Update(L, R, C, tree[rt].ls, l, mid);
	if(mid < R) Update(L, R, C, tree[rt].rs, mid + 1, r);
}
pair<ld, int> Query(int x, int rt, int l, int r){
	if(rt == 0) return {0, 0};
	if(l == r) return {calc(x, tree[rt].id), tree[rt].id};
	pair<ld, int> Ans = {calc(x, tree[rt].id), tree[rt].id};
	int mid = l + r >> 1;
	if(x <= mid) Ans = max(Ans, Query(x, tree[rt].ls, l, mid));
	else Ans = max(Ans, Query(x, tree[rt].rs, mid + 1, r));
	return Ans; 
}
int main(){
	ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
	int n, p, q, root = 0, ans = 1;
	cin >> n;
	for(int i = 1; i <= n; ++i){
		cin >> a[i].x1 >> a[i].y1 >> a[i].x2 >> a[i].y2;
		++a[i].x1, ++a[i].x2;
	}
	p = a[1].x2, q = a[1].y2;
	sort(a + 1, a + 1 + n, [](node i, node j){
		return i.x1 < j.x1;
	});
	for(int i = 1; i <= n; ++i){
		while(a[i].x1 > p){
			int id = Query(p, root, 1, M).second;
			if(id == 0){
				cout << ans << '\n';
				return 0;
			}
			p = a[id].x2, q = a[id].y2;
			++ans;
		}
		P[i].k = (ld)(a[i].y2 - a[i].y1) / (a[i].x2 - a[i].x1);
		P[i].b = a[i].y1 - a[i].x1 * P[i].k;
		if(calc(p, i) >= q) continue;
		Update(a[i].x1, a[i].x2 - 1, i, root, 1, M);
	}
	while(1){ //到这里贝茜可能还可以继续往下掉所以需要再用一个while循环计算，当然也可以把这个和上面的for循环合并成一个do-while循环 
		int id = Query(p, root, 1, M).second;
		if(id == 0){
			cout << ans << '\n';
			return 0;
		}
		p = a[id].x2, q = a[id].y2;
		++ans;
	}
	cout << ans << '\n';
	return 0;
}
```
