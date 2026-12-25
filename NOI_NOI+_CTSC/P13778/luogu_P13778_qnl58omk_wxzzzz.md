注意到，最终路径一定存在一个子集，该路径子集形如：从 $m$ 一直往下走到 $i$，再一直往上走到 $t$。

考虑枚举 $i$，令 $pr_i$ 表示从 $i$ 一直往上能走到的最大值（即 $pr_i+1$ 不存在，无法继续往上。特别地，如果值 $i$ 不存在，则表示小于 $i$ 的第一个存在的值），$d=pr_i-i+1$，分讨：

- 无法走到 $pr_i$，即 $m-i>n-d$。

  那么能做的题数 $x$ 满足 $m-i\le n-x$，$x_{\max}=n-m+i$。

- 能走到 $pr_i$。

  这时总共剩余 $n-(m-i)-d$ 道题，会经过的值域内剩余 $\sum[c_j\in[i,pr_m]]-d$ 道题，无影响地在整个流程中插入新做出的一道题需要两题（做出一道，然后没做出一道使 $k$ 复原），故最多做出 $\min(\lfloor\frac{n-(m-i)-d}{2}\rfloor,\sum[c_j\in[i,pr_m]]-d) + d$ 题。

```cpp
cin >> n >> m;
for (ll i = 1, x; i <= n; i++)
    cin >> x, c[x]++;
for (ll i = 1; i <= nv; i++)
    s[i] = s[i - 1] + c[i];
for (ll i = nv; i >= 1; i--)
    pr[i] = (c[i + 1] > 0 ? pr[i + 1] : i);
for (ll i = 1; i <= nv; i++)
    if (!c[i])
        pr[i] = pr[i - 1];
ll ans = 0;
for (ll i = 1; i <= m; i++) {
    if (!c[i])
        continue;
    ll d = pr[i] - i + 1;
    if (m - i > n - d)
        ans = max(ans, n - m + i);
    else
        ans = max(ans, min(n - (m - i) - d >> 1, s[pr[m]] - s[i - 1] - d) + d);
}
cout << ans << '\n';
```
