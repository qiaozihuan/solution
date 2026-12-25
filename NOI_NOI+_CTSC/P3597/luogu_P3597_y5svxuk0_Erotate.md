注意到边权很小，可以考虑拆点后用矩阵快速幂。

令编号为 $0$ 的点作为超级汇，其他点向它连边，那么设构成的邻接矩阵为 $G$，进行 $t$ 次矩阵快速幂运算后的矩阵为 $G_t$，则 $\sum_{i = 1}^{n} G_t[0][i]$ 代表的就是长度恰好为 $t-1$ 的路径有多少条。然而，如果我们将超级汇也向自己连边，也就是多连一条 $(0,0)$ 的边，那么 $\sum_{i = 1}^{n} G_t[0][i]$ 的意义就变成了长度小于等于 $t-1$ 的路径有多少条。

于是，我们就可以将 $t = 2^i,i = 0,1 \dots 62$ 的所有的 $G_t$ 记录下来，然后对 $k$ 进行拆位，用倍增的方式求出答案。

```cpp
const int N = 45;
const LL inf = 2e18;
LL n, m, k, sz;
void add(LL &x, LL y){
		x = min(x + y, inf);
	}
LL mul(LL x, LL y){
	return y ? (x > inf / y ? inf : x * y) : 0;
}
struct Matrix{
	LL a[N * 3][N * 3];
	Matrix(){
		memset(a, 0, sizeof a);
	}
	Matrix operator * (const Matrix &B) const{
		Matrix C;
		for(int i = 1; i <= sz; ++i)
			for(int j = 1; j <= sz; ++j)
				for(int k = 1; k <= sz; ++k) add(C.a[i][j], mul(a[i][k], B.a[k][j]));
		return C;
	}
	Matrix operator / (const Matrix &B) const{
		Matrix C;
		for(int i = 1; i <= sz; ++i)
			for(int j = 1; j <= sz; ++j) add(C.a[1][i], mul(a[1][j], B.a[j][i]));
		return C;
	}
}I, bs, pw[N * 3];
LL res, d;
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr), cout.tie(nullptr);
	cin >> n >> m >> k;
	sz = n * 3 + 1;
	for(int i = 1; i <= n; ++i) I.a[1][i] = 1;
	for(int i = 1, u, v, w; i <= m; ++i){
		cin >> u >> v >> w;
		bs.a[u][v + (w - 1) * n]++;
	}
	bs.a[sz][sz] = 1;
	for(int i = 1; i < sz; ++i){
		if(i > n) bs.a[i][i - n]++;
		for(int j = 1; j <= n; ++j) bs.a[i][sz] += bs.a[i][j];
	}
	pw[0] = bs;
	while((I / pw[d]).a[1][sz] < k){
		d++;
		pw[d] = pw[d - 1] * pw[d - 1];
		if(d > 61){
			cout << - 1 << endl;
			return 0;
		}
	}
	while((--d) >= 0){
		Matrix cur = I / pw[d];
		if(cur.a[1][sz] < k){
			res += 1ll << d;
			I = cur;
		}
	}
	cout << res + 1 << endl;
	return 0;
}

```
