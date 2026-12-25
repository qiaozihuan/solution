## 分析

一个点只会被两条对角线覆盖，不选其中一个就必须选另外一个。

先考虑全选往右下的对角线。

发现如果不选某条对角线，则必须选的对角线是一个区间中的所有奇数或偶数。那么奇偶分开考虑。

问题变成，记 $s_i$ 为是否选择 $i$。求 $\sum\limits_{s_x = 1}^{}a_x + \sum\limits_{x\in \bigcup\limits_{s_y =0}^{}[l_y,r_y]}^{}b_x$ 的最小值。

定义状态函数 $f_{i}$ 为如果 $\bigcup\limits_{s_y =0}^{}[l_y,r_y]$ 的右端点不超过 $i$，代价的最小值是多少。转移方程为：

$$
f_{r} = \min(f_{r-1},\min\limits_{l=1}^{r}(f_{l-1}+\sum\limits_{i=l}^{r}b_i-\sum\limits_{[l_x,r_x]\subseteq [l,r]}^{}a_x))
$$

线段树维护做到 $O(n\log n)$。

## 代码

可能比较丑。

```cpp
const int N = 5e5 + 10, inf = 1e18;
int n, m;
int a[N], b[N];
int l[N], r[N];
int d[N], s[N];
struct node{
	int l, r, x;
} v[N];
int l1, l2;
vector<node> vec[N];
struct Tree{
	int l, r;
	int tag;
	int m1, m2;
} tr[N << 2];

il void up(int u){
	tr[u].m1 = min(tr[ls(u)].m1, tr[rs(u)].m1);
	tr[u].m2 = min(tr[ls(u)].m2, tr[rs(u)].m2);
	return ;
}
il void down(int u){
	tr[ls(u)].tag += tr[u].tag;
	tr[rs(u)].tag += tr[u].tag;
	tr[ls(u)].m1 += tr[u].tag;
	tr[rs(u)].m1 += tr[u].tag;
	tr[ls(u)].m2 += tr[u].tag;
	tr[rs(u)].m2 += tr[u].tag;
	tr[u].tag = 0;
	return ;
}
il void build(int u, int l, int r){
	tr[u].l = l, tr[u].r = r;
	tr[u].tag = 0;
	if(l == r){
		if(l == 0) tr[u].m1 = tr[u].m2 = 0;
		else tr[u].m1 = tr[u].m2 = inf;
		return ;
	}
	int mid = l + r >> 1;
	build(ls(u), l, mid), build(rs(u), mid + 1, r);
	up(u);
	return ;
}
il void M(int u, int x, int y){
	if(tr[u].l == tr[u].r){
		tr[u].m1 = min(tr[u].m1, y);
		tr[u].m2 = min(tr[u].m2, y - s[tr[u].l]);
		return ;
	}
	down(u);
	int mid = tr[u].l + tr[u].r >> 1;
	if(x <= mid) M(ls(u), x, y);
	else M(rs(u), x, y);
	up(u);
	return ;
}
il int Q1(int u, int l, int r){
	if(tr[u].l >= l && tr[u].r <= r) return tr[u].m1;
	down(u);
	int mid = tr[u].l + tr[u].r >> 1;
	if(l <= mid && mid < r) return min(Q1(ls(u), l, r), Q1(rs(u), l,r));
	if(l <= mid) return Q1(ls(u), l, r);
	return Q1(rs(u),l ,r);
}
il int Q2(int u, int l, int r){
	if(tr[u].l >= l && tr[u].r <= r) return tr[u].m2;
	down(u);
	int mid = tr[u].l + tr[u].r >> 1;
	if(l <= mid && mid < r) return min(Q2(ls(u), l, r), Q2(rs(u), l,r));
	if(l <= mid) return Q2(ls(u), l, r);
	return Q2(rs(u),l ,r);
}
il void M2(int u, int l, int r, int x){
	if(tr[u].l >= l && tr[u].r <= r){
		tr[u].m1 += x;
		tr[u].m2 += x;
		tr[u].tag += x;
		return ;
	}
	down(u);
	int mid = tr[u].l + tr[u].r >> 1;
	if(l <= mid) M2(ls(u), l, r, x);
	if(mid < r) M2(rs(u), l, r, x);
	up(u);
	return ;
}
il int calc(){
	int sum0 = 0, Min = 0;
	U(i, 1, l2) vec[i].clear();
	U(i, 1, l1){
		if(v[i].l <= v[i].r && 1 <= v[i].l) vec[v[i].r].push_back(v[i]);
		sum0 += v[i].x;
	}
	U(i, 1, l2) s[i] = s[i - 1] + d[i];
	build(1, 0, l2);
	int lst = 0;
	U(r, 1, l2){
		int delt = s[r];
		int uval2 =lst;
		for(auto [L, R, X]: vec[r]) M2(1, 0, L - 1, -X);
		int uval = delt + Q2(1, 0, r - 1);
		uval = min(uval, uval2);
		Min = min(Min, uval);
		lst = min(lst, uval);
		M(1, r, uval);
	}
	return sum0 + Min;
}

il void solve(){ 
	m = rd, n = rd;
	U(i, 1, n + m - 1) a[i] = rd;
	U(i, 1, n + m - 1) b[i] = rd;
	int ul = n, ur = n;
	U(i, 1, n + m - 1){
		l[i] = ul, r[i] = ur;
		-- ul, ++ ur;
		if(ul < 1) ul += 2;
		if(ur > n + m - 1) ur -= 2;
		if(i == n + m - 1) break;
		while(1){
			int delt = ul - (i + 1) + n + 1;
			delt /= 2;
			int x = delt, y = x - n + (i + 1);
			if(! (1 <= x && x <= n && 1 <= y && y <= m)) ul += 2;
			else break;
		}
		while(1){
			int delt = ur - (i + 1) + n + 1;
			if(delt & 1) break;
			delt /= 2;
			int x = delt, y = x - n + (i + 1);
			if(! (1 <= x && x <= n && 1 <= y && y <= m)) ur -= 2;
			else break;
		}
	}
	int res = 0;
	{
		l1 = 0, l2 = 0;
		U(i, 1, n + m - 1) if(l[i] & 1){
			v[++ l1] = {(l[i] + 1) / 2, (r[i] + 1) / 2, a[i]};
		}
		U(i, 1, n + m - 1) if(i & 1){
			d[++ l2] = b[i];
		}
		res += calc();
	}
	{
		l1 = 0, l2 = 0;
		U(i, 1, n + m - 1) if(! (l[i] & 1)){
			v[++ l1] = {(l[i] + 0) / 2, (r[i] + 0) / 2, a[i]};
		}
		U(i, 1, n + m - 1) if(! (i & 1)){
			d[++ l2] = b[i];
		}
		res += calc();		
	}
	cout << res << "\n";
	return ;
}
```
