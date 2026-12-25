### 思路：

首先考虑不带修怎么做，显然容易想到动态规划做法，定义 $dp_{i, 0/1/2}$ 表示前 $i$ 个数分段后：

- 啥也没剩。

- 剩一个最大值。

- 剩一个最小值。

得到的最大可能值。这样虽然可能有不是极差，但是由于不是极差，所以差比极差小，所以不影响。

于是有状态转移：

$$\begin{cases} dp_{i, 0} = \max(dp_{i - 1, 0}, dp_{i - 1, 1} - a_i, dp_{i - 1, 2} + a_i)  \\ dp_{i, 1} = \max(dp_{i - 1, 1}, dp_{i - 1, 0} + a_i) \\  dp_{i, 2} = \max(dp_{i - 1, 2}, dp_{i - 1, 0} - a_i )\end{cases}$$

朴素做是 $O(nq)$ 的考虑优化。

维护动态 dp，考虑矩阵，使用广义的 $(\max, +)$ 矩阵，容易验证其有结合律和分配律，令：

$$T_i = \begin{bmatrix} 0 & a_i & -a_i \\ -a_i & 0 & -\inf \\ a_i & -\inf & 0 \end{bmatrix}$$

于是：

$$\begin{bmatrix} dp_{i - 1, 0} & dp_{i - 1, 1} & dp_{i - 1, 2} \end{bmatrix} \cdot T_i = \begin{bmatrix} dp_{i, 0} & dp_{i, 1} & dp_{i, 2} \end{bmatrix}$$

区间加 $x$ 是一样的，即区间加这样的一个矩阵：

$$\begin{bmatrix} 0 & x & -x \\ -x & 0 & -2x \\ x & 2x & 0 \end{bmatrix}$$

使用线段树维护即可，时间复杂度为 $O(\omega^3 n \log n)$，这里 $\omega = 3$。

注意初始 $dp_{0, 0} = 0, dp_{0, 1} = dp_{0, 2} = -\inf$。

### 完整代码：

```cpp
 #include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
bool Begin;
const int N = 2e5 + 10;
const ll inf = 3e13;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
struct Mat{
	ll a[3][3];
	inline ll* operator[](int i){
		return a[i];
	}
	inline friend Mat operator*(Mat a, Mat b){
		Mat ans;
		for(int i = 0; i < 3; ++i){
			for(int j = 0; j < 3; ++j){
				ans[i][j] = -inf;
				for(int k = 0; k < 3; ++k)
				  ans[i][j] = max(ans[i][j], a[i][k] + b[k][j]);
			}
		}
		return ans;
	}
}now;
struct Node{
	int l, r;
	ll tag;
	Mat mul;
}X[N << 2];
int n, q, l, r, x;
int a[N];
inline void pushup(int k){
	X[k].mul = X[k << 1].mul * X[k << 1 | 1].mul;
}
inline void add(int k, ll v){
	X[k].tag += v;
	X[k].mul[0][1] += v, X[k].mul[2][0] += v, X[k].mul[2][1] += 2 * v;
	X[k].mul[0][2] -= v, X[k].mul[1][0] -= v, X[k].mul[1][2] -= 2 * v;
}
inline void push_down(int k){
	if(X[k].tag){
		add(k << 1, X[k].tag);
		add(k << 1 | 1, X[k].tag);
		X[k].tag = 0;
	}
}
inline void build(int k, int l, int r){
	X[k].l = l, X[k].r = r;
	if(l == r){
		X[k].mul[0][0] = X[k].mul[1][1] = X[k].mul[2][2] = 0;
		X[k].mul[0][1] = X[k].mul[2][0] = a[l];
		X[k].mul[0][2] = X[k].mul[1][0] = -a[l];
		X[k].mul[1][2] = X[k].mul[2][1] = -inf;
		return ;
	}
	int mid = (l + r) >> 1;
	build(k << 1, l, mid);
	build(k << 1 | 1, mid + 1, r);
	pushup(k);
}
inline void update(int k, int l, int r, int v){
	if(X[k].l == l && r == X[k].r){
		add(k, v);
		return ;
	}
	push_down(k);
	int mid = (X[k].l + X[k].r) >> 1;
	if(r <= mid)
	  update(k << 1, l, r, v);
	else if(l > mid)
	  update(k << 1 | 1, l, r, v);
	else{
		update(k << 1, l, mid, v);
		update(k << 1 | 1, mid + 1, r, v);
	}
	pushup(k);
}
bool End;
int main(){
	<!-- freopen("lom.in", "r", stdin); -->
	<!-- freopen("lom.out", "w", stdout); -->
	now[0][1] = now[0][2] = -inf;
	n = read(), q = read();
	for(int i = 1; i <= n; ++i)
	  a[i] = read();
	build(1, 1, n);
	while(q--){
		l = read(), r = read(), x = read();
		update(1, l, r, x);
		auto t = now * X[1].mul;
		write(t[0][0]);
		putchar('\n');
	}
	//cerr  << '\n' << abs(&Begin - &End) / 1048576 << "MB";
	return 0;
}
```
