扫描线是什么？我不会啊。  

在横轴上从右往左扫，对于当前扫到的左上角，它一定会匹配没被其它左上角匹配且能被它匹配的所有右下角中最上边的，有多个就选最左边的。为啥呢？若不选那个点，那么后面要选那个点就会有交。  

现在问题是有若干个矩形，要判断是不是只有包含或不交关系。  

你发现两个矩形有交且满足贪心策略当且仅当右矩形左下角在左矩形内且右上角不在。上面的结论没判掉两矩形左边界或下边界重合的情况，修一下即可。  

:::info[]
红矩形是不存在的情况，绿矩形是可能存在的情况。  
![](https://cdn.luogu.com.cn/upload/image_hosting/a92jvbyv.webp)
:::

把右上角坐标放在左下角，需要查询矩形内所有数的最小/大值，树套树即可。  
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 2e5+5;
#define lid (id << 1)
#define rid (id << 1 | 1)
namespace Pinball{
	int n;
	struct po{
		int x, y, o;
	}a[N];
	int b[N], c[N], m, k, mn[N], mn2[N];
	set<int> s1;
	set<pair<int, int>> s2[N];
namespace sgt{
	struct node{
		int ls, rs, m0, m1;
		node() : ls(0), rs(0), m0(0), m1(1e9) {}
	}tr[N * 150];
	int rt[N << 2], tot;
#define ls(x) tr[x].ls
#define rs(x) tr[x].rs
#define m0(x) tr[x].m0
#define m1(x) tr[x].m1
	void ins(int &p, int l, int r, int x, int k0, int k1){
		if (!p) p = ++tot;
		if (l == r){
			m0(p) = max(m0(p), k0);
			m1(p) = min(m1(p), k1);
			return;
		}
		int mid = l + r >> 1;
		if (x <= mid) ins(ls(p), l, mid, x, k0, k1);
		else ins(rs(p), mid + 1, r, x, k0, k1);
		m0(p) = max(m0(ls(p)), m0(rs(p)));
		m1(p) = min(m1(ls(p)), m1(rs(p)));
	}
	int query0(int p, int l, int r, int ql, int qr){
		if (!p) return 0;
		if (ql <= l && r <= qr) return m0(p);
		int mid = l + r >> 1;
		if (qr <= mid) return query0(ls(p), l, mid, ql, qr);
		else if (ql > mid) return query0(rs(p), mid + 1, r, ql, qr);
		return max(query0(ls(p), l, mid, ql, mid), query0(rs(p), mid + 1, r, mid + 1, qr));
	}
	int query1(int p, int l, int r, int ql, int qr){
		if (!p) return 1e9;
		if (ql <= l && r <= qr) return m1(p);
		int mid = l + r >> 1;
		if (qr <= mid) return query1(ls(p), l, mid, ql, qr);
		else if (ql > mid) return query1(rs(p), mid + 1, r, ql, qr);
		return min(query1(ls(p), l, mid, ql, mid), query1(rs(p), mid + 1, r, mid + 1, qr));
	}
}
	int L[N << 2], R[N << 2];
	void build(int id, int l, int r){
		L[id] = l, R[id] = r;
		if (l == r) return;
		int mid = l + r >> 1;
		build(lid, l, mid);
		build(rid, mid + 1, r);
	}
	void add(int id, int px, int py, int kx, int ky){
		sgt::ins(sgt::rt[id], 1, k, py, kx, ky);
		if (L[id] == R[id]) return;
		int mid = L[id] + R[id] >> 1;
		if (px <= mid) add(lid, px, py, kx, ky);
		else add(rid, px, py, kx, ky);
	}
	int query0(int id, int l, int r, int ql, int qr){
		if (l <= L[id] && R[id] <= r) return sgt::query0(sgt::rt[id], 1, k, ql, qr);
		int mid = L[id] + R[id] >> 1;
		if (r <= mid) return query0(lid, l, r, ql, qr);
		else if (l > mid) return query0(rid, l, r, ql, qr);
		return max(query0(lid, l, mid, ql, qr), query0(rid, mid + 1, r, ql, qr));
	}
	int query1(int id, int l, int r, int ql, int qr){
		if (l <= L[id] && R[id] <= r) return sgt::query1(sgt::rt[id], 1, k, ql, qr);
		int mid = L[id] + R[id] >> 1;
		if (r <= mid) return query1(lid, l, r, ql, qr);
		else if (l > mid) return query1(rid, l, r, ql, qr);
		return min(query1(lid, l, mid, ql, qr), query1(rid, mid + 1, r, ql, qr));
	}
	int ma[N], ans[N];
	void Purgatory(){
		cin >> n;
		for (int i = 1;i <= n;i++){
			cin >> a[i].x >> a[i].y;
			a[i].o = i;
		}
		for (int i = n + 1;i <= 2 * n;i++){
			cin >> a[i].x >> a[i].y;
			a[i].o = -(i - n);
		}
		n <<= 1;
		for (int i = 1;i <= n;i++){
			b[i] = a[i].x, c[i] = a[i].y;
		}
		sort(b + 1, b + 1 + n);
		m = unique(b + 1, b + 1 + n) - b - 1;
		sort(c + 1, c + 1 + n);
		k = unique(c + 1, c + 1 + n) - c - 1;
		build(1, 1, m);
		for (int i = 1;i <= k;i++) mn[i] = 1e9;
		for (int i = 1;i <= m;i++) mn2[i] = 1e9;
		sort(a + 1, a + 1 + n, [](po a, po b){
			if (a.x == b.x) return a.y > b.y;
			return a.x > b.x;
		});
		for (int i = 1;i <= n;i++){
			a[i].x = lower_bound(b + 1, b + 1 + m, a[i].x) - b;
			a[i].y = lower_bound(c + 1, c + 1 + k, a[i].y) - c;
			int x = a[i].x, y = a[i].y;
			if (a[i].o < 0){
				s2[y].emplace(x, i);
				s1.emplace(y);
			}
			else{
				auto it = s1.lower_bound(y);
				if (it == s1.end()){
					cout << "syntax error";
					return;
				}
				int ny = *it;
				ma[i] = (*s2[ny].begin()).second;
				ans[a[i].o] = -a[ma[i]].o;
				s2[ny].erase(s2[ny].begin());
				if (!s2[ny].size()) s1.erase(ny);
				int X = a[ma[i]].x, Y = a[ma[i]].y;
				if (mn[Y] <= X){
					cout << "syntax error";
					return;
				}
				if (mn2[x] <= Y){
					cout << "syntax error";
					return;
				}
				mn[Y] = x;
				mn2[x] = y;
				int t = query0(1, x, X, y, Y);
				if (t >= X){
					cout << "syntax error";
					return;
				}
				t = query1(1, x, X, y, Y);
				if (t <= y){
					cout << "syntax error";
					return;
				}
				add(1, x, Y, X, y);
			}
		}
		for (int i = 1;i <= n / 2;i++){
			cout << ans[i] << '\n';
		}
	}
}
signed main(){
	cin.tie(0)->sync_with_stdio(false);
	int T = 1;
	while (T--) Pinball::Purgatory();
	return 0;
}
```
