场上忘了绝对值能拆了不会了，然后这个格雷码用处再哪啊。

绝对值可以拆成：

$$
|r_i-x_i|=\max_{s_i\in\{-1,1\}}s_i(r_i-x_i)
$$

固定一组符号 $s_i$，$\sum s_i x_i$ 是常数，与标准答案无关，只需要最大化 $\sum s_i r_i$。

显然每个题是独立的，第 $j$ 题如果选 A，就得到答 A 的学生的 $s_i$ 之和；如果选 B，就得到答 B 的学生的 $s_i$ 之和。两者取较大值即可。

直接贪心选答案较大的那个即可，时间复杂度 $O(2^n m)$。

:::success[Code]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 19;
const int M = 3e2 + 5;
ll bf = -1e18;
string s[N], ans;
int n, m, full, x[N], mask[M], pc[M], sx[1 << N], bp = 0;
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
    cin >> n >> m;
    for(int i = 0; i < n; i++) cin >> x[i];
    for(int i = 0; i < n; i++) cin >> s[i];
    for(int j = 0; j < m; j++)
    {
        for(int i = 0; i < n; i++)
        {
            if(s[i][j] == 'A') mask[j] |= (1 << i);
        }
    }
    for(int j = 0; j < m; pc[j] = __builtin_popcount((unsigned)mask[j]), j++);
    full = (1 << n) - 1;
    for(int i = 0; i < n; i++) sx[0] -= x[i];
    for(int p = 1, lb; p <= full; lb = (p & -p), sx[p] = sx[p ^ lb] + 2 * x[__builtin_ctz((unsigned)lb)], p++);
    for(int p = 0; p <= full; p++)
    {
        ll cur = -sx[p];
        int ss = 2 * __builtin_popcount((unsigned)p) - n;
        for(int j = 0, a, va, vb; j < m; va = 2 * __builtin_popcount((unsigned)(mask[j] & p)) - pc[j], vb = ss - va, cur += max(va, vb), j++);
        if(cur > bf) bf = cur, bp = p;
    }
    int ss = 2 * __builtin_popcount((unsigned)bp) - n;
    ans.resize(m);
    for(int j = 0, a, va, vb; j < m; j++) va = 2 * __builtin_popcount((unsigned)(mask[j] & bp)) - pc[j], vb = ss - va, ans[j] = (va >= vb ? 'A' : 'B');
    cout << ans;
    return 0;
}
```
:::
