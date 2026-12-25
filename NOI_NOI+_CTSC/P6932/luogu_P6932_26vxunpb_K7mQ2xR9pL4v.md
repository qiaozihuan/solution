题面翻的不是特别好，其实是每天早上可以在生产商买一个，然后在晚上卖给消费商，那么显然赚的钱 $w=(e_y-d_x)(q_y-p_x)$。

然后发现，如果存在两个生产商 $i,j$ 满足 $d_i \leq d_j$ 且 $p_i \leq p_j$，那么选 $j$ 一定不如选 $i$，直接在可能决策中去除 $j$ 这个选项即可。

同样，对于消费者 $i,j$，如果存在 $e_i \geq e_j$ 且 $q_i \geq q_j$，也可以直接去除 $j$。

把题目转化成平面图上选两个点围成矩形最大，那么容易发现存在决策单调性，故考虑决策单调性分治。

复杂度 $O(n \log n)$。

```cpp
const int N = 5e5 + 19;
pii a[N], b[N];
int n, m, A=1, B=1, ans=0;
void solve(int l, int r, int pl, int pr) {
	if (l > r) return ;
	int mid((l + r) >> 1), pos=0, now=-1e18;
	for (int i=pl;i<=pr;++i) if ((b[i].F>=a[mid].F||b[i].S>=a[mid].S)&&(b[i].F-a[mid].F)*(b[i].S-a[mid].S)>now) {
		now=(b[i].F-a[mid].F)*(b[i].S-a[mid].S); pos=i;
	} if (pos) {
		smax(ans, now);
		solve(l, mid-1, pos, pr); solve(mid+1, r, pl, pos);
	}
}
signed main() {
	read(n, m);
	for (int i=1;i<=n;++i) read(a[i].F,a[i].S);
	for (int i=1;i<=m;++i) read(b[i].F,b[i].S);
	sort(a+1,a+1+n,[&](pii x,pii y) { return x.F==y.F?x.S<y.S:x.F<y.F; } );
	for (int i=2;i<=n;++i) if (a[i].S<a[A].S) a[++A]=a[i];
	sort(b+1,b+1+m,[&](pii x,pii y) { return x.F==y.F?x.S>y.S:x.F>y.F; } );
	for (int i=2;i<=m;++i) if (b[i].S>b[B].S) b[++B]=b[i];
	solve(1,A,1,B); write(ans);
	return 0;
}
```
