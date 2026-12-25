## 简要题意

定义一个长度为 $n$ 的序列 $a$，我们可以在相邻两项间添加加号、减号或乘号。这样可以得到 $3^{n-1}$ 种表达式。定义这个序列的权值为所有表达式求值结果的和。

给出一个长度为 $n$ 的序列 $a$，$m$ 次操作，每次修改一个位置的值，你需要求出此时序列的权值。答案对 $10^9+7$ 取模。

$1\leq n,q\leq 10^5$，保证对于任意时刻，$0\leq a_i\leq 10^4$。

## 思路

有一个非常关键的观察，如果在一个位置填了加号，那么这个位置以后的东西不会对答案产生贡献，因为这个位置我们可以填减号将这些东西消去。又因为第一个数前面不能填符号，所以每一个表达式只有它的前缀积会造成贡献。

于是我们可以 dp。设 $f(i)$ 表示考虑到前缀 $[1,i]$ 的答案，则有：

$$
f(i)=\begin{cases}
f(i-1)+3^{n-i-1}\cdot 2\cdot \prod_{k=1}^{i}a_k& 1\leq i\lt n\\
f(i-1) + \prod_{k=1}^{i}a_k& i=n
\end{cases}
$$

转移思路比较平凡，就是枚举这个符号后面第一个符号有两种选择（加号或减号），然后这个符号后面的就可以随便填了。这样子可以做到单次 $O(n)$。

现在考虑如何做修改。一次修改操作除了会影响 $f(i)$，也会影响前缀积。我们可以尝试用矩阵去维护转移：

$$
\begin{bmatrix}
 \prod_{k=1}^{i-1}a_k & f(i-1)
\end{bmatrix}
\begin{bmatrix}
 a_i & a_i\cdot 2\cdot 3^{n-i-1} \\
 0 & 1
\end{bmatrix}
=
\begin{bmatrix}
 \prod_{k=1}^{i}a_k & f(i)
\end{bmatrix}
$$

当然这里是 $i<n$ 的情况，$i=n$ 的情况是类似的。

于是我们可以在线段树中维护后面的这一个 $2\times 2$ 的转移矩阵的乘积，单点修改是容易的。回答询问的时候只需要用 $\begin{bmatrix}1&0\end{bmatrix}$ 乘上 $n$ 个转移矩阵的乘积即可。

时间复杂度 $O(n+m\log n)$，带有一个 $8$ 倍常数。

## 代码

```cpp
#include <bits/stdc++.h>
#define int long long
#define ls (i << 1)
#define rs (i << 1 | 1)
#define mid ((l + r) >> 1)
using namespace std;

int n, m;
const int mod = 1e9 + 7, N = 1e5 + 5;

int M(int x){ return (x % mod + mod) % mod; }
int Add(int x, int y){ return (x + y) > mod ? (x + y - mod) : (x + y); }

struct matrix{
    int n,m,a[3][3];
    void clear(){memset(a, 0, sizeof(a));}
    void init(int N, int M){n = N, m = M, clear();}
    int* operator[](int p){return a[p];}
};

matrix operator*(matrix a, matrix b){
    matrix ans; ans.init(a.n, b.m);
    for(int k=1;k<=a.m;k++){
        for(int i=1;i<=a.n;i++){
            for(int j=1;j<=b.m;j++) ans[i][j] = Add(ans[i][j], M(1ll * a[i][k] * b[k][j]));
        }
    }
    return ans;
}

matrix t[N << 2];
int pw3[N];

void build(int i, int l, int r){
    if(l == r){
        t[i].init(2, 2);
        int v; cin >> v;
        t[i][1][1] = v;
        t[i][1][2] = M(v * (l == n ? 1 : (pw3[n - l - 1] * 2)));
        t[i][2][1] = 0;
        t[i][2][2] = 1;
        return;
    }
    build(ls, l, mid); build(rs, mid + 1, r);
    t[i] = t[ls] * t[rs];
}

void update(int p, int v, int i, int l, int r){
    if(l == r){
        t[i][1][1] = v;
        t[i][1][2] = M(v * (l == n ? 1 : (pw3[n - l - 1] * 2)));
        return;
    }
    if(p <= mid) update(p, v, ls, l, mid);
    else update(p, v, rs, mid + 1, r);
    t[i] = t[ls] * t[rs];
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin >> n >> m;
    pw3[0] = 1;
    for(int i=1;i<=n;i++) pw3[i] = Add(pw3[i - 1], Add(pw3[i - 1], pw3[i - 1]));
    build(1, 1, n);
    while(m--){
        int p, v; cin >> p >> v;
        update(p, v, 1, 1, n);
        matrix mat; mat.init(1, 2);
        mat[1][1] = 1; mat[1][2] = 0;
        mat = mat * t[1];
        cout << mat[1][2] << '\n';
    }
    return 0;
}

// Written by xiezheyuan

```
