想不到任何是紫的理由。~~不过都评紫了那就必须写一篇题解。~~

首先对于每一个位置都二分会炸，题目有告诉你对于每一个位置要求出答案，而且还需要基于上一个位置的答案，很显然啊的 dp。

考虑 $dp_i$ 表示前 $i$ 张图片的答案，有很显然的 dp：

$$
dp_i=\min_{0\le j\le i-k}\max(dp_j,f(j+1,i))
$$

其中 $f(i,j)$ 表示 $a_i\sim a_j$ 这一段数的极差。

把 $\max$ 拆开：
1. $dp_j\le f(j+1,i)$，显然 $f$ 具有单调性，此时 $j$ 越大越好，直接用双指针维护即可。
2. $dp_j>f(j+1,i)$，这个好坑啊，$dp$ 不具有单调性（~~都怪我不看样例，但是这样写能过样例？~~），赛时还因为这个吃了两发罚时。直接维护 $\min dp_j$ 就行，这个可以用单调队列维护，注意长度至少为 $k$，并且注意 $>f(j+1,i)$ 的限制。显然长度上限 $<2k-1$，因为 $\ge2k$ 我们拆成两部分一定不劣。

当前区间的极差也可以用单调队列维护，于是三个单调队列做完了。

:::success[Code]
```
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll inf = 1e18;
const int N = 1e6 + 5;
ll ans, a[N], dp[N];
int head, tail, q[N];
int n, k, maxhead, maxtail, minhead, mintail, maxq[N], minq[N];
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
    cin >> n >> k;
    if(k == 1)
    {
        for(int i = 1, x; i <= n; i++) cin >> x, cout << "0\n";
        return 0;
    }
    for(int i = 1, j = 0; i <= n; i++)
    {
        cin >> a[i];
        a[i] ^= ans;
        while(maxhead < maxtail && a[maxq[maxtail - 1]] <= a[i]) --maxtail;
        maxq[maxtail++] = i;
        while(minhead < mintail && a[minq[mintail - 1]] >= a[i]) --mintail;
        minq[mintail++] = i;
        if(i < k)
        {
            cout << "0\n";
            dp[i] = inf, ans = 0;
            continue;
        }
        while(head < tail && dp[q[tail - 1]] >= dp[i - k]) --tail;
        q[tail++] = i - k;
        while(j <= i - k && dp[q[head]] <= a[maxq[maxhead]] - a[minq[minhead]])
        {
            if(q[head] == j) ++head;
            if(maxq[maxhead] == j + 1) ++maxhead;
            if(minq[minhead] == j + 1) ++minhead;
            ++j;
        }
        ans = max(a[j], a[maxq[maxhead]]) - min(a[j], a[minq[minhead]]);
        if(head < tail) ans = min(ans, dp[q[head]]);
        dp[i] = ans;
        cout << ans << "\n";
    }
    return 0;
}
```
:::
