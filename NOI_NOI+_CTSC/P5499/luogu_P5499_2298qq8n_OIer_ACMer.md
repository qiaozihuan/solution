~~呜呜呜，我再也不想写树剖了！~~

------------
这道题由于乘法部分本人实在不会想，部分题解参考[大佬思路](https://www.luogu.com.cn/blog/wind-whisper/solution-p5499)。

------------
## 大致思路：
这道题本身就是个树剖加上快速幂，本人今天就来试着做了一下这道题~~尽管乘法部分是找大佬学的~~，但这并不影响我今天“愉悦”的心情~~说白了就是学不学都一样菜~~。

首先，让我们观察题目，题目要我们满足三种操作：

1. 改变某一叶节点的数值。

2. 改变某一非叶节点的符号为加号或者乘号。

3. 查询某一节点所在重链所有节点权值相加与相乘的值。

同时，我们根据之前所学过的知识，可以知道：**这道题是一道在树上做操作的线段树的模板题**！俗称，树链剖分。之后，我么就要考虑怎么用树链剖分实现这些操作。

我们先用 dfs 深度优先搜索找出这棵树上的**重儿子**，也就是各个重链的链头，并将以 $x$ 为父亲节点的重儿子储存在数组 $beson_i$ 里面，同时，我们要注意一个地方：**若出现子树大小相同的情况，请选择编号较小的子节点作为重儿子**。这个条件很隐晦，稍微不注意可能就直接大红大紫~~就像我一样~~。

接着，我们就根据得到的重儿子数组进行维护各个重链的和与乘积，由于题目的难点主要是更改加号和乘号，所以我们着重看符号的修改，同时数的修改也是必不可少的。

首先，我们假设：我们在 $x$ 节点的数被更新了，首先受影响的是他自己，其次就是这个点所在重链的和与乘积，所以我们要维护链上的和与乘积。而对于链顶节点的父亲节点 $u$ 来说，$x$ 节点**是属于一条重链的**，所以由于 $x$ 节点权值被修改，所以连带着 $u$ 的点权也需要进行修改，然后由于 $u$ 点权修改，**连带着又要重复上面的修改，直接递归直到根节点即可**。

然后，我们来处理第二种操作：修改符号。由于符号修改会影响到整个除重链以外的节点的乘积或和的结果，所以我发直接记录点权的变化~~除非你硬是不怕 TLE 猛冲我可不管~~。因此，为了解决上述情况，我们可以**同时维护两种符号下各个点的乘积与和，要修改时一起修改**，至于修改操作和前面并无他样，但是要注意点权更改的值不一样了。

------------
## 警钟敲烂：
注意注意！！！在做第二种操作时，点权修改涉及到乘号的修改是会爆 int 的！不开 long long 见祖宗！！！

------------
## 代码如下：

```c++
#include <bits/stdc++.h>
#define int long long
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
const int mod = 99991;
int qp(int n, int m)
{
    int ans = 1;
    while (m)
    {
        if (m & 1)
        {
            ans *= (n % mod);
            ans %= mod;
        }
        n *= (n % mod);
        n %= mod;
        m >>= 1;
    }
    return ans % mod;
}
const int N = 1e6 + 6;
const int M = 1e6 + 6;
int n, m, k;
int head[N], cnt;
struct node
{
    int to, next;
} edge[N];
// vector<int> edge[N];
void add(int u, int v)
{
    edge[++cnt].to = v;
    edge[cnt].next = head[u];
    head[u] = cnt;
} 
int chengji[N], sum[N], cur[N], ori[N];
int headcheng[N], headsum[N], ni[N];
int top[N], fa[N], siz[N], beson[N];
int a[N];
void findbeson(int x, int fath)
{
    fa[x] = fath;
    siz[x] = 1;
    for (int i = head[x]; i; i = edge[i].next)
    {
        int y = edge[i].to;
        if (y == fath)
        {
            continue;
        }
        findbeson(y, x);
        siz[x] += siz[y];
        if (siz[y] > siz[beson[x]] || (siz[y] == siz[beson[x]] && y < beson[x])) // 判断重儿子，同时满足题目要求的“如果两个儿子子树节点数相同则编号小的为重儿子”。
        {
            beson[x] = y;
        }
    }
    return;
}
bool lazy[N];
void dfs(int x, int topp)
{
    // cout << "beson[" << x << "]=" << beson[x] << endl;
    top[x] = topp;
    // cout << "top[" << x << "]=" << top[x] << endl;
    chengji[x] = 1;
    if (x == top[x])
    {
        headcheng[x] = 1;
    }
    if (beson[x])
    {
        dfs(beson[x], topp);
    }
    for (int i = head[x]; i; i = edge[i].next)
    {
        int y = edge[i].to;
        if (y == beson[x])
        {
            continue;
        }
        dfs(y, y);
    }
    if (/*edge[x].empty()*/!head[x])
    {
        // cout << "重置\n";
        cur[x] = a[x], lazy[x] = 1;
    }
    else
    {
        cur[x] = a[x] ? chengji[x] : sum[x];
    }
    if (!lazy[x])
    {
        return;
    }
    if (top[x] > 1)
    {
        chengji[fa[top[x]]] = chengji[fa[top[x]]] * cur[x] % mod;
        sum[fa[top[x]]] = (sum[fa[top[x]]] + cur[x]) % mod;
        lazy[fa[top[x]]] = 1;
    }
    headcheng[top[x]] = headcheng[top[x]] * cur[x] % mod;
    headsum[top[x]] = (headsum[top[x]] + cur[x]) % mod;
    return;
}
void updata(int x)
{
    if (!lazy[x])
    {
        return;
    }
    ori[x] = cur[x];
    if (/*/*edge[x].empty()*/!head[x])
    {
        // cout << "重置\n";
        cur[x] = a[x];
    }
    else
    {
        cur[x] = a[x] ? chengji[x] : sum[x];
    }
    headcheng[top[x]] = headcheng[top[x]] * ni[ori[x]] % mod;
    headsum[top[x]] = (headsum[top[x]] + mod - ori[x]) % mod;
    headcheng[top[x]] = headcheng[top[x]] * cur[x] % mod;
    // cout << "headcheng[" << "top[" << x << "]]=" << headcheng[top[x]] << ' ' << "cur[" << x << "]=" << cur[x] << endl;
    headsum[top[x]] = (headsum[top[x]] + cur[x]) % mod;
    if (top[x] > 1)
    {
        chengji[fa[top[x]]] = chengji[fa[top[x]]] * ni[ori[x]] % mod;
        sum[fa[top[x]]] = (sum[fa[top[x]]] + mod - ori[x]) % mod;
        chengji[fa[top[x]]] = chengji[fa[top[x]]] * cur[x] % mod;
        sum[fa[top[x]]] = (sum[fa[top[x]]] + cur[x]) % mod;
        updata(fa[top[x]]);
    }
}

signed main()
{
    for (int i = 1; i < mod; i++)
    {
        ni[i] = qp(i, mod - 2);
    }
    n = read();
    m = read();
    for (int i = 2; i <= n; i++)
    {
        int aa = read();
        // edge[aa].push_back(i);
        add(aa, i);
    }
    for (int i = 1; i <= n; i++)
    {
        a[i] = read();
    }
    findbeson(1, 0);
    dfs(1, 1);
    for (int i = 1; i <= m; i++)
    {
        int op = read(), x = read();
        if (op == 1)
        {
            int w = read();
            a[x] = w;
            updata(x);
        }
        else if (op == 2)
        {
            a[x] ^= 1;
            updata(x);
        }
        else
        {
            cout << headsum[top[x]] << ' ' << headcheng[top[x]] << endl;
        }
    }
    return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/121719366)
