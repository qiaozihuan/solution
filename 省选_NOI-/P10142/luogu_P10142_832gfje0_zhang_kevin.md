一道挺好的计数题。

首先考虑容斥。题目要我们求的是「能被水平**或**竖直的线分开的分队方案数」，显然可以转化为「能被水平线分开的分队方案数」加上「能被竖直的线分开的分队方案数」再减去「能被水平**和**竖直的线分开的分队方案数」。

---

先讨论「能被竖直的线分开的分队方案数」怎么求，水平线和竖直线同理。

我们不妨假设竖直的分割线左侧（线上的点算到左侧）为蓝队，右边为红队。考虑枚举每一个点 $(x_0,y_0)$，并假设这个点是蓝队最靠右的点。由于 $x_i$ 是 $1 \sim n$ 的排列，所以这个点左侧有 $x_0 - 1$ 个点，右侧有 $n - x_0$ 个点。

既然规定了 $(x_0,y_0)$ 一定属于蓝队，那么它左侧的 $x_0 - 1$ 个点无论选不选，蓝队都非空。而右侧红队不能空，所以分队方案数需要减少 $1$。具体地，对于枚举到的点 $(x_0,y_0)$，分队方案数为 $2^{x_0 - 1} \times (2^{n - x_0} - 1)$。

最后需要把方案数乘 $2$，因为红队也可以在左边。这部分的时间复杂度是 $\mathcal{O}(n)$。

---

下面分析「能被水平**和**竖直的线分开的分队方案数」怎么计算。

不妨假设这些点在一个平面直角坐标系上。与刚才类似，我们先按 $x$ 升序枚举每个点 $(x_0,y_0)$，并用 $x = x_0$ 这条直线进行竖直分割。此时，$(x_0,y_0)$ 左侧的点一定是蓝点（或不选），右侧的点一定是红点（不能全不选）。

**注意，$(x_0,y_0)$ 只规定了蓝色点都在它左侧，并没有规定全在它下边！**

此时，我们还有一个额外的条件：蓝色的点都在红色的下面，或红色的点都在蓝色的下面。

不妨先考虑红色的点都在蓝色的下面（另一种情况可以旋转坐标系再做一次），此时需要满足 $\color{Black}\min\{\color{Blue}y_{\texttt{Blue}}\color{Black}\} > \color{Black}\max\{\color{Red}y_{\texttt{Red}}\color{Black}\}$。

因此，我们需要知道 $[1,y_0)$ 全是蓝色的方案数，以及 $[y_0 + 1, n]$ 前蓝后红的方案数即可。注意去掉没有红点的情况！

这是可以使用线段树做的。具体地，我们在扫描每个点的过程中，维护以下三个信息：

- $b$：表示区间全是蓝色的方案数。

- $r$：表示区间全是红色的方案数。

- $p$：表示区间内蓝色在红色前面方案数。

在线段树 `push up` 的时候，我们进行以下操作：

- $b \leftarrow b_{ls} \times b_{rs}$。

- $r \leftarrow r_{ls} \times r_{rs}$。

- $p \leftarrow p_{ls} \times r_{rs} + b_{ls} \times p_{rs} - b_{ls} \times r_{rs}$。

第三个式子的意义：「左孩子**前蓝后红**且右孩子**全红**」加上「左孩子**全蓝**且右孩子**前蓝后红**」减去重复的「左孩子**全蓝**且右孩子**全红**」。

每次扫描到新的点，只需要让纵坐标小于 $y_0$ 的点都取蓝色，纵坐标大于 $y_0$ 的点前蓝后红即可。

时间复杂度 $\mathcal{O}(n \log n)$。

---

这样，我们就做完了这道题。

实际上，两种情况并不用开两颗线段树。可以多维护一个 $q$，表示区间内红色在蓝色前面方案数。然后只需要一颗线段树就全统计完了。

参考代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

inline int read(){
    int x = 0, f = 1;
    char ch = getchar();
    while(!isdigit(ch)){
        if(ch == '-') f = -1;
        ch = getchar();
    }
    while(isdigit(ch)){
        x = (x << 1) + (x << 3) + (ch ^ 48);
        ch = getchar();
    }
    return x * f;
}
inline void write(int x){
    if(x < 0) putchar('-'), x = -x;
    if(x > 9) write(x / 10);
    putchar(x % 10 + '0');
    return;
}

const int Mod = 1e9 + 7;
int n, pow2[200005];
pair<int, int> a[200005];

struct SegTree{
    int L, R;
    int b, r, p, q;
}st[200005 << 2];
#define ls(p) (p << 1)
#define rs(p) (p << 1 | 1)
inline SegTree merge(SegTree ls, SegTree rs){
    SegTree res; res.L = ls.L, res.R = rs.R;
    res.b = ls.b * rs.b % Mod;
    res.r = ls.r * rs.r % Mod;
    res.p = (ls.p * rs.r % Mod + ls.b * rs.p % Mod - ls.b * rs.r % Mod + Mod) % Mod;
    res.q = (ls.q * rs.b % Mod + ls.r * rs.q % Mod - ls.r * rs.b % Mod + Mod) % Mod;
    return res;
}
inline void build(int p, int l, int r){
    st[p].L = l, st[p].R = r;
    if(l == r){
        st[p].b = 1, st[p].r = 2;
        st[p].p = 2, st[p].q = 2;
        return;
    }
    int mid = (l + r) >> 1;
    build(ls(p), l, mid), build(rs(p), mid + 1, r);
    st[p] = merge(st[ls(p)], st[rs(p)]);
    return;
}
inline void modify(int p, int x){
    if(x < st[p].L || st[p].R < x) return;
    if(st[p].L == st[p].R){
        st[p].b = 2, st[p].r = 1;
        st[p].p = 2, st[p].q = 2;
        return;
    }
    modify(ls(p), x), modify(rs(p), x);
    st[p] = merge(st[ls(p)], st[rs(p)]);
    return;
}
inline SegTree query(int p, int l, int r){
    if(r < st[p].L || st[p].R < l) return (SegTree){1, 1, 1, 1, 1, 1};
    if(l <= st[p].L && st[p].R <= r) return st[p];
    SegTree res = merge(query(ls(p), l, r), query(rs(p), l, r));
    return res;
}

signed main(){
    n = read();
    for(int i = 1; i <= n; i++) a[i].first = read(), a[i].second = read();
    pow2[0] = 1;
    for(int i = 1; i <= n; i++) pow2[i] = pow2[i - 1] * 2 % Mod;
    int ans = 0;
    for(int i = 1; i <= n; i++){
        int x0 = a[i].first;
        ans = (ans + pow2[x0 - 1] % Mod * ((pow2[n - x0] - 1 + Mod) % Mod) % Mod) % Mod;
    }
    ans = ans * 2 % Mod;
    sort(a + 1, a + 1 + n);
    build(1, 1, n);
    for(int i = 1; i < n; i++){
        int y0 = a[i].second;
        modify(1, y0);
        SegTree left = query(1, 1, y0 - 1), right = query(1, y0 + 1, n);
        ans = (ans - (left.b * (right.p - right.b + Mod) % Mod + (left.q - left.b + Mod) * right.b % Mod) % Mod + Mod) % Mod;
    }
    write(ans * 2 % Mod);
    return 0;
}
```
