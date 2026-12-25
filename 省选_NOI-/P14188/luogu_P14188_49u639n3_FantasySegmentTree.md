dmy 模拟赛出的，赛时没做出来，/fn。

比较容易想到的方法应该是拆位线段树维护，但是这样的时间复杂度为 $O(n \log n \log V)$，显然过不了。

考虑把不同位的信息合并到一起，当且仅当某一个区间的某一个位只有 $1$ 个数为 $0$ 时，可以去掉这个数从而变成 $1$，所以可以维护区间 $1$ 的并集 $s_{x}$（即 $a_l \land a_{l+1} \land \cdots \land a_r$）以及区间中只有一个 $0$ 的位置集合 $u_x$。考虑合并，设 $lx,rx$ 为 $x$ 节点的左右儿子，则

$$s_x\gets s_{lx} \land s_{rx}$$

$$u_x \gets  (u_{lx} \land s_{rx})\lor (u_{rx} \land s_{lx})$$

初始化：对于叶子节点 $t$，设其在原数组中的对应位置为 $l$，有 $s_t=a_l,u_x=U \oplus a_l$，其中 $U$ 为全集。

对于操作 1，设与值为 $p$，则 $s_x \gets s_x \land p$，对于非叶子节点，$u_x \gets u_x \land p$，因为在 $p=0$ 的位置全部变成 $0$ 了，不符合条件。对于叶子节点，在 $s_x$ 赋值后令 $u_x \gets U \oplus s_x$ 即可。

对于操作 2，直接单点修改即可。

对于操作 3，先求出区间 $[l,r]$ 的 $u$ 值，取出最高位，答案显然为去除最高位为 $0$ 的数之后其他位置的与值。如何找到最高位为 $0$ 的数？线段树上二分即可。

时间复杂度比较玄学，不知道是 $O(n \log n)$ 还是 $O(n \log^2 n)$。具体可能取决于写法。

```cpp
#include <iostream>
#include <cstdlib>
#define U 9223372036854775807ll // 2 ^ 63 - 1
using namespace std;

typedef long long ll;

int n, q;
ll a[1000005];

struct node {
	int l, r;
	ll cap, one, lazy;// cap : $\cap$ one: 恰好有一个为 0 的位的集合 
}b[4000005];

ll high_bit(ll x) {
	for(int i = 62; i >= 0; i--) {
		if((x >> i) & 1) return i;
	}
    return -1;
}

inline long long read() {
    long long x = 0, f = 1; char ch = getchar();
    while(ch < '0' || ch > '9') {if (ch == '-') f = -1; ch = getchar(); }
    while(ch >= '0' && ch <= '9') x = x * 10 + ch - 48, ch = getchar();
    return x * f;
}

void push_up(int x) {
	b[x].cap = b[x << 1].cap & b[x << 1 | 1].cap;
	b[x].one = (b[x << 1].one & b[x << 1 | 1].cap) | (b[x << 1].cap & b[x << 1 | 1].one);
}

void push_down(int x) {
	int lx = x << 1, rx = x << 1 | 1;
	if(b[x].lazy != U) {
		b[lx].cap &= b[x].lazy;
		b[rx].cap &= b[x].lazy;
		b[lx].one = (b[lx].l == b[lx].r) ? (U ^ b[lx].cap) : (b[lx].one & b[x].lazy);
		b[rx].one = (b[rx].l == b[rx].r) ? (U ^ b[rx].cap) : (b[rx].one & b[x].lazy);
		b[lx].lazy &= b[x].lazy;
		b[rx].lazy &= b[x].lazy;
		b[x].lazy = U;
	}
}

void build(int l, int r, int x) {
	b[x].l = l, b[x].r = r;
	b[x].lazy = U;
	if(l == r) {
		b[x].cap = a[l], b[x].one = U ^ a[l];
		return;
	}
	int mid = (l + r) >> 1;
	build(l, mid, x << 1);
	build(mid + 1, r, x << 1 | 1);
	push_up(x);
}

void change0(int l, int r, ll p, int x) { // 把 [l, r] & p 
	if(b[x].l > r || b[x].r < l) return;
	if(b[x].l >= l && b[x].r <= r) {
		b[x].cap = b[x].cap & p;
		if(b[x].l == b[x].r) b[x].one = U - b[x].cap;
		else b[x].one = b[x].one & p;
		b[x].lazy &= p;
		return;
	}
	push_down(x);
	change0(l, r, p, x << 1);
	change0(l, r, p, x << 1 | 1);
	push_up(x);
} 

void change1(int id, ll p, int x) {
	if(b[x].l > id || b[x].r < id) return;
	if(b[x].l == b[x].r) {
		b[x].cap = p;
		b[x].one = U - p;
		return;
	}
	push_down(x);
	change1(id, p, x << 1);
	change1(id, p, x << 1 | 1);
	push_up(x);
}

node queryone(int l, int r, int x) {
//	cout << b[x].l << " " << b[x].r << "\n"; 
	node res;
	if(l > r) {
		res.cap = U;
		return res;
	}
	if(b[x].l >= l && b[x].r <= r) return b[x];
	push_down(x);
	int mid = (b[x].l + b[x].r) >> 1;
	if(r <= mid) return queryone(l, r, x << 1);
	else if(l > mid) return queryone(l, r, x << 1 | 1);
	else {
		node lx = queryone(l, r, x << 1), rx = queryone(l, r, x << 1 | 1);
		res.cap = lx.cap & rx.cap;
		res.one = (lx.one & rx.cap) | (rx.one & lx.cap);
		return res;
	}
}

int querytwo(int l, int r, int k, int x) {
	if(l > r) return U;
	if(b[x].l == b[x].r) return b[x].l;
	push_down(x);
	int mid = (b[x].l + b[x].r) >> 1;
	if(l > mid) return querytwo(l, r, k, x << 1 | 1);
	else if(r <= mid) return querytwo(l, r, k, x << 1);
	else {
		if(queryone(l, mid, x << 1).cap & (1ll << k)) return querytwo(mid + 1, r, k, x << 1 | 1); // 这里写 x<<1 还是 1 我不知道有没有影响 
		else return querytwo(l, mid, k, x << 1);
	}
}

int main() {
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	n = read(), q = read();
	for(int i = 1; i <= n; i++) a[i] = read();
	build(1, n, 1);
	while(q--) {
		int op = read(), l, r;
		long long x;
		if(op == 1) {
			l = read(), r = read(), x = read();
			change0(l, r, x, 1);
		} else if(op == 2) {
			l = read(), x = read();
			change1(l, x, 1);
		} else {
			l = read(), r = read();
			node res = queryone(l, r, 1);
			int st = high_bit(res.one);
            if(st == -1) {
                cout << queryone(l, r, 1).cap << "\n";
                continue;
            }
			int pos = querytwo(l, r, st, 1);
			cout << (queryone(l, pos - 1, 1).cap & queryone(pos + 1, r, 1).cap) << "\n";
		}
	}
}
```
