成一个环，考虑断环成链，设这条链的起点和终点都是 $n$。

要求 $1\sim n-1$ 的一个排列在这两个 $n$ 之间，使得 $s_{\max\{p_i,p_{i+1}\}}-s_{\min\{p_i,p_{i+1}\}}$ 之和最小。

直接考虑从大到小连续段 DP。可以列出 DP：

$$
\begin{aligned}
f_{i+1,j}+2s_i&\rightarrow f_{i,j+1}\\
f_{i+1,j}+s_i-s_{i-1}&\rightarrow f_{i,j}\\
f_{i+1,j}-2s_{i-1}&\rightarrow f_{i,j-1}\\
\end{aligned}
$$

初始值为 $f_{n,2}=2s_n$，$i>1$ 时必须满足 $j>1$，最后答案为 $f_{1,1}$。复杂度 $O(n^2)$。

优化就是考虑这相当于一个折线，初始的时候纵坐标为 $2$，每一步先固定下降一下（代价增加 $-2s_{i-1}$），然后可以支付 $s_i+s_{i-1}$ 的代价上升，一个 $i$ 有两次上升机会。要求 $i>1$ 时全程保证纵坐标至少为 $2$，$i=1$ 时纵坐标为 $1$。

显然可以贪心，维护一下可选上升代价最小值即可。复杂度 $O(n\log n)$。

这道题这么唐怎么没有场切呢？哦原来是因为小手机太好玩了所以忘记自己还要写题了，最后几分钟没跳出来随便写了个 $O(n^2)$ 拿了 $50$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define MAXN 200005

int t, n; int s[MAXN];

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);

    for (cin >> t; t; --t){
        cin >> n; for (int i(1), x; i<=n; ++i) cin >> x, s[i] = s[i-1]+x;
        if (n == 1){cout << s[1] << '\n'; continue;}
        int ans(0); priority_queue<int, vector<int>, greater<>> pq; int nw(2);
        for (int i(n-1); i; --i){
            ans -= 2*s[i-1], pq.push(s[i]+s[i-1]), pq.push(s[i]+s[i-1]), --nw;
            // cerr << ans << ' ' << nw << ' ' << s[i]+s[i-1] << ' ' << pq.top() << '\n';
            while (nw < (i != 1)+1) ans += pq.top(), ++nw, pq.pop();
            // cerr << ans << ' ' << nw << ' ' << pq.top() << '\n';
        }
        cout << ans+2*s[n] << '\n';
    }

    return 0;
}

/*
4557430888798830399 0 4557430888798830399 4557430888798830399
4557430888798830396 -3 2 4557430888798830396
4557430888798830398 -2 4 10
-2 0 2 8
*/
```
