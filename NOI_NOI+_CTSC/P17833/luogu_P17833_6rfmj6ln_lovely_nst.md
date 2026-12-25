~第一次场切紫纪念。~

设 $nxt_i,pre_i$ 分别表示 $i$ 可以一步到达的最右点和最左点。考虑 $O(n^2)$ 如何做，假设枚举起点为 $s$，设 $d_i,c_i$ 为 $s\to i$ 的最短路以及最短路数量。那么有转移方程：

$$
p=\max(pre_i,s)\\
d_i=d_p+1\\
c_i=\sum_{j=p}^i[d_j=d_p]c_j
$$

由于要求的是 $c_i=2$ 的位置，因此状态可以刻画为 $c_i=1$、$c_i=2$ 和 $c_i>2$，显然最后一种是不用考虑的。

观察上面的式子可以发现，由于 $c\ge 1$，因此 $[d_j=d_p]$ 的数量超过 $2$ 时就不用考虑了。因此可以设 $f_{i,0/1/2}$ 表示三种状态，分别为 $c_i=1$ 且 $i$ 是最后一个 $[d_j=d_p]$、$c_i=1$ 且 $i+1$ 是最后一个 $[d_j=d_p]$、$c_i=2$ 且 $i$ 是最后一个 $[d_j=d_p]$（$c_i=2$ 时若 $i+1$ 是最后一个肯定会超过 $2$，不用考虑）。

转移时，由于 $p$ 中有个 $\max$ 不好处理，不妨先做 $p=pre_i$。有一个性质，那就是若 $d_i$ 是最后一个 $[d_j=d_i]$，那么 $d_{nxt_i}$ 也会是最后一个 $[d_j=d_{nxt_i}]$，这是一个贪心的过程。

假设 $p$ 就是最后一个，从 $p$ 开始跳 $nxt_p$ 直到 $p'\ge i$。先做 $c_i=1$，若 $p'=i$，那么 $f_{i,0}\leftarrow f_{p,0}$；若 $p'=i+1$，那么 $f_{i,1}\leftarrow f_{p,0}$。

$c_i=2$ 时先是可以由 $c_p=2$ 转移过来，也就是当 $p'=i$ 时，$f_{i,2}\leftarrow f_{p,2}$。而从 $c_p=1$ 转移到 $c_i=2$ 的情况，此时必须有两个满足 $[d_j=d_p]$ 且 $c_j=1$。又因为当 $c_p=1,d_p=d_{p+1}$ 时，一定满足 $pre_{p+1}=pre_p$，也就是 $c_{p+1}=c_p=1$，那么就有 $f_{i,2}\leftarrow f_{p,1}$，注意此时 $p\ne i-1$ 才能转移。

$p=s$ 的情况，此时 $c_i$ 一定为 $1$。只需拿一个桶维护 $nxt_p=x$ 的情况即可，即 $f_{i,0}\leftarrow cnt_i$，$f_{i,1}\leftarrow cnt_{i+1}$。

答案就是 $\sum_i f_{pre_i,2}+[pre_i\ne i-1]f_{pre_i,1}$，只不过此时不要求只有一个 $c_i=2$，也就是并不要求 $p'=i$ 时才能转移 $f_{pre_i,2}$。

已通过民间数据，代码时间复杂度 $O(n\log n)$，瓶颈在求 $nxt_i,pre_i$，可用双指针做到 $O(n)$。

:::success[AC Code]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N = 2e6 + 5;
const ll inf = 5e18;
int n;
ll a[N] , d;
int nxt[N] , pre[N] , cnt[N] , f[N][3];
signed main ()
{
    ios::sync_with_stdio (0);
    cin.tie (0) , cout.tie (0);
    int T;
    cin >> T >> T;
    while (T --)
    {
        cin >> n >> d;
        for(int i = 1;i <= n;i ++) cin >> a[i];
        nxt[0] = pre[0] = 1;
        a[n + 1] = inf;
        for (int i = 1;i <= n;i ++)
        {
            nxt[i] = nxt[i - 1];
            pre[i] = pre[i - 1];
            while (a[nxt[i] + 1] <= a[i] + d) nxt[i] ++;
            while (a[pre[i]] < a[i] - d) pre[i] ++;
            cnt[i] = 0;
            f[i][0] = f[i][1] = f[i][2] = 0;
        }
        ll ans = 0;
        for (int i = 1;i <= n;i ++)
        {
            cnt[nxt[i]] ++;
            if (i == pre[i]) continue;
            int j = pre[i];
            int p = j;
            p = nxt[p];
            if (p == i) f[i][0] = f[j][0] , f[i][2] = f[j][2];
            else if (p == i + 1) f[i][1] = f[j][0];
            ans += f[j][2];
            if (j + 1 != i)
            {
            	ans += f[j][1];
	            p = j + 1;
	            p = nxt[p];
	            if (p == i) f[i][2] += f[j][1];
	    	}
			f[i][0] += cnt[i];
	        f[i][1] += cnt[i + 1];
        }
        cout << ans << '\n';
    }
    return 0;
}
```
:::
