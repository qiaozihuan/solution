单调栈斜率优化。

贪心不会，那就 DP 一下。

## 基本 DP 式

$\begin{aligned}
f_{x}
&=w_{x}+\max_{i 是 x 的祖先}v_{x}\times (dep_{x}-dep_{i})+f_i\\
&=w_{x}+v_{x}\times dep_{x}+\max_{i 是 x 的祖先}-dep_{i}\times v_{x}+f_i
\end{aligned}$

咳咳，这是从另一篇题解哪里拷过来的，因为写的太好的，所以~~抄袭~~借鉴一下，这不重要，重要的是怎么维护。

这个式子就是枚举当前点走到哪个祖先然后换人。

先不管 max，移项，得到一个一次函数转移式，非常明显的斜率优化。

类似于 $y=k \times x+b$，其中 $y$ 是 $f_i$，$k$ 是 $v_x$，$x$ 是 $dep_i$，$b$ 是 $f_x-w_x-v_x\times dep_x$。

要求截距最小，所以维护下凸包，加入的点横坐标单增，询问无单调性，对于普通问题大概就是一个二分找点单 log 复杂度。

这里的维护方式选择用单调栈，效率不错，500ms 左右。

## 单调栈维护

如果是一般的序列问题，单调队列维护即可，如果是树，也可以想到用栈维护到祖先的一条路径。

但问题在于这里要维护凸包，就要用单调栈，那就是均摊复杂度，那回溯时的复杂度就会爆炸（70pts）。

所以我们不能真的做单调栈，但这个栈又必须得单调，不然转移个嘚。

因为要回溯，所以这个栈大概率还是要保留到根的所有点。

那单调性怎么办？没逝，虽然栈不单调，但我们可以告诉转移方程，这个栈是单调的！放心转移！~~啪！~~

~~单调栈本质上就是一个单调的栈~~，也就是栈里某个结点，它下面的结点就是它前面第一个比它大/小的结点，这很像一个指针，所以我们维护的栈并不单调，但我们同时维护一个指针，指向前面第一个比他大/小的结点，那我们从栈顶开始沿指针走的话，路径就是单调栈了。

所以我们以此来维护这个栈，维护 $pre_i$ 表示栈中第$i$个结点，它指向前面的哪个结点，$nxt_i$ 表示**当前**谁指向 $i$，虽然有多个，但我们只要**当前**单调栈中指向它的那个，$g_{i,j}$ 表示 $i$ 在单调栈中向栈底走 $2^j$ 步走到谁，注意这几个数组的下标和值都是指当前在栈中的位置，这三个数组都要在 dfs 中实时维护。

最后转移式用倍增跳一跳找到转移点，再维护下单调栈也就是那几个数组就行了，然后回溯时除了弹栈，别忘了把修改过的 $nxt$ 数组改回来，因为他要的是**当前**单调栈谁指向它。

```cpp
#include <iostream>
#include <cstring>
#include <algorithm>

#define int long long

using namespace std;

const int N = 100010, M = N << 1;

int n;
int w[N], v[N];
int h[N], e[M], ew[M], ne[M], idx;
int dep[N], q[N], f[N];
int g[N][17], pre[N], nxt[N];
int stk[N], top;

int read()
{
    char c;
    while (c = getchar(), c < '0' || c > '9');
    int t = c - '0';
    while (c = getchar(), c >= '0' && c <= '9')
        t = (t << 3) + (t << 1) + c - '0';
    return t;
}

void add(int a, int b, int c)
{
    e[idx] = b, ew[idx] = c, ne[idx] = h[a], h[a] = idx ++ ;
}

void dfs(int u, int p)
{
    if (u != 1)
    {
        int pos = top;
        for (int k = 16; k >= 0; k -- )
        {
            int t = g[pos][k];
            if (!t) continue;
            if ((double)(f[stk[nxt[t]]] - f[stk[t]]) > (double)v[u] * (dep[stk[nxt[t]]] - dep[stk[t]]))
                pos = g[pos][k];
        }
        f[u] = w[u] + f[stk[pos]] + (dep[u] - dep[stk[pos]]) * v[u];
    }
    
    int pos = top;
    for (int k = 16; k >= 0; k -- )
    {
        int t = g[pos][k];
        if (!t) continue;
        if ((double)(f[u] - f[stk[nxt[t]]]) * (dep[stk[nxt[t]]] - dep[stk[t]])
            < (double)(f[stk[nxt[t]]] - f[stk[t]]) * (dep[u] - dep[stk[nxt[t]]])) pos = t;
    }
    
    stk[ ++ top] = u, pre[top] = g[top][0] = pos;
    int t = nxt[pos]; nxt[pos] = top;
    for (int k = 1; k <= 16; k ++ )
        g[top][k] = g[g[top][k - 1]][k - 1];
    
    for (int i = h[u]; ~i; i = ne[i])
    {
        int ver = e[i];
        if (ver == p) continue;
        dep[ver] = dep[u] + ew[i];
        dfs(ver, u);
    }
    nxt[pos] = t, top -- ;
}

signed main()
{
    n = read();
    memset(h, -1, sizeof h);
    for (int i = 1; i < n; i ++ )
    {
        int a = read(), b = read(), c = read();
        add(a, b, c), add(b, a, c);
    }
    for (int i = 2; i <= n; i ++ )
        w[i] = read(), v[i] = read();
    
    dfs(1, 0);
    
    for (int i = 2; i <= n; i ++ )
        printf("%lld ", f[i]);
    
    return 0;
}

```
