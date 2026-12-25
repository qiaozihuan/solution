相当于给定每行每列的最大值以及每个位置是否为 $0$，求最小和。

容易发现可把每种值单独考虑，假设当前考虑值 $v$，那么对所有 $\max=v$ 的行和列 $\{r_i\},\{v_i\}$ 建图：对所有 $a_{r_i,v_j}>0$ 连边 $(r_i,v_j)$，求最小边覆盖，然后一些行或列可额外通过 $1$ 的代价被覆盖（易证不改变最终答案，因此无需考虑）。

于是得到一个精简的实现：对所有 $a_{i,j}>0,\operatorname{maxr}(i)=\operatorname{maxc}(j)$ 连边 $(i,j)$，求最小边覆盖。

```cpp
cin >> n >> m;
ll sum = 0;
for (int i = 1; i <= n; i++)
    for (int j = 1, x; j <= m; j++)
        cin >> x, sum += x - (a[i][j] = x > 0), MAX(mxr[i], x), MAX(mxc[j], x);
for (int i = 1; i <= n; i++)
    for (int j = 1; j <= m; j++)
        if (a[i][j] && mxr[i] == mxc[j])
            add(i, j);
for (int i = 1; i <= n; i++)
    sum -= max(mxr[i] - 1, 0);
for (int i = 1; i <= m; i++)
    sum -= max(mxc[i] - 1, 0);
for (int i = 1; i <= n; i++) {
    if (!mxr[i])
        continue;
    for (int j = 1; j <= m; j++)
        vis[j] = 0;
    sum += 1ll * dfs(i) * (mxr[i] - 1);
}
cout << sum << '\n';
```
