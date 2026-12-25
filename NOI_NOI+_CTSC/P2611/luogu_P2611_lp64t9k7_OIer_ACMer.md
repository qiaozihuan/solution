~~当小蓝的好朋友真是命苦啊！~~

------------
## 警钟敲烂：
这道题除了涉及到了很基本的 splay 树知识，由于是统计有多少个区块有个资源点，所以也要用到扫描线的知识。

------------
## 大致思路：
首先，我们先输入每个资源点的坐标，接着，我们对这些坐标排序，因为我们要建立一颗 splay 树，**要根据一定的优先级顺序才能够构建**，所以根据 $x$ 坐标（或者 $y$ 坐标也行），之后，我们根据这种优先级将 $t$ 数组，也就是平衡树节点数组经行预处理，为后面的统计以及扫面线处理做准备。

接着，我们用一个循环遍历 $x$ 坐标（因为我们是以它来排序的）。然后，之后具体的函数操作如下：

1. 枚举下边界，考虑上面可行的范围，发现对于左右边界 $[l,r]$，可行的上边界是 $x \le \max{a_i}$，其中 $i$ 要满足 $i \ge l$ 且 $i \le r$，这也就是一个 $a_i$ 可以支配的范围是直到它左右边第一个比它大的区域，如果弄出 $a_i$ 的笛卡尔树来可以很快实现。

2. 要**支持动态插入的笛卡尔树**（这个东西显然不存在），转念一想，好像 treap 就是一个支持插入的笛卡尔树？然而，时间复杂度无法保满足题目要求。再一想，其实也可以，因为 treap 本来就是**随机** $data$ 数组（也就是记录资源点个数的数组）**值来做笛卡尔树的**，这里保证了数据随机，所以时间复杂度是 $O(n\log{c})$。

------------
## 代码如下：

```c++
#include <bits/stdc++.h>
using namespace std;
#define int long long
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
const int N = 1e5 + 10;
struct node
{
    int x, y;
} a[N];
int r, c, n, t[N][2], siz[N], w[N], data[N], v[N], ans;
void pushup(int x)
{
    siz[x] = siz[t[x][0]] + siz[t[x][1]] + 1;
    w[x] = data[x] * (siz[t[x][0]] + 1) * (siz[t[x][1]] + 1);
    v[x] = w[x] + v[t[x][0]] + v[t[x][1]];
    return;
}
void zig(int &x) // 左旋
{
    int y = t[x][0];
    t[x][0] = t[y][1];
    t[y][1] = x;
    x = y;
    pushup(t[x][1]);
    pushup(x);
    return;
}
void zag(int &x) // 右旋
{
    int y = t[x][1];
    t[x][1] = t[y][0];
    t[y][0] = x;
    x = y;
    pushup(t[x][0]);
    pushup(x);
    return;
}
void change(int &x, int pos, int val)
{
    if (x == pos)
    {
        data[x] = val;
        pushup(x);
        return;
    }
    if (pos < x)
    {
        change(t[x][0], pos, val);
        if (data[t[x][0]] > data[x])
        {
            zig(x);
        }
    }
    else
    {
        change(t[x][1], pos, val);
        if (data[t[x][1]] > data[x])
        {
            zag(x);
        }
    }
    pushup(x);
    return;
}
bool cmp(node x, node y)
{
    return x.x < y.x;
}
signed main()
{
    r = read();
    c = read();
    n = read();
    for (int i = 1; i <= n; i++)
    {
        a[i].x = read();
        a[i].y = read();
    }
    for (int i = 1; i < c; i++)
    {
        t[i][1] = i + 1, siz[i] = c - i + 1;
    }
    sort(a + 1, a + 1 + n, cmp);
    int p = 1, rt = 1;
    siz[c] = 1;
    for (int i = 1; i <= r; i++)
    {
        while (p <= n && a[p].x <= i)
        {
            change(rt, a[p].y, a[p].x);
            p++;
        }
        ans += v[rt];
    }
    cout << ans;
    return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/121936926)
