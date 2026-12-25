~~这题咋这么难？~~

------------
注意：本人由于实力有限，部分思路参考[大佬博客](https://blog.csdn.net/zsyzClb/article/details/113934267?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522169260102116800213044521%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=169260102116800213044521&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduend~default-1-113934267-null-null.142^v93^insert_down28v1&utm_term=P5489%20EntropyIncreaser%20%E4%B8%8E%20%E5%8A%A8%E6%80%81%E5%9B%BE&spm=1018.2226.3001.4187)。

------------
## 大致思路：
本题要求我们实现**连接两点之间的无向边以及求两个点之间的割点与桥的数量**（我甚至连割点与割桥的代码都不是很熟练）。

既然标签上写着 LCT，那么就用我才学的 LCT 来实现吧。

首先，我们先来输入一开始的图的各个点以及各个边的信息（但是个空图，后面才是重要的）。同时，我们还要初始化一下 LCT 树上每个点以及边的边权，边权一开始全是 $1$，点权全是 $0$，不用动。接着，我们输入各个操作，紧接着就是 LCT 输大展拳脚的环节了！

对于割边，先是要以点代边，根据前面预处理的结果，边权为 $1$，点权为 $0$。**我们发现在一个环上的边全部都不是割边**（因为你**无论割了那条边也会成一条链**，也可以**互相到达**），所以如果添加的边的两个端点已经联通，我们就把路径上的全部点权值设置为 $0$。

对于割点，我们**动态维护圆方树**（不知道圆方树是啥的可以参看[圆方树简介](https://oi-wiki.org/graph/block-forest/)），如果加一条边就会形成和环，**那么就把环完全断掉**，把环上的每一个点（方点和圆点）**全部连在一个新的方点上**。可以发现**原来环上的任意两个点之间的距离都是** $2$，所以能够保证时间复杂度。查询就输出圆点个数就可以了。

最终，我们在不断进行操作将 LCT 模板函数进行调用（至于函数怎么写我就不讲了，因为太模板了）得到最终结果，并判断是否能够找到换或者链，如果 $\operatorname{findroot}$ 函数返回值与 $x$ 不相符（因为没有走回来 $x$ 点，我是用 LCT 树递上的下传实现的，最终要向上返回结果，同时**在途中更新** LCT **树上各个节点的子问题答案**），就说明没有可以割的点或者边，否则直接输出答案。

------------
## 代码如下：

```c++
#include <bits/stdc++.h>
using namespace std;
inline int read()
{
    register int x = 0, f = 1;
    char ch = getchar();
    while (ch < '0' || ch > '9')
    {
        if (ch == '-')
        {
            f = -1;
        }
        ch = getchar();
    }
    while (ch >= '0' && ch <= '9')
    {
        x = x * 10 + ch - '0';
        ch = getchar();
    }
    return x * f;
}
const int mxn = 4e5 + 10;
int tot1, tot2, num, sta[mxn], n, q, lastans;
struct LCT
{
    int d[mxn], fa[mxn], dat[mxn], ch[mxn][2];
    bool rv[mxn], circle[mxn];
#define lc ch[x][0]
#define rc ch[x][1]
#define ls(x) ch[x][0]
#define rs(x) ch[x][1] // 懒人操作
    bool check(int x)
    {
        return ls(fa[x]) == x || rs(fa[x]) == x;
    }
    void crv(int x)
    {
        if (!x)
        {
            return;
        }
        swap(lc, rc);
        rv[x] ^= 1;
    }
    void clear(int x)
    {
        if (!x)
        {
            return;
        }
        d[x] = dat[x] = 0;
        circle[x] = 1;
    }
    void pushdown(int x)
    {
        if (rv[x])
        {
            crv(lc), crv(rc), rv[x] = 0;
        }
        if (circle[x])
        {
            clear(lc), clear(rc), circle[x] = 0;
        }
    }
    void update(int x)
    {
        dat[x] = dat[lc] + dat[rc] + d[x];
    }
    void rotate(int x)
    {
        int y = fa[x], z = fa[y], w = rs(y) == x;
        if (check(y))
        {
            ch[z][rs(z) == y] = x;
        }
        fa[x] = z;
        fa[ch[y][w] = ch[x][1 - w]] = y;
        ch[x][1 - w] = y, fa[y] = x;
        update(y);
    }
    void splay(int p)
    {
        int x = p, tp = 0;
        sta[++tp] = x;
        while (check(x))
        {
            sta[++tp] = x = fa[x];
        }
        while (tp)
        {
            pushdown(sta[tp--]);
        }
        x = p;
        while (check(x))
        {
            int y = fa[x], z = fa[y];
            if (check(y))
            {
                (rs(z) == y) ^ (rs(y) == x) ? rotate(x) : rotate(y);
            }
            rotate(x);
        }
        update(x);
    }
    void access(int x)
    {
        for (int y = 0; x; x = fa[y = x])
        {
            splay(x), rs(x) = y, update(x);
        }
    }
    void makeroot(int x)
    {
        access(x), splay(x), crv(x);
    }
    int findroot(int x)
    {
        while (lc)
        {
            pushdown(x), x = lc;
        }
        return x;
    }
    void dfs(int x)
    {
        sta[++num] = x;
        if (lc)
        {
            dfs(lc);
            fa[lc] = 0, lc = 0;
        }
        if (rc)
        {
            dfs(rc);
            fa[rc] = 0, rc = 0;
        }
    }
    void solve(int x, int y)
    {
        makeroot(x), access(y), splay(y);
        if (findroot(y) != x)
        {
            cout << -1 << endl;
        }
        else
        {
            lastans = (dat[ls(y)] + d[y]);
            cout << lastans << endl; // 机智压行
        }
    }
} t1, t2; // 第一次玩用结构体存储一大堆函数~~
int main()
{
    n = read();
    q = read();
    tot1 = tot2 = n;
    for (int i = 1; i <= q; i++)
    {
        t1.d[n + i] = t1.dat[n + i] = 1;
    }
    for (int i = 1; i <= n; i++)
    {
        t2.d[i] = t2.dat[i] = 1;
    }
    while (q--)
    {
        int op, x, y;
        op = read();
        x = read();
        y = read();
        x ^= lastans;
        y ^= lastans;
        if (op == 1)
        {
            t1.makeroot(x);
            t1.access(y);
            t1.splay(y);
            if (t1.findroot(y) != x)
            {
                t1.fa[x] = ++tot1;
                t1.fa[tot1] = y;
            }
            else
            {
                t1.clear(t1.ch[y][0]);
                t1.update(y);
            }
            t2.makeroot(x);
            t2.access(y);
            t2.splay(y);
            if (t2.findroot(y) != x)
            {
                t2.fa[x] = ++tot2;
                t2.fa[tot2] = y;
            }
            else
            {
                num = 0;
                t2.dfs(y);
                tot2++;
                for (int i = 1; i <= num; i++)
                {
                    t2.fa[sta[i]] = tot2;
                }
            }
        }
        else if (op == 2)
        {
            t1.solve(x, y);
        }
        else
        {
            t2.solve(x, y);
        }
    }
    return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/122074511)
