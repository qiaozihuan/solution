### 分析
若存在使得公共 mex 为 $v$ 的 $\{b_k\}$，则对于更大的 $k$，也总是能使得 mex 不小于 $v$。所以只需要求对于每个 mex 所需的最少的 $b$ 元素个数。

考虑枚举当前 mex：$v$，此时所必需的 $b$ 为所有 $<v$ 且不是每个询问都包含的值，且 $v$ 不能被任何一个询问包含。

现在当务之急是求出每个询问包含的数的交 / 并集。并集很好做，对于交集，去掉有包含关系的区间，剩下的区间左右端点均单增。此时后一个区间比前一个区间会减少的元素种类只会是在左端点右移时消失的元素种类，将他们从当前交集中删去即可。
### 代码
```cpp
constexpr int maxn = 1000005;
int n, m, tot, a[maxn], cnt[maxn], ans[maxn], val[maxn], flag[maxn]/*并*/, vis[maxn]/*交*/;
pii s[maxn];
int main()
{
	// freopen(".in", "r", stdin);
	// freopen(".out", "w", stdout);
    memset(ans, -1, sizeof ans);
    read(n, m);
    for(int i = 1; i <= n; ++i) read(a[i]);
    for(int i = 1; i <= m; ++i) read(s[i].first, s[i].second),
        ++val[s[i].first], --val[s[i].second + 1];
    sort(s + 1, s + 1 + m, [](pii a, pii b) {return a.first == b.first? a.second < b.second: a.first > b.first;});
    int idx = 2;
    for(int i = 2; i <= m; ++i)//删去包含关系的区间
        if(s[i].second < s[idx - 1].second)
            s[idx++] = s[i];
    m = idx - 1;
    reverse(s + 1, s + 1 + m);
    for(int i = s[1].first; i <= s[1].second; ++i) vis[a[i]] = 1, ++cnt[a[i]];
    for(int i = 2, l = s[1].first, r = s[1].second; i <= m; ++i)
    {
        while(r < s[i].second) ++cnt[a[++r]];
        while(l < s[i].first)
        {
            if(!--cnt[a[l]] && vis[a[l]]) vis[a[l]] = 0;
            ++l;
        }
    }
    for(int i = 1; i <= n + 1; ++i) if(tot += val[i]) flag[a[i]] = 1;
    // assert(tot == 0);
    for(int i = 0; i <= 2 * n; ++i)
    {
        if(i && (i - 1 >= n || !vis[i - 1])) ++tot;
        if(tot > n) break;
        if(i >= n || !flag[i]) ans[tot] = i;//, printf("%d:%d\n", i, tot);
    }
    for(int i = 0; i <= n; ++i)
    {
        printf("%d\n", ans[i]);
        chmax(ans[i + 1], ans[i]);
    }
	return 0;
}
```
