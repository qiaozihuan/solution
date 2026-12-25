设想 $w$ 个人分别从 $w$ 个起点开始从上往下走，当遇到一根横杆 $(y,x_1,x_2)$ 时，$x_1,x_2$ 两个人会交换位置。于是阿弥陀签截出的任何一个高度区间（但宽度保持原状），均可视作一个排列 $p$，表示如果 $(1,\cdots,w)$ 这些人从上往下走，最后他们的分布会变成 $(p_1,\cdots,p_w)$。如果从 $i\rightarrow p_i$ 连边，由已知结论，就会得到一张只由若干个置换环组成的有向图。

那如何将“删除一条横杆”与这张图联系起来呢？置换环的个数是该图的一个重要的量，猜测：只要 $\exist 1\le i\le w\land p_i\ne i$，即排列不等于 $(1,\cdots,w)$，必然可以通过删去一条横杆的操作使置换环个数 $+1$。

:::info[证明]{open}
因为该排列不是 $(1,\cdots,w)$，所以必存在一个大小 $\ge2$ 的置换环。这样的环中一定 $\exist i<j,p_i>p_j$，可以用反证法证明，若不然，则 $p$ 单调递增，那么一个点从环上 $u$ 开始不断执行 $u\leftarrow p_u$，会无限制地变大，矛盾。

而初始状态是 $\forall i<j,p_i<p_j$，每次只允许交换相邻的 $(u,u+1)$。那要想通过交换操作从无逆序对的初态变为有逆序对的末态，必涉及直接交换 $(i,j)$ 的这一步操作。将其删去即可使环数量 $+1$。
:::

有了这个结论，设当前置换环的个数为 $x$，每次删除操作均可以使其 $+1$，而要求的末态是每个点都回到自己，即 $p=(1,\cdots,w)$，此时置换环的个数为 $w$（所有节点均向自己连边，形成 $w$ 个自环），答案即为 $w-x$。至此，问题转为：动态维护某个高度上 $p_i,p_j$ 的交换，并求出全局的置换环个数。

乍一看很不好做，但题目 $w\le20$ 的逆天数据范围使我们可以强行上线段树大力维护。具体地，对高度开线段树，每个节点直接存储当前这个高度的排列。考虑 `push_up` 函数，一个人 $i$ 先经过左儿子走到 $\mathrm{ls}p_i$，再经过右儿子进一步走到 $\mathrm{rs}p_{\mathrm{ls}p_i}$，这就是两个排列的复合方式。添加或移除操作即为交换 $y$ 高度上的 $p_{x_1},p_{x_2}$，答案为线段树根节点（代表整个阿弥陀签）的置换环个数，可以暴力统计。

时间复杂度 $O(w(q+h)\log h)$，常数稍大，但 1s 也绰绰有余了，不知道时限开 4s 是何意味。

:::success[代码]
[提交记录](https://www.luogu.com.cn/record/297656187)，最大点 181 ms。

```cpp
#include <bits/stdc++.h>
#define x1 BAOLINGCSPJ2024x1
#define rep1(i,a,b) for (int i = a;i <= b;i++)
using namespace std;
const int N = 2e5 + 10;
int w,h,q,y,x1,x2;
struct perm
{
    int a[21];
    perm()
    {
        rep1(i,1,20)
            a[i] = i;
    }
};
//计算排列的置换环个数
int calc(const perm& p)
{
    int ans = 0;
    bool vis[21];
    memset(vis,0,sizeof vis);
    rep1(i,1,w)
        if (!vis[i])
        {
            ans++;
            int u = i;
            vis[u] = true;
            u = p.a[u];
            while (!vis[u])
            {
                vis[u] = true;
                u = p.a[u];
            }
        }
    return ans;
}
#define ls (p << 1)
#define rs (p << 1 | 1)
#define mid ((l + r) >> 1)
struct segtree
{
    perm t[N << 2];
    void push_up(int p)
    {
        rep1(i,1,20)
            t[p].a[i] = t[rs].a[t[ls].a[i]];
    }
    void modify(int p,int l,int r,int y,int x1,int x2)
    {
        if (l == r)
        {
            swap(t[p].a[x1],t[p].a[x2]);
            return;
        }
        if (y <= mid)
            modify(ls,l,mid,y,x1,x2);
        else
            modify(rs,mid + 1,r,y,x1,x2);
        push_up(p);
    }
} tr;
signed main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin >> w >> h >> q;
    while (q--)
    {
        cin >> y >> x1 >> x2;
        tr.modify(1,1,h,y,x1,x2);
        cout << w - calc(tr.t[1]) << '\n';
    }
}
```
:::
