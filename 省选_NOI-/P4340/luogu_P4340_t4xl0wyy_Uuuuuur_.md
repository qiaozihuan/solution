这是一道比较简单的结论题。

我们发现，对于一个已经确定的符号序列，可以将所有**极大连续乘积**看成一个数，那么贡献就是这些数加加减减，如果将所有加减号取反，那么产生的这一对符号序列，最终对答案有贡献的是序列开头的极大连乘积。

朴素算法是，枚举开头极大连乘积，$ans=f[n]+\sum^{n-1}_{i=1}(f[i] \times 2 \times 3^{n-i-1})$，其中 $f[i]$ 是到 $a[i]$ 的前缀积。对于 $f[n]$ 要单独算，因为后面没有符号决定了。

这个东西很容易用线段树维护，叶子结点维护连乘到第 $i$ 位对答案的贡献，对于在位置 $x$ 上的修改，其能影响到区间 $[x,n]$ 的贡献，直接区间乘法乘上 $v \times a[x]^{-1}$ 并更新 $a[x]$。 

当然了，这个题目还有一个头疼的地方就是可能会出现 $0$，而 $0$ 没有逆元，所以我们不能将元素的值改为 $0$，而是记录下标最小的 $0$ 出现位置 $k$，区间询问 $[1,k-1]$，这个可以用 STL set 维护。

对于初值为 $0$ 的，我们随便选一个值给它赋上去就行了。

```cpp
#include <bits/stdc++.h>
#define int long long
#define ls(x) ((x) << 1)
#define rs(x) ((x) << 1 | 1)

using namespace std;
const int mod = 1e9 + 7;
const int N = 1e5 + 5;
int n, q;
int val[N * 4];
int a[N];
int tag[N * 4];
set<int> zero;
int pow_mod(int a, int b) {
    int res = 1;
    while (b) {
        if (b & 1) res = res * a % mod;
        a = a * a % mod;
        b >>= 1;
    }   
    return res;
}
int mult(int x, int y) {
    return x * y % mod;
}
int add(int x, int y) {
    return (x + y) % mod;
}
int inv(int x) {
    return pow_mod(x, mod - 2);
}
void pushup(int p) {
    val[p] = add(val[ls(p)], val[rs(p)]);
}
void pushdown(int p) {
    if (tag[p] != 1) {
        tag[ls(p)] = mult(tag[ls(p)], tag[p]);
        val[ls(p)] = mult(val[ls(p)], tag[p]);
        tag[rs(p)] = mult(tag[rs(p)], tag[p]);
        val[rs(p)] = mult(val[rs(p)], tag[p]);
        tag[p] = 1;
    }
}
void build(int l, int r, int p, int& num) {
    tag[p] = 1;
    if (l == r) {
        if (a[l] == 0) {
            a[l] = 1;
            zero.insert(l);
        }
        num = mult(num, a[l]);
        if (l == n) val[p] = num;
        else val[p] = mult(num, 2 * pow_mod(3, n - l - 1));
        return ;
    }
    int mid = l + r >> 1;
    build(l, mid, ls(p), num);
    build(mid + 1, r, rs(p), num);
    pushup(p);
}
void update(int l, int r, int x, int y, int p, int v) {
    if (x <= l && r <= y) {
        val[p] = mult(val[p], v);
        tag[p] = mult(tag[p], v);
        return ;
    }
    pushdown(p);
    int mid = l + r >> 1;
    if (x <= mid) update(l, mid, x, y, ls(p), v);
    if (y > mid) update(mid + 1, r, x, y, rs(p), v);
    pushup(p);
}
int query(int l, int r, int x, int y, int p) {
    if (x > y) return 0;
    if (x <= l && r <= y) {
        return val[p];
    }
    pushdown(p);
    int mid = l + r >> 1;
    int res = 0;
    if (x <= mid) res = add(res, query(l, mid, x, y,ls(p)));
    if (y > mid) res = add(res, query(mid + 1, r, x, y, rs(p)));
    return res;
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin >> n >> q;
    for (int i = 1; i <= n; i++) cin >> a[i];
    int tmp = 1;
    build(1, n, 1, tmp);
    zero.insert(n + 1);
    while (q--) {
        int x, v;
        cin >> x >> v;
        int tmp = v;
        v = mult(v, inv(a[x]));
        if (v != 0) a[x] = tmp, zero.erase(x), update(1, n, x, n, 1, v);
        else zero.insert(x);
        cout << query(1, n, 1, *zero.begin() - 1, 1) << '\n';
    }
    return 0;
}
```
