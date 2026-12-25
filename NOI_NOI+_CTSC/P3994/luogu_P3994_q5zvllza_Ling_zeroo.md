设 $s_i$ 表示节点 $i$ 到根的距离。有朴素 dp：

$$dp_i=\min\{dp_j+p_i(s_i-s_j)+q_i\}$$

整理得到：

$$dp_j=p_i\times s_j+dp_i-p_is_i-q_i$$

显然可以斜率优化，这在其他题解中已经详细介绍了，这里主要说明一种不同于其它题解的维护队列的方式。

考虑一个类似于 dsu on tree 的东西。先遍历轻子树，此时轻子树的决策点只当前队列中考虑，轻儿子不作为决策点插入；再遍历重子树，把重儿子作为决策点插入当前队列中；再遍历轻儿子，对于每个轻儿子新开一个队列维护。

这样做对于每个节点可以考虑到所有可能的决策点，正确性显然。由 dsu on tree 的时间复杂度分析，该做法的时间复杂度为 $O(n\log n)$，可以通过本题。

核心代码参考：

```cpp
ll f[maxn]; int q[maxn];

db slope(int i, int j){
    return 1.0 * (f[i] - f[j]) / (s[i] - s[j]);
}

void dfs2(int u, int h, int t){
    while(h < t && slope(q[h], q[h + 1]) < a[u]) ++h;
    if(h <= t) f[u] = min(f[u], f[q[h]] + a[u] * (s[u] - s[q[h]]) + b[u]);
    for(auto v : G[u]) dfs2(v, h, t);
}

void dfs1(int u, int h, int t){

    while(h < t && slope(q[h], q[h + 1]) < a[u]) ++h;
    if(h <= t) f[u] = min(f[u], f[q[h]] + a[u] * (s[u] - s[q[h]]) + b[u]);
    while(h < t && slope(q[t], q[t - 1]) >= slope(q[t], u)) --t;
    q[++t] = u;
    
    for(auto v : G[u]){
        if(v == son[u]) continue;
        dfs2(v, h, t);
    }
    if(son[u]) dfs1(son[u], h, t);
    for(auto v : G[u]){
        if(v == son[u]) continue;
        dfs1(v, t + 1, t);
    }
}
```
