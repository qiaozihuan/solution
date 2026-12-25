求最小割。

我们把题目中的信息提取出来，得到下面的关系：

同意拍照的人给的钱 $-$ 给下属的钱 $=$ 最后赚到的钱。

那么我们建一个超级原点表示给 $m$ 个人钱的人，他向这 $m$ 个人连边，流量为每一个人一开始输入的值 $v_{i}$。

我们建一个超级汇点表示这次给下属的钱的总和，所以从 $n$ 个下属中向超级汇点连边，流量为最后一行的对应的值 $w_{i}$。

我们对于 $m$ 个人，向每一个需要合影的下属连边，流量为 $+\infty$。

我们最后在上面的图跑出来的最大流，假设我们一开始 $m$ 个人都给钱了，最后点分为两类，一类是真正给了钱的人，还有一类就是没给钱导致我们变相亏钱的人和我们给钱的同事。

所以我们可以看到，后面那一类是让我们亏钱的，我们应该尽量让他小！

所以我们转化为了求最小割。

$m$ 个人向 $n$ 个下属连边的流量为 $+\infty$ 是为了防止后面求最小割被考虑到。

最后答案就是一开始我们假设都给钱的 $m$ 个人的总和，减去我们亏的钱的总和，也就是求出来的最小割。

```cpp
/*
 * @Author: Aisaka_Taiga
 * @Date: 2023-08-30 21:35:33
 * @LastEditTime: 2023-08-30 21:42:33
 * @LastEditors: Aisaka_Taiga
 * @FilePath: \Desktop\P3410.cpp
 * 心比天高，命比纸薄。
 */
#include <bits/stdc++.h>

#define INF 0x7fffffff
#define int long long
#define N 1000100

using namespace std;

inline int read(){int x=0,f=1;char ch=getchar();while(!isdigit(ch)){f=ch!='-';ch=getchar();}while(isdigit(ch)){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}return f?x:-x;}

int n, m, head[N], dis[N], ans, cnt = 1, s, t, sum;
struct node{int v, next, w;}e[N];

inline void add(int u, int v, int w){e[++ cnt] = (node){v, head[u], w}; head[u] = cnt;}

inline int bfs()
{
    memset(dis, 0, sizeof dis);
    dis[s] = 1;
    queue<int> q;
    q.push(s);
    while(!q.empty())
    {
        int u = q.front(); q.pop();
        for(int i = head[u]; i; i = e[i].next)
        {
            int v = e[i].v;
            if(!dis[v] && e[i].w)
                dis[v] = dis[u] + 1, q.push(v);
        }
    }
    return dis[t];
}

inline int dfs(int u, int in)
{
    if(u == t) return in;
    int out = 0;
    for(int i = head[u]; i; i = e[i].next)
    {
        int v = e[i].v;
        if(dis[v] == dis[u] + 1 && e[i].w)
        {
            int res = dfs(v, min(in, e[i].w));
            e[i].w -= res;
            e[i ^ 1].w += res;
            in -= res;
            out += res;
            if(!in) break;
        }
    }
    if(!in) dis[u] = 0;
    return out;
}

signed main()
{
    m = read(), n = read();
    s = n + m + 1, t = s + 1;
    for(int i = 1; i <= m; i ++)
    {
        int x = read();
        sum += x;
        add(s, i, x);
        add(i, s, 0);
        while(1)
        {
            x = read();
            if(x == 0) break;
            add(i, m + x, INF);
            add(m + x, i, 0);
        }
    }
    for(int i = 1; i <= n; i ++)
    {
        int x = read();
        add(m + i, t, x);
        add(t, m + i, 0);
    }
    while(bfs()) ans += dfs(s, 1e18);
    ans = sum - ans;
    cout << ans << endl;
    return 0;
}
```
