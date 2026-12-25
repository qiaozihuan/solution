### 思路
算是简单题吧，只要不被题面吓到。

首先不难发现，只要结界最大层数不为 $0$，那么所选的祭坛必定和某些水晶在同行或同列。因此我们考虑扫描线，我们从下到上扫一个 $k$。此时，我们可以考虑对于每一个 $x$ 坐标，维护一下它的答案。对于每一个 $x$，他的答案是由他上下左右四个方向的水晶数的最小值确定的。对于上下，我们可以扫描线的时候用线段树维护，至于左右，我们只需要按 $x$ 坐标从小到大排序之后扫一遍的过程中就可以维护。

这样子，我们就可以在 $n\log n$ 的复杂度中求出答案。如果你使用线段树边求最大值，边求方案数，你会发现，由于他外面套了个取 min 操作所以线段树里面的方案数并不好维护。因此我们考虑跑两遍扫描线，第一遍求最大值，第二遍求答案。

### 代码
```cpp
#include<bits/stdc++.h>

using namespace std;

const int N = 1e5 + 5;

struct Node {
	int l, r, mx, w;
} tr[N << 2];

struct node {
	int x, y;
} a[N];

int n, s[N], ans, sum, cnt[N], w[N], idx;

map <int, int> mp;

#define ls(p) (p << 1)
#define rs(p) (p << 1 | 1)
#define mid (tr[p].l + tr[p].r >> 1)

void Build(int p, int l, int r) {
	tr[p].l = l, tr[p].r = r;
	tr[p].mx = 0, tr[p].w = 1;
	
	if(l == r)
		return;
		
	Build(ls(p), l, mid);
	Build(rs(p), mid + 1, r);
}

__inline__ bool cmp(node x1, node x2) {
	return x1.y == x2.y ? x1.x < x2.x : x1.y < x2.y;
}

int Query(int p, int l, int r) {
	if(tr[p].l >= l && tr[p].r <= r)
		return tr[p].mx;
	
	if(l > mid)
		return Query(rs(p), l, r);
	else if(r <= mid)
		return Query(ls(p), l, r);
	else
		return max(Query(ls(p), l, r), Query(rs(p), l, r));
}

void Push_Date(int p, int x, int k) {
	if(tr[p].l == tr[p].r) {
		tr[p].mx = k;
		tr[p].w = 1;
		return;
	}
	
	if(x > mid)
		Push_Date(rs(p), x, k);
	else
		Push_Date(ls(p), x, k);
	
	tr[p].mx = max(tr[ls(p)].mx, tr[rs(p)].mx);
	tr[p].w = 0;
	
	if(tr[ls(p)].mx >= ans)// 注意只要大于 ans 即可，而并非等于最大值。
		tr[p].w += tr[ls(p)].w;
		
	if(tr[rs(p)].mx >= ans)
		tr[p].w += tr[rs(p)].w;
}

int query(int p, int l, int r) {
	if(tr[p].l >= l && tr[p].r <= r) {
		if(tr[p].mx >= ans)
			return tr[p].w;
		else
			return 0;
	}
	
	if(l > mid)
		return query(rs(p), l, r);
	else if(r <= mid)
		return query(ls(p), l, r);
	else
		return query(ls(p), l, r) + query(rs(p), l, r);
}

int main() {
	ios::sync_with_stdio(0);
	cin.tie(0), cout.tie(0);
	
	cin >> n;
	
	for(int i = 1; i <= n; i ++)
		cin >> a[i].x >> a[i].y,
		s[i] = a[i].x;
		
	sort(s + 1, s + n + 1);
	
	for(int i = 1; i <= n; i ++)
		if(i == 1 || s[i] != s[i - 1])
			mp[s[i]] = ++ idx;
	
	for(int i = 1; i <= n; i ++)
		a[i].x = mp[a[i].x],
		cnt[a[i].x] ++;
	
	Build(1, 1, idx);
	sort(a + 1, a + n + 1, cmp);
	
	for(int i = 1; i <= n;) {
		int j = i;
		
		while(a[j + 1].y == a[i].y && j < n)
			j ++;
			
		for(int k = i; k < j; k ++)
			if(a[k].x + 1 <= a[k + 1].x - 1)
				ans = max(ans, min({Query(1, a[k].x + 1	, a[k + 1].x - 1), k - i + 1, j - k}));// 求最大答案，对于每两个点之间，由于左右的点的数量并不同，因此需要一段段求答案
		
		for(; i <= j; i ++)// 将当前扫到的点加入进去
			w[a[i].x] ++,
			Push_Date(1, a[i].x, min(w[a[i].x], cnt[a[i].x] - w[a[i].x]));
	}
	
	cout << ans << '\n';
	Build(1, 1, idx);
	
	for(int i = 1; i <= n; i ++)
		w[i] = 0;
	
	for(int i = 1; i <= n;) {
		int j = i;
		
		while(a[j + 1].y == a[i].y && j < n)
			j ++;
			
		for(int k = i; k < j; k ++)
			if(a[k].x + 1 <= a[k + 1].x - 1)
				if(min(k - i + 1, j - k) >= ans)// 这一边求方案数
					sum += query(1, a[k].x + 1, a[k + 1].x - 1);
		
		for(; i <= j; i ++)
			w[a[i].x] ++,
			Push_Date(1, a[i].x, min(w[a[i].x], cnt[a[i].x] - w[a[i].x]));
	}
	
	cout << sum;
	
	return 0; 
}
```
