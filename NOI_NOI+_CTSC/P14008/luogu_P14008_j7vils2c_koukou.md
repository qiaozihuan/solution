经典套路了属于是，看到平方先考虑其意义，也就是有多少对 $(l,r)$ 满足 $a_{\min(l,r)}\sim a_{\max(l,r)}$ 均相等，$l,r$ 有序。

考虑让区间 $[i,j]$ 全部想等的概率是多少，首先这个区间内所有位置都取到同一个数的概率是 $\prod_{k=i}^j\frac 1{r_k-l_k+1}$，总共有 $\max(0,\min_{k=i}^j r_k-\max_{k=i}^j l_k+1)$ 种数字，两者相乘就是答案。

考虑扫描线，从左往右扫 $j$，维护所有 $[i,j]$ 的答案（$i\le j$），显然如果此时答案为 $x$，则贡献有 $2x-1$（除了 $i=j$ 之外各有两对二元组，因为是有序的）。

观察到 $\min_{k=i}^j r_k$ 和 $\max_{k=i}^j l_k$ 都是单调的，可以分开维护。

两个都可以用单调队列轻松维护，然后在弹出的时候计算贡献即可，这个需要自己推式子。

但是还需要满足 $\min_{k=i}^j r_k\ge\max_{k=i}^j l_k$，分析一下，因为 $r$ 是左端点越靠前越小，另一个相反，所以不满足条件的一定是一个前缀，暴力删除即可，注意每次只删一个。

有一些细节，比如所有的 $r_i-l_i+1$ 要像预处理阶乘逆元一样批量求一遍逆，以及一定要自己推一下贡献。

因为每一个数只会分别在两个队列中出队入队一次，所以时间复杂度 $O(n)$。

:::success[Code]
为啥代码中间有一段渲染出问题了，不管它了。

```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N = 2e6 + 5;
const int mod = 998244353;
ll now, ans;
int n, l[N], r[N];
ll pre[N], inv[N], sum[N];
pair<int, int> ql[N], qr[N];
int headl = 1, taill, headr = 1, tailr;
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    // freopen(".in", "r", stdin);
    // freopen(".out", "w", stdout);
    auto qpow = [&](ll x, ll y)
    {
        ll res = 1;
        while(y)
        {
            if(y & 1) res = res * x % mod;
            x = x * x % mod;
            y >>= 1;
        }
        return res;
    };
    cin >> n;
    for(int i = 1; i <= n; i++) cin >> l[i] >> r[i];
    pre[0] = 1;
    for(int i = 1; i <= n; pre[i] = pre[i - 1] * (r[i] - l[i] + 1) % mod, i++);
    inv[n] = qpow(pre[n], mod - 2);
    for(int i = n - 1; i >= 0; inv[i] = inv[i + 1] * (r[i + 1] - l[i + 1] + 1) % mod, i--);
    sum[0] = pre[0];
    for(int i = 1; i <= n; sum[i] = (pre[i] + sum[i - 1]) % mod, i++);
    auto calc = [&](int a, int b, int i)
    {
        return (sum[b - 1] - (a >= 2 ? sum[a - 2] : 0) + mod) % mod * inv[i] % mod;
    };
    for(int i = 1, pos; i <= n; i++)
    {
        now = now * inv[i] % mod * pre[i - 1] % mod, pos = i;
        while(headl <= taill && ql[taill].second < l[i]) now = (now - (l[i] - ql[taill].second) * calc(ql[taill].first, pos - 1, i) % mod + mod) % mod, pos = ql[taill].first, --taill;
        ql[++taill] = {pos, l[i]}, pos = i;
        while(headr <= tailr && qr[tailr].second > r[i]) now = (now - (qr[tailr].second - r[i]) * calc(qr[tailr].first, pos - 1, i) % mod + mod) % mod, pos = qr[tailr].first, --tailr;
        qr[++tailr] = {pos, r[i]}, now = (now + 1) % mod;
        while(headl <= taill && headr <= tailr && ql[headl].second > qr[headr].second) 
        {
            now = (now - inv[i] * pre[ql[headl].first - 1] % mod * ((qr[headr].second - ql[headl].second + 1) % mod + mod) % mod + mod) % mod;
            if(++ql[headl].first > (headl == taill ? i : ql[headl + 1].first - 1)) ++headl;
            if(++qr[headr].first > (headr == tailr ? i : qr[headr + 1].first - 1)) ++headr;
        }
        ans = (ans + 2 * now - 1 + mod) % mod;
    }
    cout << ans;
    return 0;
}
```
:::
