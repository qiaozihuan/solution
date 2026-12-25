## 分析

首先每本书最多移动到最左边一次，最右边也是。

如果 $p_i$ 要移动到最左边，且存在 $p_j < p_i$ 不移动到最左边。此时一定需要花费 $1$ 的代价交换它们。那么不如把 $j$ 也移动到最左边。则移动到最左边的元素构成的集合可以由区间 $[1,L]$ 表示。

同理，移动到最右边的元素构成的集合可以由区间 $[R,n]$ 表示。

那么答案等价于：$\min\limits_{1\le L\le R \le n}^{}f(L,R)+(L-1) + (n-R)$。其中 $f(L,R)$ 为下标区间 $[L,R]$ 中逆序对数量，即 $f(L,R)=\sum\limits_{i=L}^{R}\sum\limits_{j=L}^{i-1}[pos_j>pos_i]$。

记 $g(L,R) = f(L,R)+(L-1)+(n-R)$。有：
$$
g(L,R)+g(L+1,R-1) -g(L+1,R)-g(L,R-1)\\
=f(L,R)+f(L+1,R-1)-f(L+1,R)-f(L,R-1)\\
=\sum\limits_{i=L+1}^{R-1}[p_{L}>p_i]+\sum\limits_{j=L+1}^{R-1}[pos_j>pos_R]+[pos_L>pos_R]-\sum\limits_{j=L+1}^{R-1}[pos_j>pos_R] -\sum\limits_{i=L+1}^{R-1}[pos_{L}>pos_i]\\
=[pos_L>pos_R]\\
\ge 0
$$
满足四边形不等式。那么直接跑分治就行了。时间复杂度 $O(n\log^2 n)$。
## 代码

```cpp
const int N = 5e5 + 10;
int n, a[N];
int tr[N];
int cnt, sum;
int pl, pr;

il void add(int x, int y){
	while(x <= n) tr[x] += y, x += x & (-x);
	return ;
}
il int qry(int x){
	int res = 0;
	while(x) res += tr[x], x -= x & (-x);
	return res;
}
il void addr(int x){
	sum += cnt - qry(x);
	add(x, +1), ++cnt;
	return ;
}
il void delr(int x){
	add(x, -1), --cnt;
	sum -= cnt - qry(x);
	return ;
}
il void addl(int x){
	sum += qry(x);
	add(x, +1), ++cnt;
	return ;
}
il void dell(int x){
	add(x, -1), --cnt;
	sum -= qry(x);
	return ;
}
il void move(int L, int R){
	while(pl > L) addl(a[-- pl]);
	while(pr < R) addr(a[++ pr]);
	while(pl < L) dell(a[pl ++]);
	while(pr > R) delr(a[pr --]);
	return ;
}
int ans = 1e18;
il void work(int l, int r, int L, int R){
	if(L > R) return ;
	if(l == r){
		U(i, max(L, l), R){
			move(l, i);
			ans = min(ans, l - 1 + n - i + sum);
		}
		return ;
	}
	int mid = L + R >> 1, mi = 1e18, pos = l;
	U(i, l, min(r, mid)){
		move(i, mid);
		(i - 1 + n - mid + sum < mi) && (mi = i - 1 + n - mid + sum, pos = i);
	}
	ans = min(ans, mi);
	work(l, pos, L, mid - 1);
	work(pos, r, mid + 1, R);
	return ;
}

il void solve(){ 
	n = rd;
	ans = n;
	U(i, 1, n) a[rd] = i;
	pl = 1, pr = 0;
	work(1, n, 1, n);
	cout << ans << "\n";
	return ;
}
```
