## 题意
# 查找 Search

## 题目背景

>   也许，同学间最好的结局就是朋友吧。

$\mu ry$ 是一个可爱的女孩子。

在她所住的小区里有排成一排的 $n$ 个垃圾桶，从左至右第 $i$ 个垃圾桶里都装着编号为 $a_i$ 的垃圾。

$\mu ry$ 不喜欢无序，于是就想把社区里编号和为 $w$ 的垃圾都清在一起。

但是调皮的 $\text{LeverImmy}$ 可能会把某个垃圾桶里的垃圾偷换成另一种。

生气的 $\mu ry$ 想考考 $\text{LeverImmy}$ 一个区间 $[l, r]$ 内是否存在编号和为 $w$ 的垃圾。

但 $\text{LeverImmy}$ 也不会解决这个问题，于是他找到了聪明的你。

## 题目描述

给定 $n$ 个垃圾桶，你需要维护一个数据结构，支持以下操作：

-   `1 pos val` 表示将 第 $pos$ 个垃圾桶里的垃圾的编号换成 $val$；

-   `2 l r` 询问在 $[l\oplus cnt, r\oplus cnt]$ 内是否存在垃圾编号和为 $w$ 的 **两个** 垃圾桶。

其中 $\oplus$ 表示异或运算，$cnt$ 表示在 **此次询问之前**，答案为 `Yes` 的个数。

对于每个操作 2，若存在请输出 `Yes`，不存在请输出 `No`。

值得注意的是，对于所有询问， $w$ 为 **同一个数**。

## 题解

既然我们只需要判断是否存在这样两个垃圾桶，我们只需要这两步：
- 对于每个值维护一个 $set$，然后记录一下后面与当前值配对的数字最近的位置。
- 查询的时候查询当前区间内的最小值是否在区间内即可。

假设当前数字为 $x$，那我们将 $x$ 与 $w-x$ 的值都放在一个 $set$ 里面，注意按照下标从小到大，然后每个数字查一下他后面那个数字（相邻）是否满足条件。

注意这里只查后面相邻的一个位置，而不是满足条件的位置，仔细想想这样就已经足够了。

### 代码

```cpp
const int N = 1e6 + 10;
const int INF = 0x3f3f3f3f;
using namespace std;
struct node {
	int l, r;
	int sum;
	int minn;
} tr[N << 2];
int a[N];
int nxt[N];
void pushup(int rt) {
	tr[rt].minn = min(tr[rt << 1].minn, tr[rt << 1 | 1].minn);
}
void build(int rt, int l, int r) {
	tr[rt].l = l;
	tr[rt].r = r;
	if (l == r) {
		tr[rt].sum = nxt[l];
		tr[rt].minn = nxt[l];
		return;
	}
	int mid = l + r >> 1;
	build(rt << 1, l, mid);
	build(rt << 1 | 1, mid + 1, r);
	pushup(rt);
}

void update(int rt, int x, int val) {
	if (tr[rt].l == tr[rt].r) {
		tr[rt].minn = val;
		return;
	}
	int mid = tr[rt].l + tr[rt].r >> 1;
	if (x <= mid) update(rt << 1, x, val);
	else update(rt << 1 | 1, x, val);
	pushup(rt);
}

int query(int rt, int l, int r) {
	if (l <= tr[rt].l && r >= tr[rt].r) {
		return tr[rt].minn;
	}
	int ans = 1e9;
	int mid = tr[rt].l + tr[rt].r >> 1;
	if (l <= mid) ans = min(ans, query(rt << 1, l, r));
	if (r > mid) ans = min(ans, query(rt << 1 | 1, l, r));
	return ans;
}

int n, m;
set<int> st[N];
int cnt;
int w;

int main() {
	read(n, m);
	read(w);
	for (int i = 1; i <= n; i++) {
		read(a[i]);
		st[min(a[i], w - a[i])].insert(i);
	}
	for (int i = 0; i <= w / 2; i++) st[i].insert(n + 1);
	for (int i = 1; i <= n; i++) {
		set<int>::iterator it = st[min(a[i], w - a[i])].upper_bound(i);
		nxt[i] = (a[*it] + a[i] == w) ? *it : n + 1;
	}
	build(1, 1, n);
	while (m--) {
		int op;
		read(op);
		if (op == 1) {
			int x, y;
			read(x, y);
			st[min(a[x], w - a[x])].erase(x);
			set<int>::iterator it = st[min(a[x], w - a[x])].lower_bound(x);
			if (it != st[min(a[x], w - a[x])].begin()) {
				int last = *(it--);
				nxt[*it] = (a[last] + a[*it] == w) ? last : n + 1;
				update(1, *it, nxt[*it]);
			}
			a[x] = y;
			st[min(y, w - y)].insert(x);
			it = st[min(y, w - y)].upper_bound(x);
			nxt[x] = (a[*it]+a[x] == w)?*it:n+1;
			update(1,x,nxt[x]);
			it = st[min(y,w-y)].lower_bound(x);
			if (it != st[x].begin()) {
				int tmp = *(it--);
				nxt[*it] = (a[tmp] + a[*it] == w) ? tmp : n + 1;
				update(1, *it, nxt[*it]);
			}
		} else if (op == 2) {
			int x,y;
			read(x,y);
			x^=cnt,y^=cnt;
			if(query(1,x,y)<=y){
				cnt++;
				puts("Yes");
			}else{
				puts("No");
			}	
		}
	}


	return 0;
}

```
