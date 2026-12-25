# 前言

为数不多想出来的题。

# 题解

注意到有私人覆盖操作，于是倒序考虑。考虑一组 $(1,1)$ 一定最后放，$(2,2)$ 一定最先放。所以我们需要确定的东西其实是形如 $(1,2)$ 的二元组的顺序。考虑如果一个位置 $x$ 已经放了 $2$，那么后面在 $x$ 放 $1$ 一定不会对其造成影响，于是就可以操作在 $x$ 的 $(1,2)$，这样的操作方式有一定的传递性。所以我们进行图论建模，考虑把每个操作看成一条边，然后拓扑排序解决此题。

具体的，我们对于每个 $(u,1,v,2)$ 的操作，当成 $u$ 向 $v$ 连边，对原图缩点。对于所有 $(u,2,v,2)$ 的 $u$ 和 $v$ 如果其入度为零那么我们就可以从这个点作为起点开始做，可以发现一个位置可以操作只需要这个点已经为 $2$ 即可，所以从一个点作为起点我们直接 $\text{dfs}$ 即可，并不需要拓扑排序。

# 代码

```cpp
signed main(){
    int T = rd();
    while(T--){
        n = rd(), m = rd();
        for(int i = 1; i <= m; ++i){
            l[i] = rd(), x[i] = rd(), r[i] = rd(), y[i] = rd();
            if(x[i] + y[i] == 3){
                if(x[i] ^ 1)swap(l[i], r[i]), swap(x[i], y[i]);
                e[l[i]].push_back(make_pair(r[i], i));
            }
            if(x[i] + y[i] == 4)bg[++bcnt] = l[i], bg[++bcnt] = r[i], ans[++cnt] = i;
        }
        for(int i = 1; i <= n; ++i)if(! dfn[i])tar(i);
        for(int u = 1, v; u <= n; ++u)for(pii j : e[u])if(col[u] ^ col[v = j.first])++in[col[v]];
        for(int i = 1; i <= bcnt; ++i)if(! in[col[bg[i]]] and ! vs[bg[i]])dfs(bg[i]);
        for(int i = 1; i <= n; ++i)if(! in[col[i]] and ! vs[i])dfs(i);
        for(int i = 1; i <= m; ++i)if(x[i] + y[i] == 2)ans[++cnt] = i;
        for(int i = cnt; i; --i)sum[l[ans[i]]] = x[ans[i]], sum[r[ans[i]]] = y[ans[i]];
        for(int i = 1; i <= n; ++i)res += sum[i]; printf("%d\n", res);
        for(int i = cnt; i; --i)printf("%d%c", ans[i], i ^ 1 ? ' ' : '\n');
        init();
    }
    return 0;
}
```
