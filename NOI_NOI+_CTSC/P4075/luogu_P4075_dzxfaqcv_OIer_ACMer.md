~~我竟然是最优解！~~

------------
## 警钟敲烂：
作为一道黑题，它既有难处，也有水处，水是水在它可以直接套模板，然而，难是难在因为它的代码有那么亿点长！！！害得我调了三小时！！！

------------
## 大致思路：
根据题目标签我们已经可以知道这道题的一些皮毛，这道题主要考察了**点分治**和**字符串哈希**的知识，说实话，点分治完全可以~~照着模板抄~~按照书上的来做，然而，这道题，难就难在哈希的转换上。

首先，我们输入字符串，表示每个点标志着什么字符，以及树的点边关系，并用**链式前向星**储存起来（毕竟 $n \le 1 \times 10^6$ 也不是盖的），接着，我们用 $pre$ 数组和 $suf$ 数组预处理出之后输入的标准字符串 $s$ 的各个前缀与后缀的哈希值，因为题目要求最终的答案是多个 $s$ 串联起来的序列，所以现在预处理可以为将来做保障。还有，我们在预处理时**可以以** $m$ **长度为一段预处理**，**这样可以在极短的时间复杂度内处理大量的预处理操作**，至于怎么分块就求模嘛。

接着，我们执行调用模板对整棵树进行遍历，**目的是找出这棵树的重心，为之后的点分治做铺垫**，至于程序实现的细节我就不多说了~~毕竟能点进来这道题的大佬多半已经把点分治玩得很溜了~~。

之后，就是最重要的**寻找路径环节**了，我们可以用递归实现这一操作~~说实话有点像搜索~~。当然，在每次递归前我们都需要判断此时我们的路径序列的哈希值是否已经等于我们一开始预处理的 $pre$ 前缀预处理数组的值（或者等于 $suf$ 数组的后缀预处理值也可以）了，如果是的，就在 $num$ 数组中加一，并记录此时的深度，为之后的统计路径条数做好准备。之后的步骤作者不再细讲，无非就是往儿子节点遍历并记录哈希值嘛。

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
const int N = 2e5 + 5, INF = 1e9 + 7, MOD = 1e9 + 7;
const int base = 31;
int n, m, k, t, ans;
int head[N], to[N], nex[N], cnt;
struct node
{
    int to, next;
} edge[N << 1];
inline void add(int u, int v)
{
    edge[++cnt].to = v;
    edge[cnt].next = head[u];
    head[u] = cnt;
}
char a[N], s[N];
int pre[N], suf[N];
int PathCnt, siz[N], dep[N], maxnn, maxn, Root, Size;
int Sum[N][2], Num[N][2];
bool vis[N];
void getroot(int x, int fa) // 求树的重心
{
    siz[x] = 1;
    int maxn = 0;
    for (int i = head[x]; i; i = edge[i].next)
    {
        int y = edge[i].to;
        if (y == fa || vis[y])
        {
            continue;
        }
        getroot(y, x);
        siz[x] += siz[y];
        maxn = max(maxn, siz[y]);
    }
    maxn = max(maxn, Size - siz[x]);
    if (maxn < maxnn)
    {
        maxnn = maxn, Root = x;
    }
    return;
}
void getpath(int x, int Hash, int depth, int fa)
{
    Hash = (Hash * base + a[x] - 'A') % MOD;
    dep[x] = depth;
    if (Hash == pre[depth])
    {
        Num[(depth - 1) % m + 1][0]++, ans += Sum[m - (depth - 1) % m][1];
    }
    if (Hash == suf[depth])
    {
        Num[(depth - 1) % m + 1][1]++, ans += Sum[m - (depth - 1) % m][0];
    }
    for (int i = head[x]; i; i = edge[i].next)
    {
        int y = edge[i].to;
        if (vis[y] || y == fa)
        {
            continue;
        }
        getpath(y, Hash, depth + 1, x);
        dep[x] = max(dep[x], dep[y]);
    }
    return;
}
void dfs(int x)
{
    vis[x] = true;
    int len = 0;
    Sum[1][0] = Sum[1][1] = 1;
    for (int i = head[x]; i; i = edge[i].next)
    {
        int y = edge[i].to;
        if (vis[y])
        {
            continue;
        }
        getpath(y, a[x] - 'A', 2, x);
        int Maxdep = min(dep[y], m);
        len = max(len, Maxdep);
        for (int j = 1; j <= Maxdep; j++)
        {
            Sum[j][0] += Num[j][0], Sum[j][1] += Num[j][1], Num[j][0] = Num[j][1] = 0;
        }
    }
    for (int i = 1; i <= len; i++)
    {
        Sum[i][0] = Sum[i][1] = 0;
    }
    for (int i = head[x]; i; i = edge[i].next)
    {
        int y = edge[i].to;
        if (vis[y])
        {
            continue;
        }
        Size = maxnn = siz[y], Root = 0, getroot(y, x), dfs(Root);
    }
    vis[x] = false;
    return;
}
signed main()
{
    int t;
    t = read();
    while (t--)
    {
        memset(head, 0, sizeof(head));
        cnt = ans = 0;
        n = read();
        m = read();
        scanf("%s", a + 1); // 这地方输入字符串想要从 1 开始就要写scanf！！！
        for (int i = 1; i < n; i++)
        {
            int u, v;
            u = read();
            v = read();
            add(u, v), add(v, u);
        }
        scanf("%s", s + 1);
        int tmp = 1;
        for (int i = 1; i <= n; i++)
        {
            pre[i] = (pre[i - 1] + tmp * (s[(i - 1) % m + 1] - 'A') % MOD) % MOD;
            suf[i] = (suf[i - 1] + tmp * (s[m - (i - 1) % m] - 'A') % MOD) % MOD;
            tmp = tmp * base % MOD;
        }
        Root = 0;
        Size = maxnn = n;
        getroot(1, 0);
        dfs(Root);
        cout << ans << endl;
    }
    return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/121655297)
