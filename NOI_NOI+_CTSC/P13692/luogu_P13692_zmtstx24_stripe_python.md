模拟赛 T3，由于 [T2](https://www.luogu.com.cn/article/vccs0whb) 不会于是 all in 这个题，但是这个题全场最高分 20pts，怎么回事呢。

首先写一个暴力 DP，记 $f_{i,x}$ 为处理完第 $i$ 个位置后，当前收集箱中有 $x$ 单位草时的最小代价。讨论一下转移：

- 一次处理完成：对于 $x \le c-v_i$，转移 $f_{i-1,x}+a_i \to f_{i,x+v_i}$；
- 多次处理完成：对于 $x>c-v_i$，此时需要处理 $w=v_i+x$ 单位，次数为 $k=\lfloor \frac{w-1}{c} \rfloor+1$，转移 $f_{i-1,x}+a_i k+b(k-1) \to f_{i,(w-1) \bmod c+1}$；
- 清空收集箱：$f_{i,x}+b \to f_{i,0}$。

答案即 $f_{n,0}$。初值为 $f_{0,0} \gets 0$，剩余位置设为 $\infty$。复杂度 $O(nc)$，可以获得 [25pts](https://www.luogu.com.cn/record/272451629)。

考虑优化这个 DP。首先需要缩减状态数，观察一下转移，有效状态只能继承上一轮主动清空，或者这一轮主动清空，第 $i$ 轮转移只会有 $i+1$ 个有效位置。

接下来观察转移。我们发现第一条转移本质是第二条的特殊情形，故只需关注 $f_{i-1,x}+a_i k+b(k-1) \to f_{i,(w-1) \bmod c+1}$。进一步，我们发现本质不同的 $k$ 其实只有 $2$ 种。

记 $p=\lfloor \frac{v_i-1}{c} \rfloor,q=v_i \bmod c$，则下标偏移和 $k$ 的取值只有两类：

- 若 $x \le c-q$，则转移后 $x\to x+q$，代价增加 $a_i(p+1)+b_ip$；
- 若 $x>c-q$，转移后 $x \to x+q-c$，代价增加 $a_i(p+2)+b_i(p+1)$。

左侧原本的范围为 $[1,c-q]$，转移后的范围为 $[q+1,c]$；右侧原本的范围为 $(c-q,c]$，转移后的范围为 $[1,q]$。

可以用 FHQ-Treap 维护二元组 $(x,f_{x})$。以 $x$ 为关键字将树 $T$ 分裂为 $T_1,T_2$，然后将两棵树打上加标记，再将 $T_2,T_1$ 反向合并作为 $T$。

一点细节是单独处理 $f_{i,x}+b \to f_{i,0}$ 的转移。我们维护一下全局的 $f_{\min}$，然后用一个变量来记录当前的 $f_{i,0}$。下一轮转移时，将 $f_{i-1,0}$ 的后继插入 treap 中。

总复杂度 $O(n \log n)$。线段树优化也是可行的，但要维护下标偏移量，细节更多，所以推荐平衡树写法。

```cpp line-numbers
const i64 inf = 2e18;
struct node {
    u32 pri;
    node *l, *r;
    i64 x, f, fmin, xtag, ftag;
    node(i64 _x, i64 _f) 
    : pri(rand32()), l(nullptr), r(nullptr), x(_x), f(_f), fmin(_f), xtag(0), ftag(0) {}
    node* pushup() {
        return fmin = min({f, l ? l->fmin : inf, r ? r->fmin : inf}), this;
    }
    void apply(i64 xt, i64 ft) {x += xt, f += ft, fmin += ft, xtag += xt, ftag += ft;}
    void pushdown() {
        if (!xtag && !ftag) return;
        if (l) l->apply(xtag, ftag);
        if (r) r->apply(xtag, ftag);
        xtag = ftag = 0; 
    }
}; 
node* merge(node* u, node* v) {
    if (!u || !v) return u ? u : v;
    u->pushdown(), v->pushdown();
    return (u->pri < v->pri) ? (u->r = merge(u->r, v), u->pushup()) 
    : (v->l = merge(u, v->l), v->pushup());
}
void split(node* u, int k, node*& x, node*& y) {
    if (!u) return x = y = nullptr, void();
    u->pushdown();
    if (u->x <= k) x = u, split(u->r, k, u->r, y), x->pushup();
    else y = u, split(u->l, k, x, u->l), y->pushup();
}
i64 mow(int n, int c, int b, vector<int> &a, vector<int> &v) {
    node *rt = nullptr;
    i64 f0 = 0;
    for (int i = 0; i < n; i++) {
        i64 p = (v[i] - 1) / c, q = v[i] % c;
        if (q == 0) q = c;
        if (rt) {
            node *x, *y; split(rt, c - q, x, y);
            if (x) x->apply(q, a[i] * (p + 1) + b * p);
            if (y) y->apply(q - c, a[i] * (p + 2) + b * (p + 1));
            rt = merge(y, x); 
        } 
        node *x, *y; split(rt, q, x, y);
        rt = merge(merge(x, new node(q, f0 + a[i] * (p + 1) + b * p)), y);
        f0 = rt->fmin + b;
    }
    return f0;
}
```
