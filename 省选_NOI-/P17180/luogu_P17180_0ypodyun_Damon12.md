## P17180 Canines Canines Paws Claws 题解

~~原本拿小号打的，一看 T4 是数据结构然后就直接开写，两下就想出来了，调了快两个小时。中途还不小心点错了，交到大号去了，导致我被迫认真打，好好的一场 div2，可惜了。~~

---

### 简化题意

观察操作 $1$，差分一下就能 $O(1)$ 解决后缀 $+2$ 的区间操作，令 $d_i = a_i - a_{i - 1}$，故 $\forall i \in [1, n]，d_i \in \{-1, 1\}$，此时可以把操作 $1$ 看做区间取反，可以先把线段树这个想法放在这里。

观察操作 $2$，设序列 $B$ 和 $A$ 的子段 $[l, r]$ 是 $k-$“yrruf” 的，$\forall i \in [l, r]$，$B_i$ 只可能有两种取值。分讨一下 $k = 0$ 时，显然 $B = A$，答案为 $1$。$k = 1$ 时情况有点复杂，并且和前面的取值有关，等会考虑。$k \ge 2$ 时，考虑 $i > l$，如果 $B_{i - 1} > a_{i - 1}$，那么 $B_i > a_i$ 才能满足题意，在 $i = l$ 处有两种选择，故答案为 $2$。

考虑 $k = 1$ 时，每个点取值与前面有关，所以我要知道上一步的决策才能计数，没有惊人的注意力时我们可以画图，把 $A$ 画成一条折线，赛时我就画了个图。

![](https://cdn.luogu.com.cn/upload/image_hosting/wveoriug.png)

画完图就好看多了，马上就能看出是 dp，蓝色箭头是 dp 的 topo 序，所以转移方程明显。

$$
\left\{
\begin{array}{}
dp_{i, 0} = dp_{i - 1, 0} + dp_{i - 1, 1}, dp_{i, 1} = dp_{i - 1, 1} \quad B_i = -1 \\
dp_{i, 0} = dp_{i - 1, 0}, dp_{i, 1} = dp_{i - 1, 0} + dp_{i - 1, 1} \quad B_i = 1
\end{array}
\right.
$$
---
梳理一下现在我们要解决的问题。

初始化 $B$ 为全 $1$ 序列，操作 $1$，区间取反，操作 $2$，分讨 $k$，$k = 1$ 时 dp。

# 优化

显然数据范围不允许我们暴力 dp，最近刚好学矩阵和 dp 优化比较多，并且这个转移非常简单，于是马上就想到了把 dp 写成向量的形式，看看矩阵能不能优化。
$$
M_i = 
\begin{pmatrix}
dp_{i, 0} \\
dp_{i, 1}
\end{pmatrix},
U = 
\begin{bmatrix}
1 & 0 \\
1 & 1
\end{bmatrix},
V = 
\begin{bmatrix}
1 & 1 \\
0 & 1
\end{bmatrix}
$$
然后转移就是矩阵乘法。
$$
\left\{
\begin{array}{}
M_i = U M_{i - 1} \quad B_i = -1 \\
M_i = V M_{i - 1} \quad B_i = 1
\end{array}
\right.
$$
此时再来看操作 $1$，取反不就是 dp 转移时的转移方程取反吗，所以就是将 $U, V$ 交换。
现在问题就变成了区间取反矩阵，区间查询矩阵乘积，线段树板子。


注意一下，这里矩阵是左乘，所以线段树查询的要是倒序乘积，并且是不包含段点 $l$ 的，再将初始列向量 $M_l$ 乘上去即可。注意 $n$ 的范围要动态开点，还要卡卡空间。

注：
$$
U^k = 
\begin{bmatrix}
1 & 0 \\
k & 1
\end{bmatrix},
V^k = 
\begin{bmatrix}
1 & k \\
0 & 1
\end{bmatrix}
$$

```cpp
#include <bits/stdc++.h>
#define ll long long
#define inf (int)1e9
#define ios ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
using namespace std;
const int N = 2e5 + 5, mod = 19990721;
ll n, m, l, r;
ll ans;
struct Mat{
	int a[2][2];
	Mat(ll a11 = 1, ll a12 = 0, ll a21 = 0, ll a22 = 1){
		a[0][0] = a11; a[0][1] = a12; a[1][0] = a21; a[1][1] = a22;
	}
	void _swap(){ // U， V 取反
		swap(a[0][0], a[1][1]);
		swap(a[0][1], a[1][0]);
	}
};
Mat mul(Mat &m1, Mat &m2){
	Mat res;
	res.a[0][0] = ((ll)m1.a[0][0] * m2.a[0][0] + (ll)m1.a[0][1] * m2.a[1][0]) % mod;
    res.a[0][1] = ((ll)m1.a[0][0] * m2.a[0][1] + (ll)m1.a[0][1] * m2.a[1][1]) % mod;
    res.a[1][0] = ((ll)m1.a[1][0] * m2.a[0][0] + (ll)m1.a[1][1] * m2.a[1][0]) % mod;
    res.a[1][1] = ((ll)m1.a[1][0] * m2.a[0][1] + (ll)m1.a[1][1] * m2.a[1][1]) % mod;
    return res;
}
struct node{ // 线段树板子
	int ls, rs;
	ll l, r;
	bool tag;
	Mat v;
	node(ll _l = 0, ll _r = 0) : l(_l), r(_r), tag(0), ls(-1), rs(-1) {
		v = Mat(1, 0, (r - l + 1) % mod, 1); // 初始全为 V 矩阵，初始化为 V^{r - l + 1}
	}
}tr[N * 55];
int cnt;
int new_node(ll l, ll r){
	tr[++ cnt] = node(l, r);
	return cnt;
}
void push_up(int o){
    int ls = tr[o].ls, rs = tr[o].rs;
    ll mid = (tr[o].l + tr[o].r) >> 1;
    Mat lv = (ls == -1 ? Mat(1, 0, (mid - tr[o].l + 1) % mod, 1) : tr[ls].v);
    Mat rv = (rs == -1 ? Mat(1, 0, (tr[o].r - mid) % mod, 1) : tr[rs].v);
    tr[o].v = mul(rv, lv); // 反向
}
void push_down(int o){
	if(tr[o].tag == 0)return ;
	ll mid = (tr[o].l + tr[o].r) >> 1;
	if(tr[o].ls == -1)tr[o].ls = new_node(tr[o].l, mid);
	if(tr[o].rs == -1)tr[o].rs = new_node(mid + 1, tr[o].r);
	int ls = tr[o].ls, rs = tr[o].rs;
	tr[ls].v._swap(); tr[rs].v._swap();
	tr[ls].tag ^= 1; tr[rs].tag ^= 1;
	tr[o].tag = 0;
}
void update(int o, ll L, ll R){
	if(L <= tr[o].l && tr[o].r <= R){
		tr[o].v._swap(); tr[o].tag ^= 1;
		return ;
	}
	push_down(o);
	ll mid = (tr[o].l + tr[o].r) >> 1;
	if(L <= mid){
		if(tr[o].ls == -1)tr[o].ls = new_node(tr[o].l, mid);
		update(tr[o].ls, L, R);
	}
	if(R > mid){
		if(tr[o].rs == -1)tr[o].rs = new_node(mid + 1, tr[o].r);
		update(tr[o].rs, L, R);
	}
	push_up(o);
}
Mat query(int o, ll L, ll R){
	if(L <= tr[o].l && tr[o].r <= R){
		return tr[o].v;
	}
	push_down(o);
	ll mid = (tr[o].l + tr[o].r) >> 1;
	if(R <= mid){
		if(tr[o].ls == -1)return Mat(1, 0, (R - L + 1) % mod, 1);
		return query(tr[o].ls, L, R);
	}
	if(L > mid){
		if(tr[o].rs == -1)return Mat(1, 0, (R - L + 1) % mod, 1);
		return query(tr[o].rs, L, R);
	}
	Mat lans = (tr[o].ls == -1 ? Mat(1, 0, (mid - L + 1) % mod, 1) : query(tr[o].ls, L, mid));
	Mat rans = (tr[o].rs == -1 ? Mat(1, 0, (R - mid) % mod, 1) : query(tr[o].rs, mid + 1, R));
	return mul(rans, lans); // 反向
}
int root;
signed main(){
	ios;
    cin >> n >> m;
    root = new_node(1, n);
    for(int i = 1;i <= m;i ++){
    	int op; cin >> op;
    	if(op == 0){
    		ll _l, _r; cin >> _l >> _r;
    		l = (_l + ans) % n + 2, r = (_r + ans) % n + 2;
    		update(root, l, r);
    	}else{
    		ll _l, _r, k; cin >> _l >> _r >> k;
    		l = (_l + ans) % n + 1, r = (_r + ans) % n + 1;
    		if(k == 0){
                ans = 1;
    			cout << "1\n";
    			continue;
    		}
    		if(k >= 2){
                ans = 2;
    			cout << "2\n";
    			continue;
    		}
    		if(l == r){
    			ans = 2;
    			cout << "2\n";
    			continue;
    		}
    		Mat res = query(root, l + 1, r); // [l + 1, r]
    		ans = (ll)(res.a[0][0] + res.a[0][1] + res.a[1][0] + res.a[1][1]) % mod; // 乘列向量后相加 = 矩阵元素相加
    		cout << ans << '\n';
    	}
    }
    return 0;
}
```
