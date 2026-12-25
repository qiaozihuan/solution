# 洛谷 P10045 [CCPC 2023 北京市赛] 线段树 题解

前言

突然看到这道题升蓝了，发现可以交题解，于是记录一下我之前非常详细的推导过程。（当时这道题也是弄了半天才搞懂）

## 为什么普通线段树做不了？

首先，我们面对的问题是：区间加偶数，查询区间乘积。

如果普通线段树维护乘积，当区间整体加 $d$ 时，新的乘积变成：

$$
(a_1 + d)(a_2 + d)\dots(a_n + d)
$$

展开后，它等于“原乘积”加上一大堆乱七八糟的交叉项。我们无法用几个简单的四则运算去刻画这样的一个修改操作。

然而，展开更不现实，因为这将是一个超级繁琐的式子。因此，我们必须通过其他方式存下展开式的“全部面貌”。

## 题目有什么性质？

注意到 $x$ 为偶数，模数是 $2^{20}$。

翻译一下：$x \equiv 0 \pmod 2$，也就是 $x^{20} \equiv 0 \pmod{2^{20}}$。

这也就意味着，在展开 $(a_1 + d)(a_2 + d)\dots(a_n + d)$ 的时候，只要有至少 $20$ 个括号选择了 $x$，这一项就直接等于 $0$，对答案毫无贡献。

换句话说，$\forall k \in \mathbb{R}, x \ge 20$，都有 $k d^x \equiv 0 \pmod{2^{20}}$。

所以，我们只用关心 $d$ 的次数小于等于 $19$ 的情况。

## 现在，就可以用线段树了。

对于 $f(t) = (a_1 + t)(a_2 + t)\dots(a_m + t)$，我们记 $p_k$ 就是展开式中 $t^k$ 的系数。

即 $f(t) = p_0 + p_1 t + p_2 t^2 + \dots + p_m t^m$。

特别地，$p_0$ 就是当 $t=0$ 时的值，即区间当前的乘积！这正是我们查询的目标。


## 初始化叶子、如何合并

当区间只有一个数 $a$ 时，多项式就是 $(a + t)$。（这里 $t$ 实际上就是 tag）

此时，常数项 $p_0 = a$，一次项 $p_1 = 1$。其他 $p_k = 0$。

接下来是合并。对于左儿子表示的区间 $(a_l + t)\dots(a_r + t)$ 和右儿子 $(a'_l + t)\dots(a'_r + t)$，左边 $i$ 个括号里面选 $t$，右边 $(k-i)$ 个括号里面选 $t$，总共选了 $k$ 个 $t$，即此时 $t$ 的次数为 $k$。

然而，左边选 $i$ 个 $t$，系数是左儿子的 $p_i$；右边选 $(k-i)$ 个 $t$，系数是右儿子的 $p_{k-i}$。

所以合并就是卷积：（若用 $\text{tree}[x]$ 表示 $x$ 这个节点）

$$
\text{tree}[x].p[k] = \sum_{i=0}^{k} \text{tree}[\text{ls}(x)].p[i] \times \text{tree}[\text{rs}(x)].p[k-i]
$$

---

## 区间加如何打懒标记

当一个区间整体加上 $d$ 时，每个括号从 $(a_i + t)$ 变成了 $(a_i + (d + t))$。不难发现，这是可以使用懒标记的。

还记得 $f(t) = p_0 + p_1 t + p_2 t^2 + \dots + p_m t^m$ 吗？现在，变成了：

$$
f(t+d) = p_0 + p_1(t+d) + p_2(t+d)^2 + \dots + p_m(t+d)^m
$$

由二项式定理得：

$$
(t+d)^j = \sum_{i=0}^{j} C_j^i t^i d^{j-i}
$$

替换，有

$$
f(t+d) = p_0 + p_1 \sum_{i=0}^{1} C_1^i t^i d^{1-i} + p_2 \sum_{i=0}^{2} C_2^i t^i d^{2-i} + \dots + p_m \sum_{i=0}^{m} C_m^i t^i d^{m-i}
$$

于是得到新的系数：

$$
\text{new}p_k = \sum_{j=k}^{19} p_j \times C_j^k \times d^{j-k}
$$

怎么来的？下面展示了详细的运算过程。

### 推式子

因为 $f(t+d) = p_0 + p_1(t+d) + p_2(t+d)^2 + \dots + p_m(t+d)^m$ 且 $(t+d)^j = \sum_{i=0}^{j} C_j^i t^i d^{j-i}$。

所以，

$$
\begin{aligned}
f(t+d) &= \sum_{j=0}^{m} p_j (t+d)^j = \sum_{j=0}^{m} p_j \left( \sum_{i=0}^{j} C_j^i t^i d^{j-i} \right) = \sum_{j=0}^{m} \sum_{i=0}^{j} p_j C_j^i t^i d^{j-i} \\
&= \sum_{j=0}^{m} \sum_{i=0}^{m} [i \le j] p_j C_j^i t^i d^{j-i} = \sum_{i=0}^{m} \sum_{j=i}^{m} p_j C_j^i t^i d^{j-i} \\
&= \sum_{i=0}^{m} t^i \left( \sum_{j=i}^{m} p_j C_j^i d^{j-i} \right)
\end{aligned}
$$

上式中，$C_j^i$ 为组合数，$[p]$ 表示当 $p$ 为真时取值为 $1$，否则为 $0$。

根据定义，$\text{new}p_i$ 为 $f(t+d)$ 中 $t^i$ 的系数。对比上式，可知：

$$
\text{new}p_i = \sum_{j=i}^{m=19} p_j \times C_j^i \times d^{j-i}
$$

## 查询

查询时，我们把涉及的节点合并（`push_up` 已经在递归中做了），最终拿到代表查询区间的节点，直接输出 `tree[p].p[0]` 就是区间乘积。

## 其余一些注意的点

* 计算 $d$ 的幂时，不要用快速幂，直接预处理。因为计算次数很多，预处理快很多。
* 不要在函数内建立 `vector<int> vec;`，在百万次调用中频繁申请堆内存导致 TLE，改用数组。
* 时间复杂度 $O(20^2 q \cdot \log_2 n)$，$n, q$ 同阶，$10^5$ 级别（具体来说是 $2 \times 10^5$）。

## 代码实现

```cpp
#include <bits/stdc++.h>
#define ls(x) (x * 2)
#define rs(x) (x * 2 + 1)
#define ll long long
#define mod(x) ((x) & ((1 << 20) - 1))

using namespace std;

const int N = 2e5 + 5,M = 20 + 5;
int C[M][M];
ll a[N];

struct node{
    ll p[M];
    ll tag;
} tree[4 * N];

void get_C()
{
    C[0][0] = C[1][0] = C[1][1] = 1;
    for(int i = 2; i <= 20; i++)
    {
        C[i][0] = C[i][i] = 1;
        for(int j = 1; j < i; j++)
            C[i][j] = C[i - 1][j] + C[i - 1][j - 1];
    }
}

void push_up(int p)
{
    memset(tree[p].p,0,sizeof tree[p].p);
    for(int k = 0; k < 20; k++)
    {
        ll sum = 0;
        for(int i = 0; i <= k; i++)
            sum += tree[ls(p)].p[i] * tree[rs(p)].p[k - i];
        tree[p].p[k] = mod(sum);
    }
}

void build(int p,int pl,int pr)
{
    tree[p].tag = 0;
    if(pl == pr)
    {
        memset(tree[p].p,0,sizeof tree[p].p);
        tree[p].p[0] = mod(a[pl]);
        tree[p].p[1] = 1;
        return ;
    }
    int mid = (pl + pr) / 2;
    build(ls(p),pl,mid);
    build(rs(p),mid + 1,pr);
    push_up(p);
}

inline void compute(int p,ll d)
{
    ll powd[M],tmp[M];
    powd[0] = 1;
    for(int i = 1; i <= 19; i++) powd[i] = mod(powd[i - 1] * d);
    for(int i = 0; i <= 19; i++)
    {
        ll res = 0;
        for(int j = i; j <= 19; j++)
            res = mod(res + mod(mod(tree[p].p[j] * C[j][i]) * powd[j - i]));
        tmp[i] = res;
    }
    for(int i = 0; i <= 19; i++) tree[p].p[i] = tmp[i];
}

inline void add_tag(int p,ll d)
{
    tree[p].tag += d;
    compute(p,d);
}

inline void push_down(int p)
{
    if(tree[p].tag)
    {
        ll d = tree[p].tag;
        add_tag(ls(p),d);
        add_tag(rs(p),d);
        tree[p].tag = 0;
    }
}

void update(int p,int pl,int pr,int L,int R,ll d)
{
    if(L <= pl && pr <= R)
    {
        add_tag(p,d);
        return ;
    }
    int mid = (pl + pr) / 2;
    push_down(p);
    if(L <= mid) update(ls(p),pl,mid,L,R,d);
    if(R > mid) update(rs(p),mid + 1,pr,L,R,d);
    push_up(p);
}

ll query(int p,int pl,int pr,int L,int R)
{
    if(L <= pl && pr <= R)
        return tree[p].p[0];
    push_down(p);
    int mid = (pl + pr) / 2;
    ll res = 1;
    if(L <= mid) res = mod(res * query(ls(p),pl,mid,L,R));
    if(R > mid) res = mod(res * query(rs(p),mid + 1,pr,L,R));
    return res;
}

int main()
{
    ios::sync_with_stdio(false);
    cin.tie(NULL);
    cout.tie(NULL);

    get_C();
    int n,q;
    cin >> n >> q;
    for(int i = 1; i <= n; i++) cin >> a[i];
    build(1,1,n);
    while(q--)
    {
        int opt,l,r;
        cin >> opt >> l >> r;
        if(opt == 1)
        {
            ll x;
            cin >> x;
            update(1,1,n,l,r,x);
        }
        else cout << query(1,1,n,l,r) << "\n";
    }
    return 0;
}
```

最后，感谢管理员大大的审核！
