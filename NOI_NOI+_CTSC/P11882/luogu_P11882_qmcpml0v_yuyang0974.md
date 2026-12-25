## 零、题外话

看到了一种新奇的写题解方式，我也要写！

我们采用折叠框来引导思考过程，当然你也可以选择速通版。

:::info[我是提示]{open}
这里会给予一些思路上的提示。
:::
:::success[我是答案]{open}
这是对于提示的答案。
:::
:::error[我是误区]{open}
这是一般会陷入的误区提示或思考。
:::

## 壹、迷茫

:::::info[打开迷茫]

一、想一想怎么处理众数。

:::info[提示]
题目还说要求的是**绝对众数**，这个性质可以怎么用？
:::
::::success[答案]
我们采用摩尔投票法。

:::info[如果你不知道摩尔投票法]
这很重要！因为这是解这道题的一个重要的 trick！

例题：[**P2397 yyy loves Maths VI (mode) / 摩尔投票**](https://www.luogu.com.cn/problem/P2397)。

进阶训练：[**P3765 总统选举**](https://www.luogu.com.cn/problem/P3765)

首先，显然，在任何数组中，出现次数大于该数组长度一半的值只能有一个（这个真的是显然！）。

那么，我们考虑依次加入不同的值。我们记录一个实时的值 $v$ 与其数量 $x$。

- 如果加入的 $v' \ne v$，我们就让 $x$ 减一。
- 如果加入的 $v' = v$，我们就让 $x$ 加一。
- 如果此时 $x < 0$，我们就让 $x \Rightarrow -x$，并且 $v \Rightarrow v'$，也就是改变当前的值。

如果预先保证了存在**绝对众数**，那么这个值就是众数；否则仅仅是**可能**为众数。

具体证明与方法请移步[**模板题的题解区**](https://www.luogu.com.cn/problem/solution/P2397)。
:::
::::

二、如何处理矩形更新。

:::info[提示一]
题目没有强制在线，选择树套树暴力更新不是一个好方法，想一想有什么离线的好做法。
:::

:::info[提示二]
整体二分的思想好像可以借鉴一下。
:::

:::success[答案]
我们可以分治处理矩形贡献。
:::

:::::

## 贰、探索

::::::info[打开探索]

一、如何分治。

:::info[提示]
想如何分治，是不是得先想办法如何划分成两个等价子问题。
:::

:::success[答案]
考虑对“列”这一维度分治。我们划一条直线，分成两个区域，具体如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/9zxzssea.png)

- 对于类型 $1$，我们递归到上半部分处理，这是一个等价的子问题。
- 对于类型 $2$，我们递归到下半部分处理，这是一个等价的子问题。
- 对于类型 $3$，我们把它拆成上、下两部分，并在当前层处理。
:::

二、分治后如何处理。

:::info[提示一]
上、下两部分完全对称，我们可以仅考虑上面部分怎么做。
:::

:::info[提示二]
摩尔投票法不可差分，只支持合并。画画图，结合上半部分矩形的形状看看如何解决。
:::

:::::success[答案]
我们可以直接从上往下扫描线，然后用线段树维护。

![](https://cdn.luogu.com.cn/upload/image_hosting/0jidsa3z.png)

考虑到这些矩形都被同一条线切割，所以它们都在同一时刻取消贡献。所以我直接清空整个数据结构即可，避免了解决“支持差分”这一难题。

每扫到一行，我们直接暴力 pushdown，让叶节点继承答案即可。

::::error[时间爆炸一]
你怎么直接清空！

:::info[提示]
结合数据范围，好好想想，到底可不可行。
:::

:::success[答案]
$n \le 10^3$，而我们只在分治的分界线处清空，这个分界线只有 $n$ 条，所以清空这部分时间复杂度正确。
:::

::::

::::error[时间爆炸二]
你每一个分治结构都跑扫描线，但是这个分支结构和线段树的结构一样，也就是说，你得进行 $n$ 次扫描线，然后每一次都要扫 $n$ 行，每一行还要 $O(n)$ 暴力 pushdown，这不会炸吗？！

:::info[提示]
我们想想是否一些部分可以一起处理，以节省时间复杂度。
:::

:::success[答案]
我们将同层的分治矩形一起处理（深度相同）。

由于是同层的矩形，那么它们仅与自己的分界线有交，类似这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/rs70ctbg.png)

因为一旦与其他的分界线有交，那么必然和它父问题的分界线有交，那她应该在父问题那里被处理。实则不然，所以不会与其他的分界线有交，这个得证。

那么既然没交，我们只需要依旧按照从上往下扫描线的方法做即可。每次碰到分界线，我们就暴力清空；每次走过一行，我们就暴力 pushdown 即可。

由于分界线的数目没变，所以暴力清空的时间复杂度不变；而我们通过同层并行处理，降低了暴力 pushdown 的复杂度。

:::

::::

:::::

::::::

## 叁、接近

::::info[打开接近]

处理完后，如何检验是否是绝对众数。

:::info[提示一]
我们不妨先假设这个众数是绝对众数，然后通过这个来维护东西检验。
:::

:::info[提示二]
我们可以考虑求这个众数的出现次数。
:::

:::success[答案]
我们对每种颜色再进行一次扫描线。

具体地，我们把同种颜色的询问和相同颜色的点放在一起做扫描线，然后就可以计算每个点的相应颜色数量了。

既然求出了众数的出现次数，那么我们可以在维护摩尔投票的时候额外维护一个总个数，让众数出现次数与这个数比较一下，即可得出答案。
:::

::::

## 肆、胜利

我们完全胜利，时间复杂度 $O(n^2\log{n} + q\log{n})$，完全能接受。

:::success[AC 代码（仅含主体部分）]
```cpp
constexpr int maxn = 1e3 + 5;
constexpr int maxq = 5e5 + 5;
constexpr int maxlog = 10 + 3;
typedef long long ll;

struct qry {
    int x1, x2, y1, y2, col, val;
    qry(int _x1 = 0, int _x2 = 0, int _y1 = 0, int _y2 = 0, int _col = 0, int _val = 0) :
        x1(_x1), x2(_x2), y1(_y1), y2(_y2), col(_col), val(_val) {}
    void In() {
        read(x1, y1, x2, y2, col, val);
    }
} question[maxq];
vector<qry> ques[maxn << 2];

struct h_face { // half_face
    int op; // 0 -> h_face, 1 -> deadline
    int i, l, r;
    int col, tim;
    h_face(int _op = 0, int _i = 0, int _l = 0, int _r = 0, int _col = 0, int _tim = 0) :
        op(_op), i(_i), l(_l), r(_r), col(_col), tim(_tim) {}
};
vector<h_face> up_to_down[maxlog], down_to_up[maxlog];

int maxdep;
int uid_tot;
void Solve(int uid, int dep, int U, int D) {
    if(ques[uid].empty()) return;
    if(dep > maxdep) maxdep = dep;
    int Count = 0;
    if(U ^ D) {
        int mid = (U + D) >> 1;
        int lc = ++ uid_tot, rc = ++ uid_tot;
        for(qry it : ques[uid]) {
            if(it.x2 <= mid) ques[lc].push_back( it );
            else if(it.x1 > mid) ques[rc].push_back( it );
            else {
                Count |= 1;
                up_to_down[dep].push_back( h_face( 0, it.x1, it.y1, it.y2, it.col, it.val ) );
                down_to_up[dep].push_back( h_face( 0, it.x2, it.y1, it.y2, it.col, it.val ) );
            }
        }
        if(Count) {
            up_to_down[dep].push_back( h_face( 1, mid ) );
            down_to_up[dep].push_back( h_face( 1, mid + 1 ) );
        }
        Solve(lc, dep + 1, U, mid);
        Solve(rc, dep + 1, mid + 1, D);
    }
    else {
        for(qry it : ques[uid]) {
            Count |= 1;
            up_to_down[dep].push_back( h_face( 0, U, it.y1, it.y2, it.col, it.val ) );
        }
        if(Count)
            up_to_down[dep].push_back( h_face( 1, U ) );
    }
}

struct node {
    int col;
    ll tim, sum;
    node(int _col = 0, ll _tim = 0, ll _sum = 0) : col(_col), tim(_tim), sum(_sum) {}
    friend node operator + (node e1, node e2) {
        if(e1.col ^ e2.col) {
            if(e1.tim < e2.tim) return node(e2.col, e2.tim - e1.tim, e1.sum + e2.sum);
            else return node(e1.col, e1.tim - e2.tim, e1.sum + e2.sum);
        }
        else return node(e1.col, e1.tim + e2.tim, e1.sum + e2.sum);
    }
};
node ans[maxn][maxn];

int offset, topset;
node zkw_tree[maxn << 1];
#define lc rt << 1
#define rc rt << 1 | 1
#define tree zkw_tree
void build_zkw() {offset = n - 1; topset = offset + n;}
void update(int l, int r, node val) {
    l += offset, r += offset + 1;
    while(l < r) {
        if(l & 1) tree[l] = tree[l] + val, l ++;
        if(r & 1) -- r, tree[r] = tree[r] + val;
        l >>= 1;
        r >>= 1;
    }
}
void all_clear() {for(int i = topset; i; i --) tree[i] = node();}
void all_down(int i) {
    for(int rt = 1; rt < n; rt ++) tree[lc] = tree[lc] + tree[rt], tree[rc] = tree[rc] + tree[rt], tree[rt] = node();
    for(int rt = n, j = 1; j <= n; j ++, rt ++) ans[i][j] = ans[i][j] + tree[rt];
}
#undef lc
#undef rc
#undef tree

struct f_face { // full_face
    int op; // 0 -> f_face, 1 -> point query
    int i, l, r, tim;
    f_face(int _op = 0, int _i = 0, int _l = 0, int _r = 0, int _tim = 0) :
        op(_op), i(_i), l(_l), r(_r), tim(_tim) {}
};
vector<f_face> full_face[maxq];

ll arr_tree[maxn];
#define lowbit(x) (x & (-x))
#define tree arr_tree
void add(int x, ll v) {
    while(x <= n)
        arr_tree[x] += v, x += lowbit(x);
}
void motify(int l, int r, ll v) {add(l, v); if(r ^ n) add(r + 1, -v);}
ll ask(int x) {
    ll ans = 0;
    while(x)
        ans += arr_tree[x], x ^= lowbit(x);
    return ans;
}
#undef lowbit
#undef tree

ll truth[maxn][maxn];

int main() {
    read(n, q);

    // get all the h_face
    for(int i = 1; i <= q; i ++) question[i].In(), ques[1].push_back(question[i]);
    uid_tot = 0;
    Solve(++ uid_tot, 1, 1, n);
    for(int i = 1; i <= maxdep; i ++) {
        sort(up_to_down[i].begin(), up_to_down[i].end(),
            [](h_face e1, h_face e2) {return e1.i ^ e2.i ? e1.i < e2.i : e1.op < e2.op;} );
        sort(down_to_up[i].begin(), down_to_up[i].end(),
            [](h_face e1, h_face e2) {return e1.i ^ e2.i ? e1.i > e2.i : e1.op < e2.op;} );
    }

    // Solve all the answer
    build_zkw();
    for(int dep = 1, it, len; dep <= maxdep; dep ++) {
        // do up to down
        len = up_to_down[dep].size(), it = 0;
        for(int i = 1; i <= n && it < len; i ++) {
            while(it < len && up_to_down[dep][it].i == i && !up_to_down[dep][it].op)
                update(up_to_down[dep][it].l, up_to_down[dep][it].r, node( up_to_down[dep][it].col, up_to_down[dep][it].tim, up_to_down[dep][it].tim )), it ++;
            all_down(i);
            if(it < len && up_to_down[dep][it].i == i && up_to_down[dep][it].op) all_clear(), it ++;
        }
        // do down to up
        len = down_to_up[dep].size(), it = 0;
        for(int i = n; i && it < len; i --) {
            while(it < len && down_to_up[dep][it].i == i && !down_to_up[dep][it].op)
                update(down_to_up[dep][it].l, down_to_up[dep][it].r, node( down_to_up[dep][it].col, down_to_up[dep][it].tim, down_to_up[dep][it].tim )), it ++;
            all_down(i);
            if(it < len && down_to_up[dep][it].i == i && down_to_up[dep][it].op) all_clear(), it ++;
        }
    }

    // check the answer
    for(int i = 1; i <= q; i ++) {
        full_face[question[i].col].push_back( f_face( 0, question[i].x1, question[i].y1, question[i].y2, question[i].val ) );
        full_face[question[i].col].push_back( f_face( 0, question[i].x2 + 1, question[i].y1, question[i].y2, -question[i].val ) );
    }
    for(int i = 1; i <= n; i ++) for(int j = 1; j <= n; j ++) if(ans[i][j].col) full_face[ans[i][j].col].push_back( f_face( 1, i, j ) );
    for(int col = 1; col <= q; col ++) {
        if(full_face[col].empty()) continue;
        sort(full_face[col].begin(), full_face[col].end(),
            [](f_face e1, f_face e2) {return e1.i ^ e2.i ? e1.i < e2.i : e1.op < e2.op;} );
        for(f_face it : full_face[col]) {
            if(!it.op) motify(it.l, it.r, it.tim);
            else truth[it.i][it.l] = ask(it.l);
        }
    }

    // output the answer
    for(int i = 1; i <= n; i ++) {
        for(int j = 1; j <= n; j ++) {
            if(ans[i][j].col && ((truth[i][j] << 1) > ans[i][j].sum)) printf("%d", ans[i][j].col);
            else printf("-1");
            putchar(j ^ n ? ' ' : '\n');
        }
    }
    return 0;
}
```
:::
