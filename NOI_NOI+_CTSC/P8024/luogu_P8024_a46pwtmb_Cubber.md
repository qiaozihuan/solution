很好的一道体现 lazy tag 本质的题。

为了体现 lazy tag 的本质，我要把问题讲得形式化一些。

## 普通的线段树

对于操作简单的线段树，我们会开数组 `val` 和 `lz`。其中 `lz` 相当于一个操作，也就是存一个 $\text{Op}$，表示下传的过程中要对所有 $val$ 执行 $val := val \cdot \text{Op}$，即把操作应用在节点上。

在不知道具体操作的情况下，我们只能用 `vector` 暴力记录所有信息。也就是存一个 $\text{Op}$ 列表，表示下传过程中对所有 $val$ 执行 $val := val \cdot \text{Op}_1 \cdot \text{Op}_2 \cdot \cdots \cdot \text{Op}_k$。暴力下传肯定会超时。我们不妨想办法，先搞出一个 $\text{Op}_{all}$，让其不管作用在谁身上，都等价于依次作用 $\text{Op}_1, \text{Op}_2, \cdots, \text{Op}_k$。记为 $\text{Op}_{all} = \text{Op}_1 \cdot \text{Op}_2 \cdot \cdots \cdot \text{Op}_k$。

以区间加为例。我们记“区间加 $v$”的操作为 $\text{Add}(v)$。我们定义两个操作的合并为 $\text{Add}(v) \cdot \text{Add}(w)$。根据定义，$\text{Add}(v) \cdot \text{Add}(w) = \text{Add}(v + w)$。这样每新来一个区间加，我们就可以算出**等价**的一整个新操作，快速下传。也就是我们常写的：

```cpp
void apply_add(int p, int v){
    val[p] += v;
    lz[p] += v;
}
```
这里的 `int v` 就是 $\text{Op}(v)$，`lz[p] += v` 相当于 $\text{Op}(lz[p]) := \text{Op}(lz[p]) \cdot \text{Op}(v)$。

## 两个 tag 的线段树

我发现 [线段树 2](https://www.luogu.com.cn/problem/P3373) 跟这题本质相同，但是前者少一个 tag，所以先讲前者。

要求支持两种修改：

1. 区间加；
2. 区间乘。

记两种操作为 $\text{Add}(v), \text{Mul}(v)$。

这种题的套路是，**钦定操作顺序**，一定先 $\text{Mul}(v)$，再 $\text{Add}(v)$。一个结点的操作记为 $Op(x, y)$，表示对 $val$ 作用时，**依次** 作用 $\text{Mul}(x), \text{Add}(y)$。

如果新来的操作是 $\text{Add}(v)$，则合并是简单的，有：

$$
\begin{aligned}
& \text{Op}(x, y) \cdot \text{Mul}(v)\\
 =\ & \text{Mul}(x) \cdot \text{Add}(y) \cdot \text{Add}(v)\\
 =\ & \text{Mul}(x) \cdot \text{Add}(y + v)\\
 =\ & \text{Op}(x, y + v)
\end{aligned}
$$

那么新来的操作是 $\text{Mul}(v)$，顺序就打乱了，怎么合并呢？其实也好办，把式子写出来看看就知道了。

对于一个 $val$ 作用 $\text{Op}(x, y)$，相当于 $val := x \cdot val + y$。

计算 $\text{Op}(x, y) \cdot \text{Mul}(v)$，也就是考虑对于一个 $val$ 作用 $\text{Op}(x, y)$，再作用 $\text{Mul}(v)$，发现变成了 $(vx) \cdot val + (vy)$，这等价于 $\text{Op}(vx, vy)$。因此我认定 $\text{Op}(x, y) \cdot \text{Mul}(v) = \text{Op}(vx, vy)$。

这样我们就学会了把新来的两种操作融入到旧的 $Op$ 当中，使其 **等价于** **依次** 进行两种操作，然后我们仿照传统线段树，写一个较大的 lazy tag 线段树就可以了。

代码就不放了，毕竟这不是线段树 2 的题解。

## 更多 tag 的线段树

这题需要支持三种修改：

1. 区间加；
2. 区间 min with；
3. 区间 max with。

记三种操作为 $\text{Add}(v), \text{Cut}(v), \text{Plant}(v)$。

还是一样的套路，钦定三种操作的顺序，先 $\text{Add}$，再 $\text{Cut}$，最后 $\text{Plant}$。一个结点的操作记为 $\text{Op}(x, y, z)$，作用在 $val$ 上时相当于依次作用 $\text{Add}(x), \text{Cut}(y), \text{Plant}(z)$。需要解决如下的合并问题。

$$
\text{Op}(x, y, z) \cdot \text{Add}(v) = \text{Op}(?, ?, ?)\\
\text{Op}(x, y, z) \cdot \text{Cut}(v) = \text{Op}(?, ?, ?)\\
\text{Op}(x, y, z) \cdot \text{Plant}(v) = \text{Op}(?, ?, ?)
$$

这个不太好用式子的形式写，但是我们可以根据定义一个一个来想，发现：

$$
\begin{aligned}
\text{Op}(x, y, z) \cdot \text{Add}(v) =\ & \text{Op}(x + v, y + v, z + v)\\
\text{Op}(x, y, z) \cdot \text{Cut}(v) =\ & \text{Op}(x, \min(y, v), \min(z, v))\\
\text{Op}(x, y, z) \cdot \text{Plant}(v) =\ & \text{Op}(x, y, \max(z, v))
\end{aligned}
$$

::::info[核心代码]
```
ll val[2000005];
ll lz_add[2000005], lz_cut[2000005], lz_plant[2000005];
void pull(int p){
    val[p] = max(val[p << 1], val[p << 1 | 1]);
}
void apply_add(int p, ll v){
    val[p] += v; // 直接把操作应用到当前结点

    // 根据上面式子 Op(x, y, z)·Add(v) = Op(x + v, y + v, z + v)
    lz_add[p] += v; 
    lz_cut[p] += v;
    lz_plant[p] += v;
}
void apply_cut(int p, ll v){
    chmin(val[p], v); // 直接把操作应用到当前结点

    // 根据上面式子 Op(x, y, z)·Cut(v) = Op(x, min(y, v), min(z, v))
    chmin(lz_cut[p], v);
    chmin(lz_plant[p], v);
}
void apply_plant(int p, ll v){
    chmax(val[p], v); // 直接把操作应用到当前结点

    // 根据上面式子 Op(x, y, z)·Plant(v) = Op(x, y, max(z, v))
    chmax(lz_plant[p], v);
}
void push(int p){
    // 按照定义的顺序下传
    apply_add(p << 1, lz_add[p]), apply_add(p << 1 | 1, lz_add[p]);
    lz_add[p] = 0;
    apply_cut(p << 1, lz_cut[p]), apply_cut(p << 1 | 1, lz_cut[p]);
    lz_cut[p] = 1e18;
    apply_plant(p << 1, lz_plant[p]), apply_plant(p << 1 | 1, lz_plant[p]);
    lz_plant[p] = -1e18;
}
```
::::

当然 $\text{Op}$ 定义的顺序也可以不同，比如说如果定义 $\text{Op}(x, y, z) = \text{Plant}(x) \cdot \text{Cut}(y) \cdot \text{Add}(z)$，则可有：

$$
\begin{aligned}
\text{Op}(x, y, z) \cdot \text{Plant}(v) &= \text{Op}(\max(x, v - z), \max(y, v - z), z)\\
\text{Op}(x, y, z) \cdot \text{Cut}(v) &= \text{Op}(x, \min(y, v - z), z)\\
\text{Op}(x, y, z) \cdot \text{Add}(v) &= \text{Op}(x, y, z + v)
\end{aligned}
$$

只是顺序不同，化简出来的东西难易程度不同。甚至有的问题中，有的顺序会导致无法化简。

例如线段树 2 中，如果钦定先加法，再乘法，则 $\text{Op}(x, y) \cdot Add(v) = \text{Op}(x + {v \over y}, y)$，出现除法了，我们就不好处理了。

总之视具体情况而定。

::::info[完整代码]
```
#include <bits/stdc++.h>
using namespace std;
typedef unsigned int uint;
typedef long long ll;
typedef unsigned long long ull;
typedef long double ld;
typedef __int128 lll;
typedef __float128 lld;
typedef pair <int, int> pii;
typedef pair <ll, ll> pll;
const int MOD = 998244353;
#define len(x) ((int)x.size())
#define all(x) x.begin(), x.end()
#define rall(x) x.rbegin(), x.rend()

template <typename T> void chmin(T &x, T y) { if (y < x) x = y; }
template <typename T> void chmax(T &x, T y) { if (y > x) x = y; }

int n, q, h[500005];
ll val[2000005];
ll lz_add[2000005], lz_cut[2000005], lz_plant[2000005];
void pull(int p){
    val[p] = max(val[p << 1], val[p << 1 | 1]);
}
void apply_add(int p, ll v){
    val[p] += v;
    lz_add[p] += v;
    lz_cut[p] += v;
    lz_plant[p] += v;
}
void apply_cut(int p, ll v){
    chmin(val[p], v);
    chmin(lz_cut[p], v);
    chmin(lz_plant[p], v);
}
void apply_plant(int p, ll v){
    chmax(val[p], v);
    chmax(lz_plant[p], v);
}
void push(int p){
    apply_add(p << 1, lz_add[p]), apply_add(p << 1 | 1, lz_add[p]);
    lz_add[p] = 0;
    apply_cut(p << 1, lz_cut[p]), apply_cut(p << 1 | 1, lz_cut[p]);
    lz_cut[p] = 1e18;
    apply_plant(p << 1, lz_plant[p]), apply_plant(p << 1 | 1, lz_plant[p]);
    lz_plant[p] = -1e18;
}
void build(int s = 0, int t = n, int p = 1){
    lz_add[p] = 0;
    lz_cut[p] = 1e18;
    lz_plant[p] = -1e18;
    if (s + 1 == t) return val[p] = h[s], void();
    int mid = s + t >> 1;
    build(s, mid, p << 1), build(mid, t, p << 1 | 1);
    pull(p);
}
void add(int l, int r, ll v, int s = 0, int t = n, int p = 1){
    if (l <= s and r >= t) return apply_add(p, v), void();
    int mid = s + t >> 1;
    push(p);
    if (l < mid) add(l, r, v, s, mid, p << 1);
    if (r > mid) add(l, r, v, mid, t, p << 1 | 1);
    pull(p);
}
void cut(int l, int r, ll v, int s = 0, int t = n, int p = 1){
    if (l <= s and r >= t) return apply_cut(p, v), void();
    int mid = s + t >> 1;
    push(p);
    if (l < mid) cut(l, r, v, s, mid, p << 1);
    if (r > mid) cut(l, r, v, mid, t, p << 1 | 1);
    pull(p);
}
void plant(int l, int r, ll v, int s = 0, int t = n, int p = 1){
    if (l <= s and r >= t) return apply_plant(p, v), void();
    int mid = s + t >> 1;
    push(p);
    if (l < mid) plant(l, r, v, s, mid, p << 1);
    if (r > mid) plant(l, r, v, mid, t, p << 1 | 1);
    pull(p);
}
ll get(int l, int r, int s = 0, int t = n, int p = 1){
    if (l <= s and r >= t) return val[p];
    int mid = s + t >> 1;
    push(p);
    ll res = -1e18;
    if (l < mid) chmax(res, get(l, r, s, mid, p << 1));
    if (r > mid) chmax(res, get(l, r, mid, t, p << 1 | 1));
    return res;
}

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0); cout.tie(0);
    
    cin >> n >> q;
    for (int i = 0; i < n; i++) cin >> h[i];
    build();

    while (q--){
        int op, l, r; cin >> op >> l >> r;
        if (op == 1){
            int v; cin >> v;
            add(l, r, v);
        } else if (op == 2){
            int v; cin >> v;
            cut(l, r, v);
        } else if (op == 3){
            int v; cin >> v;
            plant(l, r, v);
        } else {
            cout << get(l, r) << "\n";
        }
    }
    
    return 0;
}
```
::::
