## 2-SAT

暴力思路：

设 $i$ 表示当前点为 $1$，$i + n$ 表示当前点为 $0$。

题目中说**每条边至少有一个端点是关键点**，所以对于一条边 $(u,v)$ 可以确定以下的关系：

* 若 $u$ 为 $0$，则 $v$ 必定为 $1$，连边：$u + n \to v$。

* 若 $v$ 为 $0$，则 $u$ 必定为 $1$，连边：$v + n \to u$。

对于 $k$ 个部分，若其中一个点是 $1$，那么其他点必须是 $0$。

但是最坏情况下这个过程是 $O(n^2)$ 的，而且空间也会炸。

考虑优化一下建图过程：

设当前点集需要这样连边：

![](https://cdn.luogu.com.cn/upload/image_hosting/l1s21qyd.png)

再开 $2n$ 个点，按照以下的方式连边：

![](https://cdn.luogu.com.cn/upload/image_hosting/8aj1iw2r.png)

可以发现，每一个点对应的上面多了两个点，而且向其中一个连边后，对于向后的 $n$ 个点，会把后面的点都给与 $2$ 相连，对于向前的 $n$ 个点，会把前面的点使得 $2$ 能够到达。

就像下面这样，同样达到了一开始的图的效果。

![](https://cdn.luogu.com.cn/upload/image_hosting/hyzg5yrn.png)

也就是说，我们总共多加了 $2n$ 个点和 $4n$ 条边，就能让对于 $k$ 个部分的建边数降到了 $2n$，加上之前的对于边的 $2n$ 条边，总共对于点开 $4n$，边开 $8n$ 即可通过此题。

code：

```cpp

/*
 * @Author: Aisaka_Taiga
 * @Date: 2023-09-28 14:25:43
 * @LastEditTime: 2023-09-28 14:41:46
 * @LastEditors: Aisaka_Taiga
 * @FilePath: \Desktop\P6378.cpp
 * The heart is higher than the sky, and life is thinner than paper.
 */
#include <bits/stdc++.h>

#define int long long
#define N 4000100

using namespace std;

inline int read()
{
    int x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){if(c == '-') f = -1; c = getchar();}
    while(c <= '9' && c >= '0') x = (x << 1) + (x << 3) + (c ^ 48), c = getchar();
    return x * f;
}

int n, m, k, cnt, head[N], dfn[N], low[N], stk[N], top, sd[N], vis[N], scc, tim, a[N], ff;
struct node{int u, v, next;}e[N << 1];

inline void add(int u, int v){e[++ cnt] = (node){u, v, head[u]}; head[u] = cnt;}

inline void tarjan(int u)
{
    dfn[u] = low[u] = ++ tim;
    stk[++ top] = u;
    vis[u] = 1;
    for(int i = head[u]; i; i = e[i].next)
    {
        int v = e[i].v;
        if(!dfn[v]) tarjan(v), low[u] = min(low[u], low[v]);
        else if(vis[v]) low[u] = min(low[u], dfn[v]);
    }
    if(dfn[u] == low[u])
    {
        int y; scc ++;
        while(1)
        {
            y = stk[top --];
            sd[y] = scc;
            vis[y] = 0;
            if(u == y) break;
        }
    }
    return ;
}

signed main()
{
    n = read(); m = read(); k = read();
    for(int i = 1; i <= m; i ++)
    {//i+n是0,i是1
        int u = read(), v = read();
        add(u + n, v);
        add(v + n, u);
    }
    for(int i = 1; i <= k; i ++)
    {
        int up = read(), cc = 0;
        for(int j = 1; j <= up; j ++) a[j] = read();
        for(int j = 1; j <= up; j ++)
        {
            add(a[j] + 3 * n, a[j] + n);
            add(a[j] + 2 * n, a[j] + n);
            if(j != 1) add(a[j] + 3 * n, a[j - 1] + 3 * n);
            if(j != up) add(a[j] + 2 * n, a[j + 1] + 2 * n);
        }
        for(int j = 1; j <= up; j ++)
        {
            if(j != 1) add(a[j], a[j - 1] + 3 * n);
            if(j != up) add(a[j], a[j + 1] + 2 * n);
        }
    }
    for(int i = 1; i <= 2 * n; i ++)
        if(!dfn[i]) tarjan(i);
    for(int i = 1; i <= n; i ++)
        if(sd[i] == sd[i + n]) ff = 1;
    if(ff) cout << "NIE" << endl;
    else cout << "TAK" << endl;
    return 0;
}
```
