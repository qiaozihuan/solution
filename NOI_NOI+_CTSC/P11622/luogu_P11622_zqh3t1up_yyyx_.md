题意：$q$ 次询问，每次询问给定 $x,l,r$，对于每个 $i\in [l,r]$，令 $x=\max(x,a_i-x)$，输出最后的 $x$。

$x=\max(x,a_i-x)$ 这样的操作无法合并，并且与变量 $x$ 相关，无法使用一般线段树维护。

考虑操作实质：若 $x\leq\lfloor \frac{a_i}{2} \rfloor$，则令 $x\gets a_i-x$。

那我们可以考虑对于任意一个经过 $a_i$ 的 $x$：

- $x\gets a_i-x$，$x\in (-\infty,\lfloor \frac{a_i}{2} \rfloor)$
- $x$ 不变，$x\in [\lfloor \frac{a_i}{2} \rfloor, +\infty)$

这一类询问区间可拆、关于值域的操作可以使用扫描线+平衡树维护。

具体地：

1. 将询问离线。
2. 遍历 $a$ 数组，对于每个 $i$，遍历若干个左端点为 $i$ 的区间，将对应的 $x$ 插入平衡树。
3. 把平衡树上小于 $\lfloor \frac{a_i}{2} \rfloor$ 的元素改为 $a_i-x$。这里可以在平衡树上打标记，注意下传时先乘后加，加法标记也要乘$-1$，左右儿子互换等。
4. 对于每个 $i$，遍历若干个右端点为 $i$ 的区间，将对应的 $x$ 取出值。
5. 按序输出。

特别的，第三步中涉及平衡树合并操作。显然第三步拆分出的其中一棵树在操作后和另一棵树**值域有交**，这是 FHQ-Treap 的 merge 操作无法实现的。

允许值域有交的合并：


```cpp
inline int Merge(int x, int y)
{
    int z = 0;
    while (x && y)
    {
        ll wx = Min(x), wy = Min(y);
        if (wx > wy)
            swap(wx, wy), swap(x, y);
        int w = 0;
        split(x, wy, w, x);
        z = merge(z, w);
    }
    return merge(merge(z, x), y);
}
```

---

我们考虑这样合并的时间复杂度：

（部分引自[中文证明](https://www.luogu.com.cn/article/nromhkwj)、[英文原证明](https://codeforces.com/blog/entry/108601)）

对于一个有序序列 $A = [x_1, x_2, ..., x_n]$，我们定义其势能函数如下。

$$\pi(A) = \sum_{i=1}^{n-1} \log(x_{i+1} - x_{i})$$


```cpp
             <-d1->         <--d2-->      <--d3-->       <---d4--->
A = {[--a1--],                      [-a2-],                        [--a3--]}
B = {              [---b1---],                     [-b2-]                  }
```

假设此时要合并 $A$ 序列和 $B$ 序列，并且 $A$ 与 $B$ 中的值形成了 $k$ 个连续段 $a_i(i\in [1,\frac{k}{2}])$ 和 $b_i(i\in [1,\frac{k}{2}])$，且值域相邻的连续段之间有距离 $d_i(i\in [1,k])$。

有：

$$\Delta \pi = \pi (A) + \pi (B) - \pi (A \cup B)$$

所以：

$$\Delta \pi = \log (d_1 + b_1 + d_2) + \log (d_2 + a_2 + d_3) + \cdots + \log (d_{k-1} + a_{\frac{k}{2}} + d_{k})$$ 

$$- (\log d_1 + \log d_2 + \cdots + \log d_k)$$

进行放缩：

$$\Delta \pi \geq \log (d_1 + d_2) + \cdots + \log (d_{k-1} + d_k)$$ 

$$- (\log d_1 + \cdots + \log d_k)$$

由 $\log$ 函数的凹函数的性质，有：

$$\log (\frac{a + b}{2}) \geq \frac{\log a + \log b}{2}$$
 
$$\log(a+b) \geq 1 + \frac{1}{2}(\log a + \log b)$$

原式：

$$\Delta \pi = \log (d_1 + b_1 + d_2) + \log (d_2 + a_2 + d_3) + \cdots + \log (d_{k-1} + a_{\frac{k}{2}} + d_{k})$$ 

$$- (\log d_1 + \log d_2 + \cdots + \log d_k)$$

然后：

$$\Delta \pi \geq (\log (d_1 + d_2) + \cdots + \log (d_{k-1} + d_k)) + \log(d_k + d_1)$$ 

$$- (\log d_1 + \cdots + \log d_k) - \log(d_k + d_1)$$

整合：

$$\Delta \pi \geq k - \log (d_1 + d_k)$$

也就是说，每次合并两个颜色段为 $k$ 的序列时，总势能至少减少 $k−\log V$，可以看做减少 $k$、增加 $\log V$。同时容易发现序列合并后再拆开只会减小势能。初始时势能至多为 $O(n\log V)$，故总势能至多为 $O((n+q)\log V)$，加上 FHQ-Treap 的复杂度我们得到了 $O((n+q)\log V\log n)$。

---

总时间复杂度 $O((n+q)\log V\log n)$，空间是线性的。

注意细节、~~顺便卡常~~即可通过。


```cpp
#include <bits/stdc++.h>

char yyyx[1 << 20], *yx, *xy;
#define getchar() (yx == xy && (xy = (yx = yyyx) + fread(yyyx, 1, 1 << 20, stdin), yx == xy) ? 0 : *yx++)

template <typename T>
inline void read(T &x)
{
    x = 0;
    register char c = getchar();
    register short f = 1;
    while (c < '0' || c > '9')
    {
        if (c == '-')
            f = -1;
        c = getchar();
    }
    while (c >= '0' && c <= '9')
    {
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    x *= f;
}

template <typename T, typename... Args>
inline void read(T &x, Args &...temps)
{
    read(x), read(temps...);
}

using namespace std;
const int N = 2e5 + 5;
typedef long long ll;
#define reg register

unsigned seed = 1;
inline unsigned rd()
{
    seed *= 9999991;
    return seed;
}

struct node
{
    int l, r, fa;
    ll val;
    unsigned key;
    ll add;
    bool mul;
} a[N];

int st[N], top;

inline void print(ll x)
{
    if (x == 0)
        putchar('0');
    else
    {
        if (x < 0)
        {
            putchar('-');
            x = -x;
        }
        while (x)
            st[++top] = x % 10, x /= 10;
        while (top)
            putchar(st[top--] ^ 48);
    }
    putchar('\n');
}

struct BalanceTree
{
    int rt, tot;
    inline void build() { rt = tot = 0; }
    inline int new_node(ll val)
    {
        ++tot;
        a[tot].val = val;
        a[tot].key = rd();
        return tot;
    }
    inline void push_up(int p)
    {
        a[a[p].l].fa = a[a[p].r].fa = p;
    }
    inline void Add(int p, ll w)
    {
        a[p].val += w;
        a[p].add += w;
    }
    inline void Mul(int p)
    {
        a[p].val = -a[p].val;
        a[p].mul = !a[p].mul;
        a[p].add = -a[p].add;
        swp(a[p].l, a[p].r);
    }
    inline void push_down(int p)
    {
        if (a[p].mul)
            Mul(a[p].l), Mul(a[p].r), a[p].mul = 0;
        if (a[p].add)
            Add(a[p].l, a[p].add), Add(a[p].r, a[p].add), a[p].add = 0;
    }
    inline void split(int p, ll val, int &x, int &y)
    {
        if (!p)
            x = y = 0;
        else
        {
            push_down(p);
            if (a[p].val <= val)
            {
                x = p;
                split(a[p].r, val, a[p].r, y);
            }
            else
            {
                y = p;
                split(a[p].l, val, x, a[p].l);
            }
            push_up(p);
        }
    }
    inline int merge(int x, int y)
    {
        if (!x || !y)
            return x | y;
        if (a[x].key > a[y].key)
        {
            push_down(x);
            a[x].r = merge(a[x].r, y);
            push_up(x);
            return x;
        }
        else
        {
            push_down(y);
            a[y].l = merge(x, a[y].l);
            push_up(y);
            return y;
        }
    }
    inline ll Min(int x)
    {
        while (a[x].l)
            push_down(x), x = a[x].l;
        return a[x].val;
    }
    inline void swp(ll &x, ll &y)
    {
        x ^= y ^= x ^= y;
    }
    inline void swp(int &x, int &y)
    {
        x ^= y ^= x ^= y;
    }
    inline int Merge(int x, int y)
    {
        reg int z = 0;
        while (x && y)
        {
            ll wx = Min(x), wy = Min(y);
            if (wx > wy)
                swp(wx, wy), swp(x, y);
            reg int w = 0;
            split(x, wy, w, x);
            z = merge(z, w);
        }
        return merge(merge(z, x), y);
    }
    inline int ins(ll val)
    {
        reg int x = 0, y = 0;
        split(rt, val, x, y);
        rt = merge(merge(x, new_node(val)), y);
        return tot;
    }
    inline void upd(ll val)
    {
        reg int x = 0, y = 0;
        split(rt, val >> 1, x, y);
        Mul(x), Add(x, val);
        rt = Merge(x, y);
    }
    inline ll query(int p)
    {
        reg int q = p;
        top = 0;
        while (q = a[q].fa)
            st[++top] = q;
        while (top)
            push_down(st[top--]);
        return a[p].val;
    }
} bt;

int n, m;
ll b[N];
vector<tuple<ll, int, int>> q[N];
vector<pair<int, int>> det[N];
ll ans[N];

signed main()
{
    read(n, m);
    for (reg int i = 1; i <= n; i++)
        read(b[i]);
    for (reg int i = 1; i <= m; i++)
    {
        ll x;
        int l, r;
        read(x, l, r);
        q[l].emplace_back(x, r, i);
    }
    bt.build();
    for (reg int i = 1; i <= n; i++)
    {
        for (auto [x, r, id] : q[i])
            det[r].emplace_back(bt.ins(x), id);
        bt.upd(b[i]);
        for (auto [tag, id] : det[i])
            ans[id] = bt.query(tag);
    }
    for (reg int i = 1; i <= m; i++)
        print(ans[i]);

    return 0;
}
```
