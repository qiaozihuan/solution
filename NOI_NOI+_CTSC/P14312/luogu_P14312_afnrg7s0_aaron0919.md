# kdt 略解

简介：本文主要介绍 kdt 的结构体封装和替罪羊维护写法。

其实我都不会替罪羊，只会替罪羊维护的 kdt，同时~~更新~~更正了复杂度证明。

### 题意

本题需要支持的操作：

1. 插点；
2. 矩形（立方体）加；
3. 矩形（立方体）求和。

然后卡空间，时限很松。

这不就是 kdt 板题吗。

### 算法介绍

#### 应用

可以高效支持**在线**高维矩形查询问题。

也可以通过剪枝解决一些平面点对问题。

#### 原理

以下只讨论二维情况，三维请自行类比。

kdt 具有二叉搜索树的形态，二叉搜索树人话就是中序遍历是有序的带权二叉树。

既然中序遍历是有序的可以搜索，我们可以通过每次选中位数做根，建出一棵树，例如：

```
before: (0,4) (2,0) (1,3) (2,4) (1,4) (2,2) (0,0)
sorted: (0,0) (0,4) (1,3) (1,4) (2,0) (2,2) (2,4)

          (1,4)
        /       \
     (0,4)     (2,2)
    /    \     /    \
 (0,0) (1,3) (2,0) (2,4)

```

如果直接这样建，建完观察 `(0,4)` 所在子树，不像 `(2,2)` 的子树某一维有序，这样不方便查询矩形，所以每次我们选择某一维的中位数，切割成两个子矩形，方便查找以及查找时的剪枝。

虽然这样操作后就不是二叉搜索树了，但是具有二叉搜索树的形态（大概就是这个意思），所以我们的矩形查询能被切割成两个子矩形，同时为了保证复杂度，每一维轮流选中位数。

```
before:
          (1,4)
        /       \
     (0,4)     (2,2)
    /    \     /    \
 (0,0) (1,3) (2,0) (2,4)

now:
          (1,4)
        /       \           sorted by x
     (1,3)     (2,2)
    /    \     /    \       sorted by y
 (0,0) (0,4) (2,0) (2,4)

```

或者看图。

![图挂了来这下 https://www.luogu.com.cn/problem/U626053](https://cdn.luogu.com.cn/upload/image_hosting/tm447glz.png)

这样我们要查找矩形 `[(0,2),(2,4)]` 就可以这样递归搜索。

```
                   included-(1,3) ---+                +--- included-(2,2)
          (1,4)                      |  [(0,2),(2,4)] |
        /       \    divided by x=1 -+--/           \-+- included-(1,4)
     (1,3)     (2,2)           [(0,2),(1,4)]    [(1,2),(2,4)]
    /    \     /    \         /  by y=3  \        /  by y=2  \
 (0,0) (0,4) (2,0) (2,4)  (none) included-(0,4) (skip)  included-(2,4)

```

亦或看图。~~你看得出来在打架，我想尝试让你懂。~~

![图挂了来这下 https://www.luogu.com.cn/problem/U626053](https://cdn.luogu.com.cn/upload/image_hosting/zbyhgdu6.png)

### 复杂度证明（伪证存档）

我们查询一个矩形有如下三个流程：

1. 如果查询与当前结点的区域无交集，直接跳出；
2. 如果查询将当前结点的区域包含，直接跳出并上传答案；
3. 有交集但不包含，继续递归求解。

明显的，复杂度来源于第三类查询。

因为上文说到按照轮流按照每一维进行划分，这样平面就会划分为若干个矩形。

假设我们查询一条竖线左侧的结点（结点代表一个矩形），那么按照竖线（也就是 $x$ 这一维）划分的结点都可以剪掉一半的结点。

引用一张来自 [_Wallace_](https://www.cnblogs.com/-Wallace-/p/kdt-time.html) 的图。

![图挂了来这下 https://www.luogu.com.cn/problem/U626053](https://cdn.luogu.com.cn/upload/image_hosting/8bddpw0v.png)

可以清楚看到，每两层可以减一次枝，每个结点又有两个儿子，也就是说每隔一层点数翻倍。

因此复杂度是：

$$
\sum_{i=0}^{\frac{h}{2}}2^i\approx2^{\frac{h}{2}}\approx2^{\frac{\log_2n}{2}}=\sqrt n.
$$

其中 $h$ 是树高，通过替罪羊维护期望为 $O(\log_2n)$，类似的，$k$ 维时复杂度为 $O(n^{1-\frac{1}{k}})$。

### 复杂度证明

上面那个被打假了，原因很简单，替罪羊树高不对。

吓哭了，原来我一直写的替罪羊复杂度竟然是对的！

接下来的部分摘自 [$\text{\color{black}M\color{red}ZMTab}$](https://www.luogu.com.cn/user/1046687) 的文章[基于替罪羊树维护的 K‑D Tree 复杂度证明](https://www.luogu.com.cn/article/shh0v8zb)。

我们只讨论查询的复杂度问题，在 $\alpha$ 取适当值的时候重构复杂度等同替罪羊树，这里默认 `nth_element` 是摊还 $O(n)$ 的。

具体的，我们考虑接着上面的证明并考虑替罪羊的平衡问题，我们不能再像前面一样直接令每层的子树大小都为原来的一半。因为替罪羊只保证重量平衡，而不保证每次划分后严格减半，这会直接影响查询复杂度。

考虑二维情况。假设当前有一个大小为 $n$ 的矩形区域，连续经过一次 $x$ 划分和一次 $y$ 划分，以下默认 $\alpha\in(0.5,1)$。

如果第一次划分后两个子树大小分别取最坏情况即临界平衡 $\alpha n,(1-\alpha)n$，那么继续按另一维划分后，四个孙子子树的大小最坏会取到 $\alpha^2n,\alpha(1-\alpha)n,\alpha(1-\alpha)n,(1-\alpha)^2n$。

查询矩形的边界最多只会穿过其中两个子矩形，考虑最坏情况下取到了最大的两个子树即 $\alpha^2n,\alpha(1-\alpha)n$。

于是得到递推式 $T(n)=T(\alpha^2n)+T(\alpha(1-\alpha)n)+O(1)$。

这递推式我啥也不会，但是根据大佬的证明，可以用 Akra-Bazzi 定理求解。设 $p$ 满足 $(\alpha^2)^p+[(1-\alpha)\alpha]^p=1$，那么可以得到 $T(n)=\Theta(n^p)$，其中 $p$ 略大于 $0.5$，在实际应用场景中通常满足 $n^{p-0.5}\le10$。

笨蛋也有笨蛋的证法，我们取 $\alpha=0.6$，去 [Wolfram Alpha](https://www.wolframalpha.com/input?i2d=true&i=T%5C%2840%29n%5C%2841%29%3DT%5C%2840%290.36n%5C%2841%29%2BT%5C%2840%290.24n%5C%2841%29%2BO%5C%2840%291%5C%2841%29&lang=zh) 上看一下，发现 $T(n)\in\Theta(n^{0.571591})_{n\to\infin}$。

同理可以得到三维情况的复杂度，不再赘述。

### 代码实现

#### 建树

建树时需要求中位数，并且要把小于中位数的放一边，剩下的放另一边。

你可能会说直接提前 `sort` 不行吗，确实不可以直接 `sort`，因为不同深度会按不同维度排序，所以你可以手打一个带层数的快排，以支持不同深度会按不同维度排序。

更好的懒人方法可以在建树的时候直接用 `nth_element()`，自动把中位数排到正确位置，同时可以自定义比较函数。

#### 查询

为了支持高维矩形查询，我们需要记录每一个矩形中每一维度上的坐标的最大值和最小值，递归查询时发现与这个矩形无交（上面的 `(skip)`）就跳过，否则递归到分割后的矩形。

#### 插入

如何实现插入，直接看作一个矩形搜到对应空结点新建即可。

但是如果往一个地方插入过多的结点就炸了，所以需要重构。

#### 重构

具体的，如果一个结点的较大子树大小超过预先设定的比例，就炸掉重构。

重构很简单，暴力遍历把点拎出来再重新建树，期望复杂度见上。

~~小优化：改为根号重构或二进制分组，简单修改即可，这样就能保证树高了。~~

#### 区间加

还是搜到矩阵，打个 tag 就行了，以后每次搜到一个结点就 `pushdown`。

### 实现细节

`K` 是维数。

使用宏定义以减少实现难度。

```cpp
#define tu t[u]
#define lu t[tu.ls]
#define ru t[tu.rs]
#define ALPHA 0.7
```

#### 点

点是单独维护的，单开个结构体，和结点不同，结点要维护子树信息。

```cpp
struct Pnt
{
    int p[K], val;
};
```

#### 结点

注意构造时清空，方便实现。

最好写成默认构造。

```cpp
struct nde
{
    int ls, rs, low[K], hig[K], siz, sum, tag;
    Pnt p;
    nde()
    {
        ls = rs = siz = sum = tag = 0;
        fill(low, low + K, INF), fill(hig, hig + K, -INF);
    }
} t[N];
```

默认清空，方便以下调用。

#### 维护树

包括了清空、获取新结点、建树和重构。

注意每次清空后要重设上下界，而这一步通过 `nde()` 的构造函数实现。

```cpp
int poo[N];
int _vec;
Pnt vec[N];
int newnde()
{
    if (*poo)
    {
        return poo[(*poo)--];
    }
    return ++tot;
}
void clear(int u)
{
    if (!u)
    {
        return;
    }
    pushdown(u);
    clear(tu.ls);
    vec[++_vec] = tu.p;
    clear(tu.rs);
    tu = nde();
    poo[++*poo] = u;
}
int build(int l, int r, int dep)
{
    if (l > r)
    {
        return 0;
    }
    int u = newnde(), mid = (l + r) >> 1;
    nth_element(vec + l, vec + mid, vec + r + 1, [&](const Pnt &x, const Pnt &y)
                { return x.p[dep] < y.p[dep]; });
    tu.p = vec[mid];
    tu.ls = build(l, mid - 1, (dep + 1) % K);
    tu.rs = build(mid + 1, r, (dep + 1) % K);
    pushup(u);
    return u;
}
void check(int &u, int dep)
{
    if (tu.siz * ALPHA < max(lu.siz, ru.siz))
    {
        _vec = 0;
        clear(u);
        u = build(1, _vec, dep);
    }
}
```

#### 修改

```cpp
void pushup(int u)
{
    for (int k = 0; k < K; ++k)
    {
        tu.low[k] = min({lu.low[k], ru.low[k], tu.p.p[k]});
        tu.hig[k] = max({lu.hig[k], ru.hig[k], tu.p.p[k]});
    }
    tu.sum = lu.sum + ru.sum + tu.p.val;
    tu.siz = lu.siz + ru.siz + 1;
}
void down(int u, int tag)
{
    if (u)
    {
        tu.p.val += tag;
        tu.tag += tag;
        tu.sum += tu.siz * tag;
    }
}
void pushdown(int u)
{
    if (tu.tag)
    {
        down(tu.ls, tu.tag);
        down(tu.rs, tu.tag);
        tu.tag = 0;
        pushup(u);
    }
}
```

#### 判断

相离或包含的辅助函数。

```cpp
bool in(int p[K], int low[K], int hig[K])
{
    for (int k = 0; k < K; ++k)
    {
        if (!(low[k] <= p[k] && p[k] <= hig[k]))
        {
            return 0;
        }
    }
    return 1;
}
inline bool out(int x, int y, int l, int r)
{
    return y < l || r < x;
}
```

#### 插入

注意插入的 `newnde()` 只会返回未使用过的结点，而我们重载了 `nde()` 默认构造函数，所以可以直接 `pushup()`。

```cpp
void insert(int &u, const Pnt &p, int dep)
{
    if (!u)
    {
        u = newnde();
        tu.p = p;
        pushup(u);
        return;
    }
    pushdown(u);
    if (p.p[dep] < tu.p.p[dep])
    {
        insert(tu.ls, p, (dep + 1) % K);
    }
    else
    {
        insert(tu.rs, p, (dep + 1) % K);
    }
    pushup(u);
    check(u, dep);
}
```

#### 加和查

避免传参，减少常数。

```cpp
int _low[K], _hig[K], _val;
int query(int low[K], int hig[K])
{
    if (tot == 0)
    {
        return 0;
    }
    copy(low, low + K, _low), copy(hig, hig + K, _hig);
    return _query(rt);
}
void add(int low[K], int hig[K], int val)
{
    if (tot == 0)
    {
        return;
    }
    copy(low, low + K, _low), copy(hig, hig + K, _hig);
    _val = val;
    _add(rt);
}
int _query(int u)
{
    if (!u)
    {
        return 0;
    }
    pushdown(u);
    if (in(tu.low, _low, _hig) && in(tu.hig, _low, _hig))
    {
        return tu.sum;
    }
    for (int k = 0; k < K; ++k)
    {
        if (out(tu.low[k], tu.hig[k], _low[k], _hig[k]))
        {
            return 0;
        }
    }
    int res = 0;
    if (in(tu.p.p, _low, _hig))
    {
        res += tu.p.val;
    }
    return res + _query(tu.ls) + _query(tu.rs);
}
void _add(int u)
{
    if (!u)
    {
        return;
    }
    pushdown(u);
    if (in(tu.low, _low, _hig) && in(tu.hig, _low, _hig))
    {
        down(u, _val);
        return;
    }
    for (int k = 0; k < K; ++k)
    {
        if (out(tu.low[k], tu.hig[k], _low[k], _hig[k]))
        {
            return;
        }
    }
    if (in(tu.p.p, _low, _hig))
    {
        tu.p.val += _val;
    }
    _add(tu.ls), _add(tu.rs);
    pushup(u);
}
```

---

以下是额外补的。

#### 建树

对于这道题不需要提前对若干结点建树，若需要的话，可以类似这样（另一份代码里拷的，自行类比）。

```cpp
cin >> n;
for (int i = 1; i <= n; ++i)
{
    cin >> t.vec[i].x >> t.vec[i].y >> t.vec[i].z;
    t.vec[i].cnt = 1;
}
t.rt = t.build(1, n, 0);
```

#### 删点

曾经被坑过，乱删复杂度就炸了，或是 RE 死活调不出来。

可以插入负的点权，如数点就加入 `cnt=-1` 的点。

### Code

拼起来，同时复制一份改成三维，就有了 $13K$，因为封装了又套了层 `namespace` 避免重名，光是 `tab` 就有 $6K$。

:::info[屎山]
```cpp
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
#define int ll

const int INF = 1e18;
const int MOD = 998244353;
using it2 = array<int, 2>;

#define tu t[u]
#define lu t[tu.ls]
#define ru t[tu.rs]
#define ALPHA 0.7
namespace KDT2
{
    constexpr int K = 2;
    constexpr int N = 1.5e5 + 3;
    struct Pnt
    {
        int p[K], val;
    };
    struct KDT
    {
        int tot, rt;
        struct nde
        {
            int ls, rs, low[K], hig[K], siz, sum, tag;
            Pnt p;
            nde()
            {
                ls = rs = siz = sum = tag = 0;
                fill(low, low + K, INF), fill(hig, hig + K, -INF);
            }
        } t[N];
        int poo[N];
        int _vec;
        Pnt vec[N];
        void pushup(int u)
        {
            for (int k = 0; k < K; ++k)
            {
                tu.low[k] = min({lu.low[k], ru.low[k], tu.p.p[k]});
                tu.hig[k] = max({lu.hig[k], ru.hig[k], tu.p.p[k]});
            }
            tu.sum = lu.sum + ru.sum + tu.p.val;
            tu.siz = lu.siz + ru.siz + 1;
        }
        void down(int u, int tag)
        {
            if (u)
            {
                tu.p.val += tag;
                tu.tag += tag;
                tu.sum += tu.siz * tag;
            }
        }
        void pushdown(int u)
        {
            if (tu.tag)
            {
                down(tu.ls, tu.tag);
                down(tu.rs, tu.tag);
                tu.tag = 0;
                pushup(u);
            }
        }
        int newnde()
        {
            if (*poo)
            {
                return poo[(*poo)--];
            }
            return ++tot;
        }
        void clear(int u)
        {
            if (!u)
            {
                return;
            }
            pushdown(u);
            clear(tu.ls);
            vec[++_vec] = tu.p;
            clear(tu.rs);
            tu = nde();
            poo[++*poo] = u;
        }
        bool in(int p[K], int low[K], int hig[K])
        {
            for (int k = 0; k < K; ++k)
            {
                if (!(low[k] <= p[k] && p[k] <= hig[k]))
                {
                    return 0;
                }
            }
            return 1;
        }
        inline bool out(int x, int y, int l, int r)
        {
            return y < l || r < x;
        }
        int build(int l, int r, int dep)
        {
            if (l > r)
            {
                return 0;
            }
            int u = newnde(), mid = (l + r) >> 1;
            nth_element(vec + l, vec + mid, vec + r + 1, [&](const Pnt &x, const Pnt &y)
                        { return x.p[dep] < y.p[dep]; });
            tu.p = vec[mid];
            tu.ls = build(l, mid - 1, (dep + 1) % K);
            tu.rs = build(mid + 1, r, (dep + 1) % K);
            pushup(u);
            return u;
        }
        void check(int &u, int dep)
        {
            if (tu.siz * ALPHA < max(lu.siz, ru.siz))
            {
                _vec = 0;
                clear(u);
                u = build(1, _vec, dep);
            }
        }
        void insert(int &u, const Pnt &p, int dep)
        {
            if (!u)
            {
                u = newnde();
                tu.p = p;
                pushup(u);
                return;
            }
            pushdown(u);
            if (p.p[dep] < tu.p.p[dep])
            {
                insert(tu.ls, p, (dep + 1) % K);
            }
            else
            {
                insert(tu.rs, p, (dep + 1) % K);
            }
            pushup(u);
            check(u, dep);
        }
        int _low[K], _hig[K], _val;
        int query(int low[K], int hig[K])
        {
            if (tot == 0)
            {
                return 0;
            }
            copy(low, low + K, _low), copy(hig, hig + K, _hig);
            return _query(rt);
        }
        void add(int low[K], int hig[K], int val)
        {
            if (tot == 0)
            {
                return;
            }
            copy(low, low + K, _low), copy(hig, hig + K, _hig);
            _val = val;
            _add(rt);
        }
        int _query(int u)
        {
            if (!u)
            {
                return 0;
            }
            pushdown(u);
            if (in(tu.low, _low, _hig) && in(tu.hig, _low, _hig))
            {
                return tu.sum;
            }
            for (int k = 0; k < K; ++k)
            {
                if (out(tu.low[k], tu.hig[k], _low[k], _hig[k]))
                {
                    return 0;
                }
            }
            int res = 0;
            if (in(tu.p.p, _low, _hig))
            {
                res += tu.p.val;
            }
            return res + _query(tu.ls) + _query(tu.rs);
        }
        void _add(int u)
        {
            if (!u)
            {
                return;
            }
            pushdown(u);
            if (in(tu.low, _low, _hig) && in(tu.hig, _low, _hig))
            {
                down(u, _val);
                return;
            }
            for (int k = 0; k < K; ++k)
            {
                if (out(tu.low[k], tu.hig[k], _low[k], _hig[k]))
                {
                    return;
                }
            }
            if (in(tu.p.p, _low, _hig))
            {
                tu.p.val += _val;
            }
            _add(tu.ls), _add(tu.rs);
            pushup(u);
        }
    };
}
namespace KDT3
{
    constexpr int K = 3;
    constexpr int N = 1e5 + 3;
    struct Pnt
    {
        int p[K], val;
    };
    struct KDT
    {
        int tot, rt;
        struct nde
        {
            int ls, rs, low[K], hig[K], siz, sum, tag;
            Pnt p;
            nde()
            {
                ls = rs = siz = sum = tag = 0;
                fill(low, low + K, INF), fill(hig, hig + K, -INF);
            }
        } t[N];
        int poo[N];
        int _vec;
        Pnt vec[N];
        void pushup(int u)
        {
            for (int k = 0; k < K; ++k)
            {
                tu.low[k] = min({lu.low[k], ru.low[k], tu.p.p[k]});
                tu.hig[k] = max({lu.hig[k], ru.hig[k], tu.p.p[k]});
            }
            tu.sum = lu.sum + ru.sum + tu.p.val;
            tu.siz = lu.siz + ru.siz + 1;
        }
        void down(int u, int tag)
        {
            if (u)
            {
                tu.p.val += tag;
                tu.tag += tag;
                tu.sum += tu.siz * tag;
            }
        }
        void pushdown(int u)
        {
            if (tu.tag)
            {
                down(tu.ls, tu.tag);
                down(tu.rs, tu.tag);
                tu.tag = 0;
                pushup(u);
            }
        }
        int newnde()
        {
            if (*poo)
            {
                return poo[(*poo)--];
            }
            return ++tot;
        }
        void clear(int u)
        {
            if (!u)
            {
                return;
            }
            pushdown(u);
            clear(tu.ls);
            vec[++_vec] = tu.p;
            clear(tu.rs);
            tu = nde();
            poo[++*poo] = u;
        }
        bool in(int p[K], int low[K], int hig[K])
        {
            for (int k = 0; k < K; ++k)
            {
                if (!(low[k] <= p[k] && p[k] <= hig[k]))
                {
                    return 0;
                }
            }
            return 1;
        }
        inline bool out(int x, int y, int l, int r)
        {
            return y < l || r < x;
        }
        int build(int l, int r, int dep)
        {
            if (l > r)
            {
                return 0;
            }
            int u = newnde(), mid = (l + r) >> 1;
            nth_element(vec + l, vec + mid, vec + r + 1, [&](const Pnt &x, const Pnt &y)
                        { return x.p[dep] < y.p[dep]; });
            tu.p = vec[mid];
            tu.ls = build(l, mid - 1, (dep + 1) % K);
            tu.rs = build(mid + 1, r, (dep + 1) % K);
            pushup(u);
            return u;
        }
        void check(int &u, int dep)
        {
            if (tu.siz * ALPHA < max(lu.siz, ru.siz))
            {
                _vec = 0;
                clear(u);
                u = build(1, _vec, dep);
            }
        }
        void insert(int &u, const Pnt &p, int dep)
        {
            if (!u)
            {
                u = newnde();
                tu.p = p;
                pushup(u);
                return;
            }
            pushdown(u);
            if (p.p[dep] < tu.p.p[dep])
            {
                insert(tu.ls, p, (dep + 1) % K);
            }
            else
            {
                insert(tu.rs, p, (dep + 1) % K);
            }
            pushup(u);
            check(u, dep);
        }
        int _low[K], _hig[K], _val;
        int query(int low[K], int hig[K])
        {
            if (tot == 0)
            {
                return 0;
            }
            copy(low, low + K, _low), copy(hig, hig + K, _hig);
            return _query(rt);
        }
        void add(int low[K], int hig[K], int val)
        {
            if (tot == 0)
            {
                return;
            }
            copy(low, low + K, _low), copy(hig, hig + K, _hig);
            _val = val;
            _add(rt);
        }
        int _query(int u)
        {
            if (!u)
            {
                return 0;
            }
            pushdown(u);
            if (in(tu.low, _low, _hig) && in(tu.hig, _low, _hig))
            {
                return tu.sum;
            }
            for (int k = 0; k < K; ++k)
            {
                if (out(tu.low[k], tu.hig[k], _low[k], _hig[k]))
                {
                    return 0;
                }
            }
            int res = 0;
            if (in(tu.p.p, _low, _hig))
            {
                res += tu.p.val;
            }
            return res + _query(tu.ls) + _query(tu.rs);
        }
        void _add(int u)
        {
            if (!u)
            {
                return;
            }
            pushdown(u);
            if (in(tu.low, _low, _hig) && in(tu.hig, _low, _hig))
            {
                down(u, _val);
                return;
            }
            for (int k = 0; k < K; ++k)
            {
                if (out(tu.low[k], tu.hig[k], _low[k], _hig[k]))
                {
                    return;
                }
            }
            if (in(tu.p.p, _low, _hig))
            {
                tu.p.val += _val;
            }
            _add(tu.ls), _add(tu.rs);
            pushup(u);
        }
    };
}

KDT2::KDT kdt2;
KDT3::KDT kdt3;

signed main()
{
    cin.tie(0)->sync_with_stdio(false), cout.setf(ios::fixed), cout.precision(10);

    int k, m, lst = 0;
    assert(cin >> k >> m);
    if (k == 2)
    {
        const int K = 2;
        int op, low[K], hig[K], val;
        KDT2::Pnt tmp;
        while (m--)
        {
            cin >> op;
            if (op == 1)
            {
                for (int k = 0; k < K; ++k)
                {
                    cin >> tmp.p[k], tmp.p[k] ^= lst;
                }
                cin >> tmp.val, tmp.val ^= lst;
                kdt2.insert(kdt2.rt, tmp, 0);
            }
            else if (op == 2)
            {
                for (int k = 0; k < K; ++k)
                {
                    cin >> low[k], low[k] ^= lst;
                }
                for (int k = 0; k < K; ++k)
                {
                    cin >> hig[k], hig[k] ^= lst;
                }
                cin >> val, val ^= lst;
                kdt2.add(low, hig, val);
            }
            else
            {
                for (int k = 0; k < K; ++k)
                {
                    cin >> low[k], low[k] ^= lst;
                }
                for (int k = 0; k < K; ++k)
                {
                    cin >> hig[k], hig[k] ^= lst;
                }
                cout << (lst = kdt2.query(low, hig)) << '\n';
            }
        }
    }
    else
    {
        const int K = 3;
        int op, low[K], hig[K], val;
        KDT3::Pnt tmp;
        while (m--)
        {
            cin >> op;
            if (op == 1)
            {
                for (int k = 0; k < K; ++k)
                {
                    cin >> tmp.p[k], tmp.p[k] ^= lst;
                }
                cin >> tmp.val, tmp.val ^= lst;
                kdt3.insert(kdt3.rt, tmp, 0);
            }
            else if (op == 2)
            {
                for (int k = 0; k < K; ++k)
                {
                    cin >> low[k], low[k] ^= lst;
                }
                for (int k = 0; k < K; ++k)
                {
                    cin >> hig[k], hig[k] ^= lst;
                }
                cin >> val, val ^= lst;
                kdt3.add(low, hig, val);
            }
            else
            {
                for (int k = 0; k < K; ++k)
                {
                    cin >> low[k], low[k] ^= lst;
                }
                for (int k = 0; k < K; ++k)
                {
                    cin >> hig[k], hig[k] ^= lst;
                }
                cout << (lst = kdt3.query(low, hig)) << '\n';
            }
        }
    }

    return 0;
}
```
:::
