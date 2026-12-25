# 思路
~~由于题面上有平衡树，所以用平衡树。~~

我使用序列之王——~~splay~~ fhq_treap 来写这道题，对于 fhq_treap 来说，这题的代码难度十分低。

常规的平衡树按照元素的大小来决定其在左子树还是右子树。在本题中则不一样。

发现本题所需的操作与元素大小没有关系，而是与元素间的相对位置有很大关系。所以考虑以**元素下标**为关键字建立平衡树。这样可以方便我们进行后续的操作。
## 区间反转
以下所说大小均指下标大小。

首先考虑区间反转过后到底发生了什么。

对于一个序列：$1$，$2$，$3$，$4$，$5$。

将其反转后得到：$5$，$4$，$3$，$2$，$1$。

发现任意两个元素的大小关系发生了颠倒。

回忆一下二叉搜索树的性质：
> 比根节点小的元素都在左子树上，比根节点大的元素都在右子树上。

当反转后，所有元素的大小关系颠倒，那么原本大于根节点的都变为了小于根节点的，原本小于根节点的都变为了大于根节点的。
### 实现
那么很显然，对于区间反转操作，只要将该区间内的元素分裂出来，然后将其左右儿子颠倒，同时递归下去即可，无需像其他平衡树一样的复杂操作。~~所以 fhq-treap yyds！~~

考虑在平衡树上加上懒标记。显然交换两次后相当于没交换，所以可以用异或维护懒标记。懒标记下放时只需交换左右儿子即可。
### 代码

```cpp
void pd(ll id){//push_down
	if(tr[id].lazy){
		swap(lson,rson);
		tr[lson].lazy^=tr[id].lazy;
		tr[rson].lazy^=tr[id].lazy;
		tr[id].lazy=0;
	}
}
```
~~非常简单~~。
# 正确性证明
平衡树的实质是维护左右子树的大小关系，即 $w_{left}<w_{root}<w_{right}$。而区间反转就是将所有这样的关系颠倒。因而交换区间内所有节点的左右儿子即可。
# 时间复杂度分析
每次操作只需将要反转的区间分裂出来，然后打上懒标记即可，复杂度 $O(\log n)$。下放懒标记时间复杂度 $O(1)$。

所以总的时间复杂度为 $O(n\log n)$。
# 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define lson tr[id].ls
#define rson tr[id].rs
#define il inline
il void write(ll x) {
	if (x < 0) {
		putchar('-');
		x = -x;
	}
	if (x > 9)write(x / 10);
	putchar(x % 10 + 48);
}
il ll read() {
	char ch = getchar();
	ll f = 1, x = 0;
	while (ch < 48 || ch > 57) {
		if (ch == '-')f = -1;
		ch = getchar();
	}
	while (ch >= 48 && ch <= 57) {
		x = x * 10 + ch - 48;
		ch = getchar();
	}
	return x * f;
}
const ll N = 100009;
ll n, m;
struct TREE {
	ll ls, rs;
	bool lazy;
	ll v, siz, p;
} tr[N];
ll cnt, root;
void pu(ll id) {
	tr[id].siz = tr[lson].siz + tr[rson].siz + 1;
}
void pd(ll id) {
	if (tr[id].lazy) {
		swap(lson, rson);
		tr[lson].lazy ^= tr[id].lazy;
		tr[rson].lazy ^= tr[id].lazy;
		tr[id].lazy = 0;
	}
}
il void fen(ll id, ll x, ll &l, ll &r) { //将前x个与第x+1到n个节点分开
	if (!id) {
		l = r = 0;
		return;
	}
	pd(id);
	if (x >= tr[lson].siz + 1) {
		l = id;
		fen(rson, x - tr[lson].siz - 1, tr[id].rs, r);
	} else {
		r = id;
		fen(lson, x, l, tr[id].ls);
	}
	pu(id);
}
il ll he(ll u, ll v) {
	if (u == 0 || v == 0)return u + v;
	pd(u);
	pd(v);
	if (tr[u].p <= tr[v].p) {
		tr[u].rs = he(tr[u].rs, v);
		pu(u);
		return u;
	} else {
		tr[v].ls = he(u, tr[v].ls);
		pu(v);
		return v;
	}
}
il void new_node(ll x) {
	cnt++;
	tr[cnt].v = x;
	tr[cnt].siz = 1;
	tr[cnt].p = rand();
}
il void dfs(ll id) {
	if (!id)return;
	if (tr[id].lazy) {
		swap(tr[id].ls, tr[id].rs);
		tr[lson].lazy = tr[lson].lazy ? 0 : 1;
		tr[rson].lazy = tr[rson].lazy ? 0 : 1;
		tr[id].lazy = 0;
	}
	dfs(lson);
	write(tr[id].v);
	putchar(' ');
	dfs(rson);
}
int main() {
	n = read();
	m = read();
	for (int i = 1; i <= n; i++) {
		new_node(i);
		root = he(root, cnt);
	}
	for (int i = 1; i <= m; i++) {
		ll l = read(), r = read();
		ll lr, rr, mr;
		fen(root, r, lr, rr);
		fen(lr, l - 1, lr, mr);
		tr[mr].lazy = tr[mr].lazy ? 0 : 1;
		root = he(he(lr, mr), rr);
	}
	dfs(root);
	return 0;
}
```
