这次的权重不是和而是 $\max$ 了，考虑怎么做。

首先这类问题是点分治的容斥题型，一般 $\le R$ 这种限制都是。

我们可以想到 $ans = \operatorname{solve}(centroid ,R) - \operatorname{solve}(centroid ,L - 1)$，但是我们考虑如果求 $\max$ 时会发现两者放在一起也可以，复杂度不变，代码量几乎没差别，而且跑两次点分治的常数更大，不如一次做掉。

考虑到消去 $\max$ 怎么做，我们想到 CSP-J2025 T4，于是把记录下来的信息按照 $w$ 从小到大排序，现在对于每个 $i$，我们默认选 $[1 ,i - 1]$ 的一条路径和 $i$ 这条路径来计算答案，此时 $\max = \max\{w_j ,w_i\} = w_i$（$1\le j < i$）。

现在就转化为了求此时边数在 $[L ,R]$ 的答案，要满足 $L\le k + edges_i \le R$，即 $L - edges_i \le k \le R - edges_i$，BIT 维护即可。

注意清空，BIT 向右偏移 $1$ 和左端点不能为负数。

---

:::success[实现]{open}

不做解释，但是代码类似 <https://www.luogu.com.cn/article/8cck4hbj>，可以看里面的代码，就 calc 和 dfs 不一样。

```cpp
inline void get_centroid(int u ,int fath ,int sum){
    sz[u] = 1 ,maxp[u] = 0;
    for(int i = head[u] ; i ; i = edge[i].nxt){
        int v = edge[i].v;
        if(vis[v] || v == fath) continue;
        get_centroid(v ,u ,sum);
        sz[u] += sz[v];
        maxp[u] = max(maxp[u] ,sz[v]);
    }
    maxp[u] = max(maxp[u] ,sum - sz[u]);
    if(!centroid || maxp[u] < maxp[centroid]) {
        centroid = u ;
    }
} inline void dfs(int u ,int fath ,int val ,int edges){
    if(edges > qr) return ;
    cur[++ tot1] = (node){val ,edges};
    for(int i = head[u] ; i ; i = edge[i].nxt){
        int v = edge[i].v ,w = edge[i].w;
        if(vis[v] || v == fath) continue;
        dfs(v ,u ,max(val ,w) ,edges + 1);
    }  
} inline int calc(int u ,int fath ,int w ,int edg){
    int ans = 0; tot1 = 0 ;
    dfs(u ,0 ,w ,edg);
	sort(cur + 1 ,cur + 1 + tot1 ,cmp);

	up(i ,1 ,tot1) {
        // ql - cur[i].edges <= k <= qr - cur[i].edges
        int x = cur[i].edges ,lft = max(0ll ,ql - x) ,rgt = qr - x;
        ans += cur[i].w * (query(rgt) - query(lft - 1));
        add(cur[i].edges ,1);
    }

    up(i ,1 ,tot1) add(cur[i].edges ,-1);
    
    return ans ;
    
} inline void solve(int u ,int fath) {
    vis[u] = 1;
    ans += calc(u ,fath ,0 ,0);
    
    for(int i = head[u] ; i ; i = edge[i].nxt) {
        int v = edge[i].v ,w = edge[i].w;
        if(v == fath || vis[v]) continue;
        
        ans -= calc(v ,u ,w ,1);
		maxp[centroid = 0] = inf ;
        
        get_centroid(v ,u ,sz[v]);
 
        // writeln(centroid);
        
        solve(centroid ,u);
    }
}
```

:::
