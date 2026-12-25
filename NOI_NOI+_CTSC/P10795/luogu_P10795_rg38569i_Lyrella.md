# 题解

我们考虑一个点 $x$ 成为 $f(i,j)$ 的贡献，容易想到按 $t_x$ 从大到小排序加入树中，这样我们只需要在每次加入一个点的时候考虑其贡献。首先因为是每次加点所以并查集维护连通块，其次因为每次加点后我们统计的是合法路径的数量，而满足合法只对两个 $v_i$ 各有一个限制，并且是在不同子树中。于是你就再用一个权值线段树维护每个连通块的 $v_i$，然后每次做一个线段树合并即可。

# 代码

```cpp
signed main(){
    n = rd(); for(int i = 1; i <= n; ++i)a[i] = rd(), ff[i] = id[i] = i;
    for(int i = 1; i <= n; ++i)m = max(m, b[i] = rd());
    sort(id + 1, id + 1 + n, [](int x, int y){return a[x] > a[y];});
    for(int i = 1, u, v; i < n; ++i)u = rd(), v = rd(), add(u, v), add(v, u);
    for(int x = 1; x <= n; ++x){
        int u = id[x]; mdf(rt[u], 1, m, b[u]); ans += u;
        for(int i = hd[u], v; i; i = e[i].nxt)if(a[v = fd(e[i].to)] > a[u]){
            ans += 1ll * u * qry(rt[u], 1, m, 1, b[u]) * qry(rt[v], 1, m, b[u], m);
            ans += 1ll * u * qry(rt[v], 1, m, 1, b[u]) * qry(rt[u], 1, m, b[u], m);
            ff[v] = u; rt[u] = mrg(rt[u], rt[v], 1, m);
        }
    }
    return wt(ans), 0;
}
```
