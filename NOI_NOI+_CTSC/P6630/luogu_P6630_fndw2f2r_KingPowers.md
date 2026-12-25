显然地，根据期望线性性，我们要求的其实是每个点最终有标记的概率之和。

看到 $k\le 10^9$ 的数据范围其实已经能大致猜出本题做法了：猜测每次操作对每个点有标记的概率的影响一定是线性变换，描述出这种线性变换之后就可以直接矩阵快速幂推了。

同时可以观察到每次操作对每个点的概率影响是很独立的，因此我们可以尝试每个点分别计算。

不妨用类似 dp 的方式来描述这种线性变换，因为祖先的标记可以下放到自己，所以可以设 $f_{i,0/1}$ 表示 $i$ 自己是标记点的概率/自己和祖先中存在标记点的概率。

设 $i$ 的区间为 $[l,r]$，$i$ 的父亲的区间为 $[fl,fr]$，操作选择的区间为 $[x,y]$，转移需要考虑我们选择了哪种区间，分以下五种情况：

- 如果选择的区间和父亲区间没有交集，也就是 $[x,y]\cap[fl,fr]=\empty$，那么打标记的点和 $i$ 没有任何关系，$f'_{i,0}=f_{i,0}$，$f'_{i,1}=f_{i,1}$，这种的方案数为 $C_{fl}^2+C_{n-fr}^2$。

- 如果选择的区间给自己打了标记，此时有 $f'_{i,0}=1$，$f'_{i,1}=1$，这种的方案数为 $l(fr-r)+(l-fl)(n-r+1)$。

- 如果选择的区间给祖先打了标记且并不影响自己，此时有 $f'_{i,0}=f_{i,0}$，$f'_{i,1}=1$，这种的方案数为 $fl(n-fr+1)$。

- 如果把父亲的标记下传给了自己，此时有 $f'_{i,0}=f_{i,1}$，$f'_{i,1}=f_{i,1}$，这种的方案数为 $(fl + l - 1)(l - fl) + (2n - r - fr + 1)(fr - r)$。

- 当然还有一种情况是访问到了子树内的点，这时候 $f_{i,0/1}$ 都会被清零，没有贡献。

每种情况的方案数除以 $C_n^2$ 就是其对应的概率，我们分别记四种情况的概率为 $a,b,c,d$，那么转移显然可以写成下面这种形式：

$$
\begin{bmatrix}f_{i,0}&f_{i,1}&1\end{bmatrix}
\times 
\begin{bmatrix}a+c&0&0\\d&a+d&0\\b&b+c&1\end{bmatrix}
=
\begin{bmatrix}f'_{i,0}&f'_{i,1}&1\end{bmatrix}
$$

矩阵快速幂优化即可，时间复杂度 $O(nt^3\log n)$，其中 $t=3$。

```cpp
#include<bits/stdc++.h>
#define int long long
#define For(i, a, b) for(int i = (a); i <= (b); i++)
#define Rof(i, a, b) for(int i = (a); i >= (b); i--)
#define deb(x) cerr << #x"=" << x << '\n';
using namespace std;
const int N = 5e5 + 5, mod = 998244353;
struct matrix{
	int v[4][4];
	matrix(){memset(v, 0, sizeof v);}
    friend matrix operator*(const matrix &a, const matrix &b){
        matrix c;
        For(k, 1, 3) For(i, 1, 3) For(j, 1, 3)
            c.v[i][j] += a.v[i][k] * b.v[k][j] % mod,
            c.v[i][j] %= mod;
        return c;
    }
}G;
int qpow(int x, int y){
	int res = 1;
	for(; y; x = x * x % mod, y >>= 1)
		if(y & 1) res = res * x % mod;
	return res;
}
matrix qpow(matrix a, int b){
    matrix res;
    For(i, 1, 3) res.v[i][i] = 1; 
    while(b){
        if(b & 1) res = res * a;
        a = a * a; b >>= 1;
    }
    return res;
}
int n, k, ans, inv;
void calc(int l, int r, int fl, int fr){
	int a = (fl * (fl - 1) + (n - fr) * (n - fr + 1)) / 2 %mod;
	int b = (l * (fr - r) + (n - r + 1) * (l - fl)) % mod;
	int c = fl * (n - fr + 1) % mod;
	int d = ((fl + l - 1) * (l - fl) + (2 * n - r - fr + 1) * (fr - r)) / 2 % mod;
	G = matrix(); G.v[3][3] = 1;
	a = a * inv % mod; b = b * inv % mod; c = c * inv % mod; d = d * inv % mod;
	//第一种：没有交集，不影响
	G.v[1][1] += a; G.v[2][2] += a;
	//第二种：访问到了自己
	G.v[3][1] += b; G.v[3][2] += b;
	//第三种：访问到了祖先
	G.v[1][1] += c; G.v[3][2] += c;
	//第四种：祖先下传到自己
	G.v[2][1] += d; G.v[2][2] += d;
	For(i, 1, 3) For(j, 1, 3) if(G.v[i][j]) G.v[i][j] %= mod; 
	G = qpow(G, k); ans = (ans + G.v[3][1]) % mod; 
}
void solve(int l, int r, int fl, int fr){
	if(l == 1 && r == n) ans = (ans + inv) % mod;
	else calc(l, r, fl, fr);
	if(l == r) return;
	int mid; cin >> mid;
	solve(l, mid, l, r); solve(mid + 1, r, l, r);
}
void Solve(){
	cin >> n >> k; 
	inv = qpow(n * (n + 1) / 2 % mod, mod - 2);
	solve(1, n, 1, n);
	cout << ans << '\n';
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	int T = 1; //cin >> T;
	while(T--) Solve();
	return 0;
}
```
