# Ciallo～(∠・ω< )⌒★

> 给定串 $s,t$，求有多少对四元组 $(l,r,l',r')$，使删掉 $s$ 的区间 $[l,r]$ 后，$s'[l':r']$ 是 $t$。

为了方便叙述，这里的 $l',r'$ 映射到原字符串的相应位置上。

思考发现，可以将四元组分成两类：

- 当 $[l',r']\bigcap[l,r]=\varnothing$ 时，即选的 $[l',r']$ 就是原字符串的子串时。只需要找到所有与 $t$ 匹配的子串，这个贡献就是与子串无交的所有区间数。假设 $i$ 为匹配 $t$ 的左端点，那么贡献就是 $\dfrac {i(i-1)}2+\dfrac {[n-(i+m-1)][n-(i+m-1)+1]}{2}$。
- 当 $[l,r]\subseteq[l',r']$ 时，即 $[l',r']$ 是前后拼接后形成 $t$ 时。对于每个位置，维护与 $t$ 匹配的 LCP 以及 LCS（最长公共前/后缀）。若一对 $[l',r']$ 是合法的，设 $a_i=\operatorname{LCP}(T,S[i,n]),b_i=\operatorname{LCS}(T,S[1,i])$，则必然有 $a_{l'}+b_{r'}\ge\vert T\vert$ 且 $r'-l'\ge \vert T\vert$。会发现这满足了二维偏序的关系，于是用树状数组来维护。一对合法的 $[l',r']$，对答案的贡献就是 $a_{l'}+b_{r'}-\vert T\vert+1$。

![](https://cdn.luogu.com.cn/upload/image_hosting/n2apklc3.png)

这里详细说一下 Case 2 的做法。删除的区间一定不能有端点与 $l',r'$ 之一重合，否则会出现和 Case 1 算重的情况。这个情况会在 $b_{r'}=m$ 的时候或者 $a_{l'}=m$ 出现，减掉即可。另一方面，我们在树状数组中存 $m-a_i$，并整体向右移一位，这样防止出现 $0$ 的情况。

```cpp
#include <cstring>
#include <iostream>
#include <algorithm>

#define ll long long
#define int long long

using namespace std;

const int N = 4e5 + 10;

struct BIT {
    ll t[N], n;
    void init (int x) { n = x + 1; for (int i = 1; i <= n; i ++) t[i] = 0; }
    int lowbit (int x) { return x & -x; }
    void add (int x, int k) { x ++; for (; x <= n; x += lowbit (x)) t[x] += k; }
    ll qry (int x) {  ++ x; int ret = 0; for (; x > 0; x -= lowbit (x)) ret += t[x]; return ret; }
} cnt, sum;

int z[N], lcp[N], lcs[N];
char s[N], t[N];

void Z (int* z, char* s) {
    int n = strlen (s + 1);
    z[1] = n;
    for (int i = 2, l = 0, r = 0; i <= n; i ++) {
        z[i] = 0;
        if (i <= r) z[i] = min (r - i + 1, z[i - l + 1]);
        while (z[i] + i <= n && s[ z[i] + i ] == s[ z[i] + 1 ]) ++ z[i];
        if (z[i] + i > r) r = z[i] + i - 1, l = i;
    }
}

void getval (char* s, char* t, int* p) {
    int n = strlen (s + 1), m = strlen (t + 1); 
    for (int i = 1, l = 0, r = 0; i <= n; i ++) {
        if (i <= r) p[i] = min (r - i + 1, z[i - l + 1]);
        while (p[i] + i <= n && p[i] + 1 <= m && s[p[i] + i] == t[p[i] + 1]) ++ p[i];
        if (p[i] + i > r) r = p[i] + i - 1, l = i;
    }
} 

ll choose (ll num) {
    return num * 1ll * (num + 1) / 2;
}

signed main (void) {

    scanf ("%s%s", s + 1, t + 1);
    Z (z, t); getval (s, t, lcp); int n = strlen (s + 1), m = strlen (t + 1);
    reverse (t + 1, t + m + 1); reverse (s + 1, s + n + 1); Z (z, t); 
    getval (s, t, lcs);   reverse (lcs + 1, lcs + n + 1);

    ll ans = 0; cnt.init (m + 5), sum.init (m + 5);
    for (int i = 1; i <= n; i ++) if (lcp[i] == m) ans += choose (i - 1) + choose (n - (i + m - 1));
    for (int i = m + 1; i <= n; ++i) {
        cnt.add (m - lcp[i - m], 1);
        sum.add (m - lcp[i - m], lcp[i - m]);
        ans += sum.qry (lcs[i]) + cnt.qry (lcs[i]) * (lcs[i] - m + 1);
        if(lcs[i] == m) ans -= cnt.qry (lcs[i]); 
        ans -= cnt.qry (0);    
    }
    printf ("%lld\n", ans);

    return 0;
}
```
