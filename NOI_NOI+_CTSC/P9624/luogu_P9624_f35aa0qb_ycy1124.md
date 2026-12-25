### 思路
首先我们容易贪心的将题目变为找到一个区间 $[a,b](a\le 0\le b)$ 和一个区间 $[c,d](c\le 0\le d)$ 满足 $\forall (x_i,y_i),x_i\in[a,b]\lor y_i\in[c,d]$，答案是 $\min(|a|,b)+\min(|c|,d)+|a|+b+|c|+d$。注意到所有的 $a,b,c,d$ 一定等于某个 $x_i$ 或 $y_i$。这个 min 有点恶心考虑怎么把它丢掉。不妨令 $|a|>b,|c|>d$，答案为 $|a|+2b+|c|+2d$。考虑此时将所有 $x_i > 0$ 的 $x_i$ 变为 $2x_i$。$y$ 同理，那么此时我们的答案变成了 $|a|+b+|c|+d$。对于其他情况我们也可以类似的将 $x_i$ 或 $y_i$ 乘二，此时我们的问题变成了找到最小的 $|a|+b+|c|+d$。

注意到确定了 $[a,b]$ 后 $[c,d]$ 也是确定的，因此我们可以考虑先随便扫描线一个 $a$，然后维护每一个 $b$ 的答案。注意到 $[c,d]$ 实际上就是没有被 $[a,b]$ 覆盖的点的 $y$ 的最小最大值。考虑这个怎么做，注意到当 $b$ 固定的时候，那些 $x_i > b$ 的节点一定没有被覆盖。同时，对于所有的 $x_i < a$ 的节点无论 $b$ 是多少一定没有被覆盖。因此我们只需要在扫描线的同时维护 $c=\max(c,v),d=\max(d,v),\max(c_i+d_i+x_i)$ 两个操作一种值即可。考虑如何维护这个，注意到我们的 $c_i,d_i$ 是单调不升的，因此我们每次修改实际上改的是一段前缀。注意到每次只会修改一个值，因此考虑维护 $mnx,mncx,mndx,mncdx$ 四种值表示最小的 $x_i,c_i+x_i,d_i+x_i,c_i+d_i+x_i$，当修改了 $c$，就可以用 $mnx,mndx$ 来更新被修改的值。修改 $d$ 同理。复杂度 $O(n\log n)$。
### 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N = 1e5 + 5;
int n, ans = 1e18;
struct Node {
	int l, r, a, b, x, ax, bx, abx, tg1, tg2;
} tr[N << 2];
struct node {
	int x, y;
} a[N];
bool cmp(node x1, node x2) {
	return x1.x < x2.x;
}
#define mid (tr[p].l + tr[p].r >> 1)
#define ls(p) (p << 1)
#define rs(p) (p << 1 | 1)
void Push_Up(int p) {
	tr[p].a = max(tr[ls(p)].a, tr[rs(p)].a);
	tr[p].b = max(tr[ls(p)].b, tr[rs(p)].b);
	tr[p].x = min(tr[ls(p)].x, tr[rs(p)].x);
	tr[p].ax = min(tr[ls(p)].ax, tr[rs(p)].ax);
	tr[p].bx = min(tr[ls(p)].bx, tr[rs(p)].bx);
	tr[p].abx = min(tr[ls(p)].abx, tr[rs(p)].abx);
}
void addtg1(int p, int v) {
	tr[p].tg1 = max(tr[p].tg1, v);
	tr[p].a = max(tr[p].a, v);
	tr[p].ax = tr[p].a + tr[p].x;
	tr[p].abx = tr[p].bx + tr[p].a;
}
void addtg2(int p, int v) {
	tr[p].tg2 = max(tr[p].tg2, v);
	tr[p].b = max(tr[p].b, v);
	tr[p].bx = tr[p].b + tr[p].x;
	tr[p].abx = tr[p].ax + tr[p].b;
}
void Push_Down(int p) {
	if(tr[p].tg1) {
		addtg1(ls(p), tr[p].tg1);
		addtg1(rs(p), tr[p].tg1);
		tr[p].tg1 = 0;
	}
	if(tr[p].tg2) {
		addtg2(ls(p), tr[p].tg2);
		addtg2(rs(p), tr[p].tg2);
		tr[p].tg2 = 0;
	}
}
void Build(int p, int l, int r) {
	tr[p] = {l, r, 0, 0, 0, 0, 0, 0, 0, 0};
	if(tr[p].l == tr[p].r) {
		if(a[l].x >= 0) {
			tr[p].ax = tr[p].bx = tr[p].abx = tr[p].x = a[l].x;
		}
		else {
			tr[p].ax = tr[p].bx = tr[p].abx = tr[p].x = 1e10;
		}
		return;
	}
	Build(ls(p), l,  mid);
	Build(rs(p), mid + 1, r);
	Push_Up(p);
}
int Push_Date1(int p, int l, int r, int v) {
	if(tr[p].l >= l && tr[p].r <= r && tr[p].a <= v) {
		addtg1(p, v);
		return 1;
	}
	if(tr[p].l == tr[p].r) {
		return 0;
	}
	Push_Down(p);
	int op;
	if(r <= mid) {
		op = Push_Date1(ls(p), l, r, v);
	}
	else if(l > mid) {
		op = Push_Date1(rs(p), l, r, v);
	}
	else {
		op = Push_Date1(rs(p), l, r, v);
		if(op) {
			op = Push_Date1(ls(p), l, r, v);
		}
	}
	Push_Up(p);
	return op;
}
int Push_Date2(int p, int l, int r, int v) {
	if(tr[p].l >= l && tr[p].r <= r && tr[p].b <= v) {
		addtg2(p, v);
		return 1;
	}
	if(tr[p].l == tr[p].r) {
		return 0;
	}
	Push_Down(p);
	int op;
	if(r <= mid) {
		op = Push_Date2(ls(p), l, r, v);
	}
	else if(l > mid) {
		op = Push_Date2(rs(p), l, r, v);
	}
	else {
		op = Push_Date2(rs(p), l, r, v);
		if(op) {
			op = Push_Date2(ls(p), l, r, v);
		}
	}
	Push_Up(p);
	return op;
}
void Solve() {
	// cout << '\n';
	// for(int i = 1; i <= n; i ++) {
	// 	cout << a[i].x << ' ' << a[i].y << '\n';
	// }
	Build(1, 1, n);
	for(int i = 1; i <= n; i ++) {
		if(a[i].x > 0) {
			// cout << 1 << ' ' << i - 1 << endl;
			if(a[i].y > 0) {
				// cout << "1: " << 1 << ' ' << i - 1 << ' ' << a[i].y << '\n';
				Push_Date1(1, 1, i - 1, a[i].y);
			}
			else {
				// cout << "2: " << 1 << ' ' << i - 1 << ' ' << -a[i].y << '\n';
				Push_Date2(1, 1, i - 1, - a[i].y);
			}
		}
	}
	// return;
	// ans = min(ans, tr[1].abx);
	for(int i = 1; i <= n; i ++) {
		if(a[i].x > 0) {
			break;
		}
		// cout << i << ' ' << tr[1].abx - a[i].x << '\n';
		// cout << tr[1].x << ' ' << tr[1].a << ' ' << tr[1].b << ' ' << tr[1].ax << ' ' << tr[1].bx << ' ' << tr[1].abx << '\n';
		ans = min(ans, tr[1].abx - a[i].x);
		if(a[i].y > 0) {
			// cout << "1: " << a[i].y << '\n';
			Push_Date1(1, 1, n, a[i].y);
		}
		else {
			// cout << "2: " << -a[i].y << '\n';
			Push_Date2(1, 1, n, - a[i].y);
		}
	}
}
void solve() {
	cin >> n;
	ans = 1e18;
	for(int i = 1; i <= n; i ++) {
		cin >> a[i].x >> a[i].y;
	}
	a[++ n] = {0, 0};
	sort(a + 1, a + n + 1, cmp);
	for(int i = 1; i <= n; i ++) {
		if(a[i].x > 0) {
			a[i].x *= 2;
		}
		if(a[i].y > 0) {
			a[i].y *= 2;
		}
	}
	Solve();
	for(int i = 1; i <= n; i ++) {
		if(a[i].y > 0) {
			a[i].y /= 2;
		}
		else if(a[i].y < 0) {
			a[i].y *= 2;
		}
	}
	Solve();
	for(int i = 1; i <= n; i ++) {
		if(a[i].x > 0) {
			a[i].x /= 2;
		}
		else if(a[i].x < 0) {
			a[i].x *= 2;
		}
	}
	Solve();
	for(int i = 1; i <= n; i ++) {
		if(a[i].y > 0) {
			a[i].y *= 2;
		}
		else if(a[i].y < 0) {
			a[i].y /= 2;
		}
	}
	Solve();
	cout << ans << '\n';
}
signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	int T;
	cin >> T;
	while(T --) {
		solve();
	}
	return 0;
}
```
