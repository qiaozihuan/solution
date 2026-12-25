子区间问题考虑扫描线。把询问按照右端点排序，扫到每个点作为右端点时，如果我们能把所有合法的左端点更新答案，就能做到区间查询答案了。

转化题意，区间合法的条件是左右端点都是最值。不妨假设右端点是最大值，左端点是最小值，另一种情况用同样方法处理就行了。

考虑枚举右端点 $r$。我们要使得 $a_r$ 为右端点，那么找到左边第一个比它大的数，记作 $lef_r$，那么左端点 $l$ 需要满足 $l \in [lef_r+1,r]$。

除此之外，$l$ 还需要满足 $a_l$ 是区间 $[l,r]$ 的最小值。考虑 $r$ 固定时区间 $[l,r]$ 的最小值，一定是从 $r$ 开始，不断跳左边第一个小于等于它的数能跳到的点，换句话说，就是维护一个权值单调递减（非严格）的单调栈，在 $r$ 处时这个单调栈里面所有的点。

如果只有第一个限制，我们直接区间赋值就可以了。具体来说，在线段树的每个结点维护子树里面所有点作为左端点时，长度的最大值。设这个结点代表的区间是 $[l,r]$，当前更新的右端点是 $R$，那么直接把这个结点的答案更新为 $R-l+1$（因为要求长度最大，所以选左端点肯定更优），并且把 $R$ 放到区间赋值的 tag 里面就好了。pushup 和 pushdown 都是类似的操作。

加上第二个限制，那么合法的点就不是连续的了。对于一个点，在它变为合法和变成不合法的时候，我们都在线段树上打一个标记，表示这个点能否作为合法的左端点。在进行区间覆盖的时候，我们就不能把当前结点的答案更新为 $R-l+1$ 了，而要改成 $R-L_k+1$，其中 $L_k$ 表示这个子树里面最左端合法的点，这个是容易维护的。

然后查询的时候，直接查询区间 $[l,r]$ 的最大值就好了。时间复杂度 $O(n \log n)$。

### Code：

```c++
#include <bits/stdc++.h>
using namespace std;
int n, q, l, r, a[500010], ans[500010];
struct Query{
	int l, id;
};
vector <Query> ask[500010];
stack <int> st1, st2;
struct segment{
	#define lc(x) x<<1
	#define rc(x) x<<1|1
	int d[2000010], lef[2000010], tag[2000010];
	void clear(){
		for (int i=1; i<=n*4; i++){
			d[i] = lef[i] = tag[i] = 0;
		}
	}
	void pushup(int k){
		d[k] = max(d[lc(k)], d[rc(k)]);
		lef[k] = min(lef[lc(k)], lef[rc(k)]);
	}
	void pushdown(int k){
		if (tag[k]){
			tag[lc(k)] = tag[rc(k)] = tag[k];
			d[lc(k)] = max(d[lc(k)], tag[k] - lef[lc(k)] + 1);
			d[rc(k)] = max(d[rc(k)], tag[k] - lef[rc(k)] + 1);
			tag[k] = 0;
		}
	}
	void modify(int k, int l, int r, int x, int y){
		if (l == r){
			lef[k] = y;
			return ;
		}
		pushdown(k);
		int mid = l + r >> 1;
		if (x <= mid) modify(lc(k), l, mid, x, y);
		else modify(rc(k), mid+1, r, x, y);
		pushup(k);
	}
	void modifyadd(int k, int l, int r, int x, int y, int val){
		if (x <= l && r <= y){
			d[k] = max(d[k], val - lef[k] + 1), tag[k] = val;
			return ;
		}
		pushdown(k);
		int mid = l + r >> 1;
		if (x <= mid) modifyadd(lc(k), l, mid, x, y, val);
		if (y > mid) modifyadd(rc(k), mid+1, r, x, y, val);
		pushup(k);
	}
	int query(int k, int l, int r, int x, int y){
		if (x <= l && r <= y) return d[k];
		pushdown(k);
		int mid = l + r >> 1, ret = 0;
		if (x <= mid) ret = max(ret, query(lc(k), l, mid, x, y));
		if (y > mid) ret = max(ret, query(rc(k), mid+1, r, x, y));
		return ret;
	}
}S;
int main(){
	scanf ("%d", &n);
	for (int i=1; i<=n; i++){
		scanf ("%d", &a[i]);
	}
	scanf ("%d", &q);
	for (int i=1; i<=q; i++){
		scanf ("%d%d", &l, &r);
		ask[r].push_back((Query){l, i});
	}
	for (int i=1; i<=n; i++){
		while (!st1.empty() && a[st1.top()] <= a[i]) st1.pop();
		while (!st2.empty() && a[st2.top()] > a[i]){
			S.modify(1, 1, n, st2.top(), 1e9);
			st2.pop();
		}
		S.modify(1, 1, n, i, i);
		int lef;
		if (st1.empty()) lef = 0;
		else lef = st1.top();
		S.modifyadd(1, 1, n, lef+1, i, i);
		for (int j=0; j<ask[i].size(); j++){
			int l = ask[i][j].l, id = ask[i][j].id;
			ans[id] = max(ans[id], S.query(1, 1, n, l, i));
		}
		st1.push(i); st2.push(i);
	}
	S.clear();
	while (!st1.empty()) st1.pop();
	while (!st2.empty()) st2.pop();
	for (int i=1; i<=n; i++){
		while (!st1.empty() && a[st1.top()] >= a[i]) st1.pop();
		while (!st2.empty() && a[st2.top()] < a[i]){
			S.modify(1, 1, n, st2.top(), 1e9);
			st2.pop();
		}
		S.modify(1, 1, n, i, i);
		int lef;
		if (st1.empty()) lef = 0;
		else lef = st1.top();
		S.modifyadd(1, 1, n, lef+1, i, i);
		for (int j=0; j<ask[i].size(); j++){
			int l = ask[i][j].l, id = ask[i][j].id;
			ans[id] = max(ans[id], S.query(1, 1, n, l, i));
		}
		st1.push(i); st2.push(i);
	}
	for (int i=1; i<=q; i++){
		printf ("%d\n", ans[i]);
	}
	return 0;
}

```
