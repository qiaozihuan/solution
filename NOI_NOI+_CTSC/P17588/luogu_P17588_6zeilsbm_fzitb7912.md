## 分析

对于每个 $i$，记 $x_{(i,+1)},x_{(i,-1)}$ 分别表示 $x_i,-x_i$。

限制 $x_{(d,a)}+x_{(e,b)}\le c$ 可以写成：

1. $x_{(d,a)}\le x_{(e,-b)}+c$。
2. $x_{(e,b)}\le x_{(d,-a)}+c$。

这是差分约束的形式。跑最短路得到一组解，记这组解为 $y$。

发现 $y$ 实际上是有问题的，因为它并没有保证 $y_{(i,+1)}+y_{(i,-1)}=0$。

将两个不等式相加，有：
$$
y_{(d,a)}+y_{(e,b)}\le y_{(d,-a)}+y_{(e,-b)}+2c\\
\frac{y_{(d,a)}+y_{(e,b)}-y_{(d,-a)}-y_{(e,-b)}}{2}\le c\\
$$
目标是：
$$
x_{(d,a)} +x_{e,b} \le -x_{(d,a)}-x_{(e,b)} +2c\\
x_{(d,a)} + x_{(e,b)} \le c
$$
发现此时只需要让 $x_i = \frac{y_{(i,+1)}-y_{(i,-1)}}{2}$ 就行了。

但 $y_{(i,+1)}-y_{(i,-1)}$ 不一定是偶数。

设 $x_i = \frac{y_{(i,+1)}-y_{(i,-1)}}{2} + \delta_i$。因为 $\frac{X}{2}$ 在 $X$ 是偶数时一定是整数，在 $X$ 是奇数时一定可以写成 $Y+0.5$。对于一个限制 $x_{(d,a)} + x_{(e,b)} \le c$，其调整值接受范围为 $S =c -\frac{y_{(d,a)}+y_{(e,b)}-y_{(d,-a)}-y_{(e,-b)}}{2}\ge 0$，且 $S \in \{0,1,2,\dots\}\cup \{0.5,1.5,2.5\dots\}$。所以直接取 $\delta_i \in \{-0.5,0,0.5\}$ 即可。

先把偶数的解确定了。对于 $i$，拆成两个状态 $(i,+),(i,-)$，分别表示 $x_i =\frac{y_{(i,+1)}-y_{(i,-1)}}{2} +0.5,x_i=\frac{y_{(i,+1)}-y_{(i,-1)}}{2}-0.5$。建立 2-SAT 模型。

有如下限制：

1. 对于 $i$ 自己。$(i,+),(i,-)$ 中只能选择一个。
2. 对于一个限制 $x_{(d,a)} + x_{(e,b)} \le c$。记 $S =2c -(y_{(d,a)}+y_{(e,b)}-y_{(d,-a)}-y_{(e,-b)})$，分情况讨论：
   1. $S\ge 2$。此时怎么选都可行。
   2. $S = 1$。此时不能同时选 $(d,+),(e,+)$。
   3. $S = 0$。此时不能同时选 $(d,+),(e,+)$。同时如果 $d$ 的值确定且 $e$ 的值没确定，不能选 $(e,+)$；如果 $e$ 的值确定且 $d$ 的值没确定，不能选 $(d,+)$。

特殊说明一下，这里 $(d,+)$ 是乘上 $a$ 之后 $\delta_d = 0.5$ 的那个状态，而不是开始定义的那个。

然后跑 2-SAT 即可。时间复杂度 $O(nm)$。


## 代码

```cpp
#define id(x, y) ((y) * n + (x))

const int N = 5005;
int n, m;
struct node{
    int a, b, c, d, e;
} p[N];

vector<pii> e0[N << 1];
int dis[N << 1], vs[N << 1], in[N << 1];
il bool spfa(){
    queue<int> q;
    U(i, 1, n * 2) dis[i] = 0, vs[i] = 1, q.push(i);
    while(!q.empty()){
        int u = q.front(); q.pop();
        vs[u] = 0, ++in[u];
        if(in[u] > 2 * n) return false;
        for(auto [v, w]: e0[u]){
            if(dis[v] > dis[u] + w){
                dis[v] = dis[u] + w;
                if(!vs[v]){
                    vs[v] = 1;
                    q.push(v);
                }
            }
        }
    }
    return true;
}

vector<int> e1[N << 1];
int x[N << 1], y[N << 1];
int dfn[N << 1], low[N << 1], cnt;
int st[N << 1], vis[N << 1], top;
int col[N << 1], Col;
il void tj(int u){
    dfn[u] = low[u] = ++cnt;
    st[++top] = u, vis[u] = 1;
    for(auto v: e1[u]){
        if(!dfn[v]){
            tj(v);
            low[u] = min(low[u], low[v]);
        }
        else if(vis[v]){
            low[u] = min(low[u], dfn[v]);
        }
    }
    if(low[u] == dfn[u]){
        ++ Col;
        while(1){
            int x = st[top]; --top;
            vis[x] = 0, col[x] = Col;
            if(x == u) break;
        }
    }
    return ;
}

il void solve(){
    n = rd, m = rd;
    U(i, 1, m) p[i] = {rd, rd, rd, rd, rd};
    U(i, 1, m){
        auto [a, b, c, d, e] = p[i];
        a = (a == 1 ? 1 : 0);
        b = (b == 1 ? 1 : 0);
        e0[id(e, b ^ 1)].push_back({id(d, a), c});
        e0[id(d, a ^ 1)].push_back({id(e, b), c});
    }
    if(!spfa()) return puts("No"), void(0);
    U(i, 1, n) y[i] = dis[id(i, 1)] - dis[id(i, 0)];
    U(i, 1, m){
        auto [a, b, c, d, e] = p[i];
        int S = 2 * c - y[d] * a - y[e] * b;
        a = (a == 1 ? 0 : 1);
        b = (b == 1 ? 0 : 1);
        if(S >= 2) ;
        if(S == 1){
            if((y[d] & 1) && (y[e] & 1)){
                e1[id(d, 1 ^ a)].push_back(id(e, 0 ^ b));
                e1[id(e, 1 ^ b)].push_back(id(d, 0 ^ a));
            }
        }
        if(S == 0){
            if((y[d] & 1) && (y[e] & 1)){
                e1[id(d, 1 ^ a)].push_back(id(e, 0 ^ b));
                e1[id(e, 1 ^ b)].push_back(id(d, 0 ^ a));
            }           
            if((y[d] & 1) && !(y[e] & 1)){
                e1[id(d, 1 ^ a)].push_back(id(d, 0 ^ a));
            }
            if((y[e] & 1) && !(y[d] & 1)){
                e1[id(e, 1 ^ b)].push_back(id(e, 0 ^ b));
            }
        }
    }
    U(i, 1, 2 * n) if(!dfn[i]) tj(i);
    U(i, 1, n) if(col[id(i, 0)] == col[id(i, 1)] && (y[i] & 1)) return puts("No"), void(0);
    U(i, 1, n){
        if(y[i] % 2 == 0) cout << y[i] / 2 << " ";
        else cout << (y[i] + (col[id(i, 0)] < col[id(i, 1)] ? -1 : 1)) / 2 << " ";
    }
	return ;
}
```
