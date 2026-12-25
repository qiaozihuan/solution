可持久化单调栈是个啥。

考虑没有版本回退操作怎么做。

首先找到最小的可能满足条件的区间，那么要求我们新加入的 $x$ 不是区间的极值。也就是说左端点要小于最近一个严格大于 $x$ 的位置和严格小于 $x$ 的位置（最近指最右边），不妨设这个位置为 $k$。

所以满足条件的左端点至少要在区间 $[1,k]$ 内，容斥一下，还要减掉 $A_l$ 是区间最大值或最小值的情况（非严格），单调栈可以轻松维护。

现在要求可持久化，那么单调栈就不能够弹栈了，不然非常不好做。可以直接用类似链表的方法维护下一个元素，每个版本只维护一下栈顶即可。

于是现在的单调栈变成了一个树形结构。

考虑插入，不能暴力跳，倍增一下即可。时间和空间复杂度都是 $O(m\log m)$。

:::success[Code]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int lg = 21;
const int N = 1e6 + 5;
const int mod = 998244353;
int m, o, lastans;
int tot, val[N], pos[N], pre[N];
int vermax[N], vermin[N], verseq[N];
int maxup[lg][N], maxsum[N], minup[lg][N], minsum[N];
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
    auto find = [&](int top, int x, bool which, int type) -> int
    {
        if(!top) return 0;
        auto check = [&](int _val)
        {
            if(type == 0) return _val > x;
            if(type == 1) return _val < x;
            if(type == 2) return _val >= x;
            return _val <= x;
        };
        if(check(val[top])) return top;
        int cur = top;
        int (*up)[N] = which ? maxup : minup;
        for(int j = lg - 1, nxt; j >= 0; j--)
        {
            nxt = up[j][cur];
            if(nxt && !check(val[nxt])) cur = nxt;
        }
        return up[0][cur];
    };
    auto query = [&](int top, int k, bool which) -> int
    {
        if(!top) return 0;
        int *sum = which ? maxsum : minsum;
        int (*up)[N] = which ? maxup : minup;
        if(pos[top] <= k) return sum[top];
        int cur = top;
        for(int j = lg - 1, nxt; j >= 0; j--)
        {
            nxt = up[j][cur];
            if(nxt && pos[nxt] > k) cur = nxt;
        }
        return up[0][cur] ? sum[up[0][cur]] : 0;
    };
    cin >> m >> o;
    for(int i = 1, op; i <= m; i++)
    {
        ll x;
        cin >> op >> x;
        x ^= (ll)o * lastans;
        if(op == 1)
        {
            int ans = 0;
            int fir1 = find(vermax[i - 1], x, 1, 0), fir2 = find(vermin[i - 1], x, 0, 1);
            if(fir1 && fir2)
            {
                int k;
                if(pos[fir1] < pos[fir2]) k = pos[fir1], ans = pre[fir1];
                else k = pos[fir2], ans = pre[fir2];
                ans = ((ll)ans - query(vermax[i - 1], k, 1) - query(vermin[i - 1], k, 0) + 2ll * mod) % mod;
            }
            lastans = ans;
            cout << ans << "\n";
            val[++tot] = x, pos[tot] = pos[verseq[i - 1]] + 1, pre[tot] = (pre[verseq[i - 1]] + x) % mod;
            int p = find(vermax[i - 1], x, 1, 2);
            maxup[0][tot] = p, maxsum[tot] = (x + (p ? maxsum[p] : 0)) % mod;
            for(int j = 1; j < lg; maxup[j][tot] = maxup[j - 1][maxup[j - 1][tot]], j++);
            p = find(vermin[i - 1], x, 0, 3);
            minup[0][tot] = p, minsum[tot] = (x + (p ? minsum[p] : 0)) % mod;
            for(int j = 1; j < lg; minup[j][tot] = minup[j - 1][minup[j - 1][tot]], j++);
            vermax[i] = vermin[i] = verseq[i] = tot;
        }
        else vermax[i] = vermax[x], vermin[i] = vermin[x], verseq[i] = verseq[x];
    }
    return 0;
}
```
:::
