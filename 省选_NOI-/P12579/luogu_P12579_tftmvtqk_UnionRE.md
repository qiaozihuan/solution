## [Part 1](https://www.luogu.com.cn/problem/AT_abc238_e) 刻画
先前缀和 $pre$。

一次可以知道 $\displaystyle\sum_{i=l}^rb_i$。

要是能确定 $pre$ 就能确定 $b$。

考虑设向右走为加上这个数，向左走减去这个数。那么 $[l,r]$ 区间和信息可以帮助我们从 $l-1$ 走到 $r$。

所以链接 $\langle l-1,r\rangle$，边权 $w(l,r)=\gcd(a_l,a_{l+1},\cdots,a_r)$。

最小生成树。
## Part 2 形态

边权最小的边 $\langle 0,n\rangle$ 一定被连接。

对于一个点：
- $w(1,i)\le w(j,i)$。
- $w(i,n)\le w(i,j)$。

所以一定连接 $0$ 或者 $n$。

答案：$\displaystyle w(1,n)+\sum_{i=1}^{n-1}\min(w(1,i),w(i+1,n))$。

## Part 3 DS
何以维？

设 $P_i=w(1,i),S_i=w(i,n)$。

原式为 $P_n+\displaystyle\sum_{i=1}^{n-1}\min(P_i,S_{i+1})$。


注意到 $P_i,S_i$ 的值的个数都为 $O(\log V)$。

然后查询比较狗屎就是了，可以二分。

就是你通过 `upper_bound` 可以查询到当前哪个段，就能查到 $P_i$ 值了。

因为 $P_i,S_i$ 有单调性，因此 $P_i-S_{i+1}$ 也是有单调性的。

因此存在 $k$，取 $\min$ 后前面就是 $P_i$，后面是 $S_i$。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define fir(i, l, r) for(int i = l; i <= r; i++)
#define fpr(i, r, l) for(int i = r; i >= l; i--)
#define full(v) v.begin(), v.end()
#define endl '\n'
const int maxn = 1e5 + 10;
int a[maxn];
struct node{
	/*
	pre：左端点
	suf：左端点
	*/
	int gcd = 0, pz = 0, sz = 0, l, r;//pz, sz：vector size
	array <int, 2> pre[33], suf[33];
	friend node operator * (node x, node y){
		node z;
		z.l = x.l, z.r = y.r;
		z.gcd = __gcd(x.gcd, y.gcd);
		fir(i, 1, x.pz) z.pre[i] = x.pre[i];
		z.pz = x.pz, z.sz = y.sz;
		fir(i, 1, y.pz){
			int cur = __gcd(x.gcd, y.pre[i][1]);
			if(cur != z.pre[z.pz][1]) z.pre[++z.pz] = {y.pre[i][0], cur};
		}
		fir(i, 1, y.sz) z.suf[i] = y.suf[i];//suf[i] 单调递增（逆序）
		fir(i, 1, x.sz){
			int cur = __gcd(y.gcd, x.suf[i][1]);
			if(cur != z.suf[z.sz][1]) z.suf[++z.sz] = {x.suf[i][0], cur};
			else z.suf[z.sz][0] = x.suf[i][0];
		}
		return z;
	}
}t[maxn * 4];
void leaf(int id, int x, int l){
	t[id].l = t[id].r = l;
	t[id].gcd = x;
	t[id].pre[1] = t[id].suf[1] = {l, x};
	t[id].pz = t[id].sz = 1;
}
#define ls id << 1
#define rs id << 1 | 1
void up(int id){t[id] = t[ls] * t[rs];}
void build(int id, int l, int r){
	t[id].l = l, t[id].r = r;
	if(l == r) return leaf(id, a[l], l);
	int mid = (l + r) >> 1;
	build(ls, l, mid);
	build(rs, mid + 1, r);
	up(id);
}
void update(int id, int x, int v){
	// cout << id << ' ' << t[id].l << ' ' << t[id].r << endl;
	if(t[id].l > x || x > t[id].r) return ;
	if(t[id].l == t[id].r) return leaf(id, v, t[id].l);
	update(ls, x, v), update(rs, x, v);
	up(id);
}
int n;
long long calc(){
	reverse(t[1].suf + 1, t[1].suf + t[1].sz + 1);
	auto P = [&](int x){return (*(upper_bound(t[1].pre + 1, t[1].pre + t[1].pz + 1, (array <int, 2>) {x, INT_MAX}) - 1))[1];};
	auto S = [&](int x){return (*(upper_bound(t[1].suf + 1, t[1].suf + t[1].sz + 1, (array <int, 2>) {x, INT_MAX}) - 1))[1];};
	int L = 1, R = n - 1, k = n;
	while(L <= R){
		int mid = (L + R) >> 1;
		// cerr << mid << ' ' << P(mid) << ' ' << S(mid) << endl;
		if(P(mid) <= S(mid + 1)) R = mid - 1, k = mid;
		else L = mid + 1;
	}
	long long tans = t[1].gcd;
	fir(i, 1, t[1].sz){
		int cur = t[1].suf[i][1];
		int l = t[1].suf[i][0];
        int r = (i == t[1].sz ? n : t[1].suf[i+1][0] - 1);
		int a = max(l, 2), b = min(r, k);
		if(a <= b) tans += 1ll * cur * (b - a + 1);
	}
	fir(i, 1, t[1].pz){
		int cur = t[1].pre[i][1];
		int l = t[1].pre[i][0];
		int r = (i == t[1].pz ? n : t[1].pre[i + 1][0] - 1);
		int a = max(l, k), b = min(r, n - 1);
		if(a <= b) tans += 1ll * cur * (b - a + 1);
	}
	reverse(t[1].suf + 1, t[1].suf + t[1].sz + 1);
	return tans;
}
signed main(){
	ios :: sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	// freopen(".in", "r", stdin);
	// freopen(".out", "w", stdout);
	int q;
	cin >> n >> q;
	fir(i, 1, n) cin >> a[i];
	build(1, 1, n);
	cout << calc() << endl;
	while(q--){
		int i, x;
		cin >> i >> x;
		update(1, i, x);
		cout << calc() << endl;
	}
	return 0;
}
```
