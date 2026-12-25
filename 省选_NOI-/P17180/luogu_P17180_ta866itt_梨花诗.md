首先肯定是考虑差分 $c_i = a_{i} - a_{i + 1}$，然后一次修改操作就是将区间 $1$ 跟 $-1$ 全部反转一下。

考虑朴素的暴力，首先 $k \ne 1$ 的情况都是简单的，所以只说这种情况，此时 $b_i = a_i + 1$ 或者 $b_i = a_i - 1$，我们可以直接记录结尾是加还是减直接 dp 即可。

我们还可以直接根据 $c$ 来 dp，考虑每相邻的两个数同时加或者同时减一定是对的，但是 $c_i = 1$ 的时候 $i - 1$ 加，$i$ 减就是不行了的，但是反过来是可以的。同理 $c_i = -1$ 可以自己思考。

$f_{i, 0}$ 考虑到位置 $i$，$b_i = a_i + 1$ 的方案数。

$f_{i, 1}$ 考虑到位置 $i$，$b_i = a_i - 1$ 的方案数。

那么 $c = 1$ 时。

$$f_{i + 1, 0} = f_{i, 0} + f_{i, 1}$$

$$f_{i + 1, 1} = f_{i, 1}$$

这个东西就非常可以矩阵优化。

$$
[f_{i,0}, f_{i,1}]
\begin{bmatrix}
1&0\\
1&1
\end{bmatrix}
= [f_{i+1,0}, f_{i+1,1}]
$$

对于 $c_i = -1$ 的同理。

那么就可以使用线段树去维护区间反转，矩阵乘。还有一个卡空间的地方，其实你发现区间整个反转，对于矩阵只是对角线互换一下。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define rep(i, a, b) for (int i = (a); i <= (b); i++)
#define repf(i, a, b) for (int i = (a); i >= (b); i--)
typedef long long ll;
const int P = 19990721;
struct Mat
{
    int a[2][2];
    friend Mat operator*(const Mat A, const Mat B) 
    {
        Mat res; memset(res.a,0,sizeof res.a);
        rep(i,0,1)rep(j,0,1)rep(k,0,1)res.a[i][j] = (res.a[i][j] + 1ll * A.a[i][k] * B.a[k][j]) % P;
        return res;
    }
};
Mat m1 = {1, 0, 1, 1}; // c = 1
Mat m2 = {1, 1, 0, 1}; // c = -1
struct node
{
    Mat f; bool tag; int lson, rson;
    void F()
    {
        tag ^= 1; swap(f.a[0][1], f.a[1][0]), swap(f.a[0][0], f.a[1][1]);
    }
} t[11333333];
#define ls t[cur].lson
#define rs t[cur].rson
int root, tot;
int newnode(ll l, ll r)
{
    int u = ++tot;
    int len = (r - l + 1) % P;
    t[u].f = Mat{{{1, 0}, {len, 1}}};
    return u;
}
void psd(int cur, ll l, ll r)
{
    ll mid = (l + r) >> 1;
    if(!ls) ls = newnode(l, mid);
    if(!rs) rs = newnode(mid + 1, r);
    if(t[cur].tag)
    {
        t[ls].F(); t[rs].F(); t[cur].tag = 0;
    }
}
void modify(int &cur, ll l, ll r, ll x, ll y)
{
    if(!cur) cur = newnode(l, r);
    if(x <= l && r <= y) { t[cur].F(); return; }
    ll mid = l + r >> 1; psd(cur, l, r);
    if(x <= mid) modify(ls, l, mid, x, y);
    if(y > mid) modify(rs, mid + 1, r, x, y);
    t[cur].f = t[ls].f * t[rs].f;
}
Mat query(int &cur, ll l, ll r, ll x, ll y)
{
    if(!cur) cur = newnode(l, r);
    if(x <= l && r <= y) return t[cur].f;
    psd(cur, l, r); ll mid = (l + r) >> 1;
    if(y <= mid) return query(ls, l, mid, x, y);
    if(x > mid) return query(rs, mid + 1, r, x, y);
    Mat L = query(t[cur].lson, l, mid, x, y);
    Mat R = query(t[cur].rson, mid + 1, r, x, y);
    return L * R;
}
int main()
{
    ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
    ll n, m; cin >> n >> m; ll ans = 0;
    while(m--)
    {
        int op; cin >> op;
        if(op == 0)
        {
            ll l, r; cin >> l >> r;
            l = (l + ans) % n + 2; r = (r + ans) % n + 2;
            if(l > r) swap(l, r);
            modify(root, 1, n - 1, l - 1, r - 1);
        }
        else
        {
            ll l, r, k;
            cin >> l >> r >> k;
            l = (l + ans) % n + 1; r = (r + ans) % n + 1;
            if(l > r) swap(l, r);
            if(k == 0) ans = 1;
            else if(k >= 2 || l == r) ans = 2;
            else
            {
                Mat res = query(root, 1, n - 1, l, r - 1);
                ans = 0;
                rep(i, 0, 1) rep(j, 0, 1) ans = (ans + res.a[i][j]) % P;
            }
            cout << ans << '\n';
        }
    }
    return 0;
}
```
