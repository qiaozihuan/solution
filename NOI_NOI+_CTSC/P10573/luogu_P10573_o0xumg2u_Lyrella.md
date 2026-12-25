# 题解

困难题。

考虑所有 $i\equiv x\pmod k$ 才可能互相贡献答案，于是我们将点分类并对每一类按照除以 $k$ 的商排序，然后忽略无意义的边。接下来我们对每一类分别计算答案。考虑所有数同时除以 $k$ 之后就变成了若干个连续且公差为一的等差数列，所以我们只考虑 $k=1$ 的情况。

假设我们现在要求 $s=1$ 时的答案。我们发现如果 $[1,i]$ 的所有点都能变成 $1$ 说明每个 $x\in[1,i)$ 都向后至少连了一条边到 $(x,i]$，原因是如果我们想让 $i$ 变成 $1$，就要经历 $i\rightarrow i-1\rightarrow\dots\rightarrow1$ 的过程。所以 $i$ 一定和 $i-1$ 有连边；$i-2$ 一定有边连到 $\{i-1,i\}$ 中，以此类推。

拓展到一般情况，如果 $[l,r]$ 能够变成 $s$，那么：

- 每个 $x\in(s,r)$ 都向后至少连了一条边到 $(x,r]$；
- 每个 $x\in(l,s)$ 都向前至少连了一条边到 $[l,x)$；
- $[l,r]$ 是一个连通块。

我们可以先处理前两个限制，对于最后一个判断是否有边从 $s$ 的前面连向后面即可。现在具体讲一下怎么处理前面两个东西，首先可以发现这两个东西本质相同所以只考虑第一个的处理，第二个类比即可。

现在说第一个限制的处理方式。因为我们的 $s$ 在不停地向右移动，所以对区间的限制在不断变少，所以区间的右端点在单调递增。这启发我们线性处理。这里有一个比较显然但是很关键的性质，就是假设对 $i$ 满足条件的最大 $r$ 记做 $rp_i$，有 $rp_i=rp_{i+1}$ 或 $i$。证明考虑如果当前点 $i$ 向区间 $(i,rp_{i+1}]$ 存在连边则有 $rp_i=rp_{i+1}$，否则就是 $rp_i=i$。于是我们就可以倒着扫一遍序列即可。

最后我们还需要判断区间之间是否有边。我们转换视角，考虑**每条边对哪一段区间有贡献**。对于一条边 $(u,v),u<v$，如果存在 $i$ 满足 $lp_i\le u<i<v\le rp_i$ 即合法。考虑到 $lp_i,rp_i$ 都具有单调性所以合法的点一定是一段连续的区间。现在考虑求这段区间。因为二维的限制不好处理所以我们把它变成两个一维限制扫一遍即可。最后处理出对哪些区间有贡献后需要做一些区间加以及单点查，这个可以差分实现。

# 代码

```cpp
void solve(int rr){
    tot = n / k + (n % k >= rr); lp[1] = 1; rp[tot] = tot; sf[0] = 0; pr[tot + 1] = tot + 1;
    for(int i = 1; i <= tot; ++i)pos[a[i] = i * k - k + rr] = i, d[i] = 0;
    for(int u = 1; u <= tot; ++u){
        l[u] = 0, r[u] = tot + 1;
        for(int i = hd[a[u]], v; i; i = e[i].nxt)if((v = pos[e[i].to]) < u)l[u] = max(l[u], v); else r[u] = min(r[u], v);
    }
    for(int i = 2; i <= tot; ++i){lp[i] = lp[i - 1]; if(l[i - 1] < lp[i] and lp[i] ^ i - 1)lp[i] = i - 1;}
    for(int i = tot - 1; i; --i){rp[i] = rp[i + 1]; if(rp[i] < r[i + 1] and rp[i] ^ i + 1)rp[i] = i + 1;}
    for(int i = 1; i <= tot; ++i)for(sf[i] = sf[i - 1]; sf[i] < tot and lp[sf[i] + 1] <= i; ++sf[i]);
    for(int i = tot; i; --i)for(pr[i] = pr[i + 1]; pr[i] > 1 and i <= rp[pr[i] - 1]; --pr[i]);

    for(int u = 1; u <= tot; ++u)for(int i = hd[a[u]], v; i; i = e[i].nxt)if(u < (v = pos[e[i].to])){
        int bg = max(u + 1, pr[v]), ed = min(v - 1, sf[u]);
        if(bg <= ed)++d[bg], --d[ed + 1];
    }
    for(int i = 1; i <= tot; ++i){
        d[i] += d[i - 1];
        if(l[i] < lp[i] and rp[i] < r[i])lp[i] = rp[i] = i;
        else if(! d[i])if(l[i] < lp[i])lp[i] = i; else if(rp[i] < r[i])rp[i] = i;
        ans[a[i]] = rp[i] - lp[i] + 1;
    }
}
```
