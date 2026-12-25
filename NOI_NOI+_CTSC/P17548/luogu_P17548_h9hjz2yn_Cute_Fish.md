不妨设 $f_i$ 表示以 $i$ 结尾的最长路长度。显然从白点转移到黑点是好做的，考虑把 $i$ 前面所有白点拿出来按 $f$ 大小降序排序，二分出第一个和 $i$ 有连边的 $v$ 从 $v$ 转移到 $i$ 即可，转移共询问 $O(\log n)$ 次。

但是从黑点到白点就很难做了，想到整体处理，不妨 cdq 分治，那么我们只需要算 $[l,mid]\to (mid,r]$ 的贡献，白到黑就用上面的方法，否则考虑维护 $(mid,r]$ 这一段白点点集，同样的把 $[l,mid]$ 中的黑点拿出来按 $f$ 降序排序，正序考虑黑点，每个黑点找到当前白点点集中与其有连边的点直接转移即可，然后把这些白点从点集中删掉，这样转移正确性肯定是对的。而询问量级为 $O(n\log^2 n)$ 但看起来有着无比小的常数，显然轻松通过。

输出方案的话记一下决策点就行，实现是平凡的。

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define int ll
const int N = 5e5 + 7;
const int inf = 1e18;
int n, f[N], pre[N], val[N];
int ta[N], tb[N];
string S, T;
inline void calc(int i, int j)
{
    if (f[i] < f[j] + 1)
        f[i] = f[j] + 1, pre[i] = j;
    return;
}
inline bool cmp(int x, int y)
{
    return f[x] > f[y];
}
inline void solve(int l, int r)
{
    if (l == r)
        return;
    int mid = (l + r) / 2, tot1 = 0, tot2 = 0, d;
    solve(l, mid);
    for (int i = l; i <= mid; i++)
        if (val[i] == 0)
            ta[++tot1] = i;
    sort(ta + 1, ta + 1 + tot1, cmp);
    for (int i = mid + 1; i <= r; i++)
        if (val[i] == 1)
        {
            int ql = 1, qr = tot1, res = -1;
            while (ql <= qr)
            {
                int qm = (ql + qr) / 2;
                T = S;
                for (int j = 1; j <= qm; j++)
                    T[ta[j] - 1] = '1';
                cout << "in " << i << " " << T << endl;
                cin >> d;
                if (d)
                    res = qm, qr = qm - 1;
                else
                    ql = qm + 1;
            }
            if (res != -1)
                calc(i, ta[res]);
        }
    tot1 = 0;
    for (int i = l; i <= mid; i++)
        if (val[i] == 1)
            ta[++tot1] = i;
    sort(ta + 1, ta + 1 + tot1, cmp);
    for (int i = mid + 1; i <= r; i++)
        if (val[i] == 0)
            tb[++tot2] = i;
    int i = 1;
    while (i <= tot1)
    {
        while (1)
        {
            int ql = 1, qr = tot2, res = -1;
            while (ql <= qr)
            {
                int qm = (ql + qr) / 2;
                T = S;
                for (int j = 1; j <= qm; j++)
                    T[tb[j] - 1] = '1';
                cout << "out " << ta[i] << " " << T << endl;
                cin >> d;
                if (d)
                    res = qm, qr = qm - 1;
                else
                    ql = qm + 1;
            }
            if (res == -1)
                break;
            calc(tb[res], ta[i]);
            tb[res] = inf;
            sort(tb + 1, tb + 1 + tot2);
            tot2--;
        }
        i++;
    }
    solve(mid + 1, r);
}
inline void dfs(int u)
{
    if (!u)
        return;
    dfs(pre[u]);
    cout << u << " ";
}
signed main()
{
    cin >> n;
    for (int i = 1; i <= n; i++)
        cin >> val[i], f[i] = 1, S += '0';
    solve(1, n);
    int mx = 0, id = 0;
    for (int i = 1; i <= n; i++)
        if (f[i] > mx)
            mx = f[i], id = i;
    cout << "! " << mx << " ";
    dfs(id);
    cout << endl;
}
```
:::
