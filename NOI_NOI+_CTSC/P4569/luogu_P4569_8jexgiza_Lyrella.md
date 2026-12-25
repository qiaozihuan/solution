# 题解

如果串比较短那不就是 AC 自动机的板子吗？只不过每次向子节点转移的时候概率还要乘一个 $1\over|S|$，其中 $|S|$ 是字符集大小。具体的，设 $f_{i,j}$ 表示长度为 $i$ 且匹配到节点 $j$ 的概率。转移时考虑下一个点是否是终止点，是的话有 $f_{i,1}\leftarrow {f_{i-1,j}+1\over |S|}$，否则有 $f_{i,ch_{j,c}}\leftarrow {f_{i-1,j}\over |S|}$。统计答案就是累加每个终止点处的 dp 值即可。

考虑文本串长度限制很长的时候怎么办？你也许能发现：我们的转移方程与长度其实没有关系，它只需要考虑现在在 AC 自动机上的哪个点。所以我们直接把 dp 写成矩阵形式直接矩阵快速幂即可。

# 代码

```cpp
signed main(){
    scanf("%d %d %d", &n, &k, &V);
    for(int i = 1; i <= n; ++i)scanf("%s", s), ins(s);
    getfail();
    for(int i = 1; i <= m; ++i)for(int j = 0; j < V; ++j)
        if(ed[ch[i][j]])A.a[i][1] += 1.0 / V, A.a[i][m + 1] += 1.0 / V;
        else A.a[i][ch[i][j]] += 1.0 / V;
    ++m; A.a[m][m] = 1; for(int i = 1; i <= m; ++i)ans.a[i][i] = 1;
    for(; k; k >>= 1, A = A * A)if(k & 1)ans = ans * A;
    return printf("%.10Lf\n", ans.a[1][m]), 0;
}
```
