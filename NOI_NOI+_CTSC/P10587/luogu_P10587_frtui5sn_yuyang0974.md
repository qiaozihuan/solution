:::info[闲话]

小 Y 这家伙叽里咕噜说什么呢。

本题应当是练习“复杂线段树信息与标记的合并与下传”的好题了。

:::

### 理论上

我们观察题面，发现如果要硬维护的话好像只能暴力。

不妨考虑发现性质：小 Y 只喜欢 5 个数字：$42,424,4242,42424,424242$，很少。

考虑势能线段树。

:::info[啥是势能线段树]

势能线段树是一种特殊的线段树，用于处理一些复杂的区间操作，如区间开根号、区间取对数等。特点是对每个节点的**修改次数有限**（也就是势能函数）。通过这种方式，可以有效地减少时间复杂度。

对于势能线段树，一般看上去都很暴力很不正确，但是在正确分析势能后可以放心使用。

:::

我们目前有两个势能函数：$\varphi_1$ 和 $\varphi_2$，分别表示加法势能和乘法势能。

对于每次加法，如果某个数跨过了某一个喜欢的数字，则势能函数 $-1$。

对于每次乘法，我们直接定义势能函数 $\varphi_2 = \log_2{a}$，则每次乘法至少 $-1$。

同时，若 $\varphi_1$ 减小，$\varphi_2$ 不会增大；$\varphi_2$ 同理。所以两种操作杂糅不会互相影响势能的分析。

对于每次区间推平，我们可以把区间推平所更新到的线段树节点看做**加入了** $\pmb{q\log_2{n}}$ **个新节点**。之后的操作，只要这个线段树节点一直是作为整体被更新（就是 `ql <= l && qr >= r`），那我们就把这个区间当作一个点一起更新（具体就是，如果这个区间所有数都一样，则可以统一更新。可以用最大值等于最小值来判断，但是我没有用这种方法）。

通过以上分析：每个点（**包括新结点**）的 $\varphi_1$ 至多减 $5$ 次，而由于题目保证了值域范围，$\varphi_2$ 至多减 $\log_2{a}$ 次。而节点总数为 $O(n + q\log{n})$ 级别的，故总时间复杂度为 $O(n\log{V} + q\log{n}\log{V})$。

### 实践上

对于区间推平后的线段树节点，一定得作为一个整体被更新。具体，你可以打个标记，表示这个区间已经被整体推平。然后更新的时候，若已经被推平，则所有数就相同了，可以整体处理。

对于区间加，我们可以维护一个 $\Delta$ 表示和“比第一个比自己第一个大的目标值”差了多少。然后维护区间的最小 $\Delta$，如果爆了就递归下去，否则打标记即可。

对于区间乘，直接暴力往下即可。同时注意也得判当前节点是否是一个整体（也就是是否有“已推平”标记）。

要注意的一点：

- 我们的 $\varphi_2$ 分析为何正确，因为在乘数大于 $2$ 的时候 $\varphi_2$ 总是至少 $-1$。所以，在乘数为 $1$ 的时候，请忽略这次操作不要暴力更新，否则势能就假掉了。

### 代码

:::success[code]
```cpp
// 仅包含主体部分
// 含部分注释

int n, m;
constexpr int maxn = 5e5 + 5;
int a[maxn];

constexpr int love[6] = {42, 424, 4242, 42424, 424242, 500001};
int love_pl[maxn];

struct node {
	int min_Threshold, min_Threshold_cnt; // 最小阈值 和 最小阈值个数
	int minx, maxx; // 最值（这个 maxx 纯没用，我只用到了 minx）
	node(int _min_Threshold = 0, int _min_Threshold_cnt = 0, int _minx = 0, int _maxx = 0) :
		min_Threshold(_min_Threshold), min_Threshold_cnt(_min_Threshold_cnt), minx(_minx), maxx(_maxx) {}
} tree[maxn << 2];
int add[maxn << 2], mul[maxn << 2], upd[maxn << 2];
// 标记优先级：upd > mul > add
#define half (l + r) >> 1
#define lc rt << 1
#define rc rt << 1 | 1
#define lson lc, l, mid
#define rson rc, mid + 1, r
#define QL lson, ql, qr
#define QR rson, ql, qr
#define me rt, l, r
void up(int rt) {
	tree[rt].minx = min(tree[lc].minx, tree[rc].minx);
	tree[rt].maxx = max(tree[lc].maxx, tree[rc].maxx);
	tree[rt].min_Threshold = min(tree[lc].min_Threshold, tree[rc].min_Threshold);
	// 取最小阈值
    if(tree[lc].min_Threshold == tree[rc].min_Threshold) {
		tree[rt].min_Threshold_cnt = tree[lc].min_Threshold_cnt + tree[rc].min_Threshold_cnt;
	}
	else if(tree[lc].min_Threshold < tree[rc].min_Threshold) {
	    tree[rt].min_Threshold_cnt = tree[lc].min_Threshold_cnt;
	}
	else {
	    tree[rt].min_Threshold_cnt = tree[rc].min_Threshold_cnt;
	}
}
void build(int rt, int l, int r) {
	add[rt] = 0;
	mul[rt] = 1;
	upd[rt] = 0;
	if(l ^ r) {
		int mid = half;
		build(lson);
		build(rson);
		up(rt);
	}
	else {
		tree[rt] = node(love[love_pl[a[l]]] - a[l], 1, a[l], a[l]);
	}
}
void down(int rt, int l, int r) {
	if(upd[rt]) { // 区间直接推平即可，信息全部统一
		upd[lc] = upd[rt];
		upd[rc] = upd[rt];
		add[lc] = add[rc] = 0;
		mul[lc] = mul[rc] = 1;
		int mid = half;
		tree[lc] = tree[rc] = node(love[love_pl[upd[rt]]] - upd[rt], 0, upd[rt], upd[rt]);
		tree[lc].min_Threshold_cnt = mid - l + 1;
		tree[rc].min_Threshold_cnt = r - mid;
	}
	if(mul[rt] ^ 1) { // 有 mul 标记的前提，是有 upd 标记（因为若没有 upd 标记，乘法就是是直接整体暴力），所以直接暴力改，一定是整个区间！
		mul[lc] *= mul[rt];
		mul[rc] *= mul[rt];
		add[lc] *= mul[rt];
		add[rc] *= mul[rt];
		tree[lc].minx *= mul[rt];
		tree[rc].minx *= mul[rt];
		tree[lc].maxx *= mul[rt];
		tree[rc].maxx *= mul[rt];
		tree[lc].min_Threshold = tree[rc].min_Threshold = love[love_pl[tree[rt].minx]] - tree[rt].minx;
		mul[rt] = 1;
	}
	if(add[rt]) { // 两种情况：1.势能足够、可以直接减时打上的懒标记  2.upd 后的整体更新、静态标记，我们得稍加讨论
		add[lc] += add[rt];
		add[rc] += add[rt];
		tree[lc].minx += add[rt];
		tree[rc].minx += add[rt];
		tree[lc].maxx += add[rt];
		tree[rc].maxx += add[rt];
		if(upd[rt]) { // 如果是一个整体，则整体更新，势能推平
			tree[lc].min_Threshold = tree[rc].min_Threshold = love[love_pl[tree[lc].minx]] - tree[lc].minx;
		}
		else { // 否则就不是一个整体，直接懒标记更新即可
			tree[lc].min_Threshold -= add[rt];
			tree[rc].min_Threshold -= add[rt];
		}
		add[rt] = 0;
	}
	upd[rt] = 0;
}
void Add(int rt, int l, int r, int ql, int qr, int v) { // 区间加
    if(!(l ^ r)) { // 边界
        tree[rt].minx += v;
        tree[rt].maxx += v;
        tree[rt].min_Threshold = love[love_pl[tree[rt].minx]] - tree[rt].minx;
        return;
    }
	if(ql <= l && qr >= r) {
		if(upd[rt]) { // 整体更新
			add[rt] += v;
			tree[rt].minx += v;
			tree[rt].maxx += v;
			tree[rt].min_Threshold = love[love_pl[tree[rt].minx]] - tree[rt].minx;
		}
		else if(tree[rt].min_Threshold >= v) { // 阈值充足
			add[rt] += v;
			tree[rt].minx += v;
			tree[rt].maxx += v;
			tree[rt].min_Threshold -= v;
		}
		else { // 不为整体且势能不充足
			down(me);
			int mid = half;
			Add(QL, v);
			Add(QR, v);
			up(rt);
		}
		return;
	}
	down(me);
	int mid = half;
	if(ql <= mid) Add(QL, v);
	if(qr > mid) Add(QR, v);
	up(rt);
}
void Mul(int rt, int l, int r, int ql, int qr, int v) { // 区间乘
    if(!(l ^ r)) { // 边界
		tree[rt].minx *= v;
		tree[rt].maxx *= v;
		tree[rt].min_Threshold = love[love_pl[tree[rt].minx]] - tree[rt].minx;
		return;
	}
	if(ql <= l && qr >= r) {
		if(upd[rt]) { // 整体更新
			tree[rt].minx *= v;
			tree[rt].maxx *= v;
			tree[rt].min_Threshold = love[love_pl[tree[rt].minx]] - tree[rt].minx;
			mul[rt] *= v;
			add[rt] *= v;
		}
		else { // 否则直接暴力乘
			down(me);
			int mid = half;
			Mul(QL, v);
			Mul(QR, v);
			up(rt);
		}
		return;
	}
	down(me);
	int mid = half;
	if(ql <= mid) Mul(QL, v);
	if(qr > mid) Mul(QR, v);
	up(rt);
}
void update(int rt, int l, int r, int ql, int qr, int v) { // 区间推平
    if(ql <= l && qr >= r) { // 这个直接用正常区间更新的套路即可
		upd[rt] = v;
		add[rt] = 0;
		mul[rt] = 1;
		tree[rt] = node(love[love_pl[v]] - v, r - l + 1, v, v);
		return;
	}
	down(me);
	int mid = half;
	if(ql <= mid) update(QL, v);
	if(qr > mid) update(QR, v);
	up(rt);
}
int query(int rt, int l, int r, int ql, int qr) { // 区间查询
	if(ql <= l && qr >= r) {
		if(!tree[rt].min_Threshold) return tree[rt].min_Threshold_cnt;
		else return 0;
	}
	down(me);
	int mid = half, ans = 0;
	if(ql <= mid) ans += query(QL);
	if(qr > mid) ans += query(QR);
	return ans;
}

int main() {
    read(n, m);
	for(int i = 1; i <= n; i ++) read(a[i]);
    // 预处理 第一个比自己大的喜欢的数 的 序号
	for(int i = 1; i <= love[0]; i ++) love_pl[i] = 0;
	for(int i = love[0] + 1; i <= love[1]; i ++) love_pl[i] = 1;
	for(int i = love[1] + 1; i <= love[2]; i ++) love_pl[i] = 2;
	for(int i = love[2] + 1; i <= love[3]; i ++) love_pl[i] = 3;
	for(int i = love[3] + 1; i <= love[4]; i ++) love_pl[i] = 4;
	for(int i = love[4] + 1; i <= love[5]; i ++) love_pl[i] = 5;
	build(1, 1, n);
	for(int i = 1, op, l, r, x; i <= m; i ++) {
		read(op, l, r);
		if(op == 1) {
			read(x);
			Add(1, 1, n, l, r, x);
		}
		else if(op == 2) {
			read(x);
			if(x ^ 1) Mul(1, 1, n, l, r, x);
		}
		else if(op & 1) {
			read(x);
			update(1, 1, n, l, r, x);
		}
		else {
			printf("%d\n", query(1, 1, n, l, r));
		}
	}
	return 0;
}
```
:::
