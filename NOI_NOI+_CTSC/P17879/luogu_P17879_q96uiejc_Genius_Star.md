挺好的题。

### 思路：

先想一下如何刻画选两个极长不下降子序列这个条件，根据样例提示（则由于它位于所选子序列的开头且值最小，每个极长不下降子序列都包含这一项），考虑找到是否存在一个数使得所有极长不下降子序列都包含这个数。

那么如果存在，那么必然无解；而显然如果所有极长不下降都包含这个数，说明以这个数为中心可以把序列劈成值域不交的两段，即它同时是前缀最大值和后缀最小值时（注意不是严格的）。

否则不存在那样的数的话，即不存在数同时是前缀最大值和后缀最小值时，那么直接选择所有前缀最大值和所有后缀最小值作为两个极长不下降子序列即可，这是有解且不交的；于是我们得到了好的序列的充要条件。

然后考虑最优化问题，先考虑特殊性质 $b_i \ge 0$ 的时候怎么做？你发现一个数可以选当且仅当左边有一个比它大的数选了或者右边有一个比它小的数选了，那么对于 $i$，如果左或者右存在的话那么一起选上一定不劣；所以先这样把所有能选的选上。

此时剩下的 $a$ 你发现构成一个不下降序列，且不可能选择其中任何一个，那么前面找到的答案就是 $b_i \ge 0$ 的答案，可以获得特殊性质分。

考虑平凡的做法，也是一样，先把 $b_i \ge 0$ 的单独处理，剩下一个不下降子序列 $A$，然后对于一个 $b_i < 0$，如果选了它那么可以把 $A$ 中它左边比它大的和右边比它小的都选上，显然对应到 $A$ 中是一段区间 $[l, r]$；那么问题可以转化为：

- 每个位置有一个权值，有 $m$ 个区间 $(l, r, v)$ 选择的代价是 $v$。

- 问最终覆盖的位置的权值之和加上选择的区间之和的最大值。

这是一个经典问题，直接 $dp_i$ 表示考虑了前 $i$ 个数的最大权值，转移考虑枚举选择了一个区间 $[l, i]$，那么这个区间可能覆盖了 $[k, i]$（$k \in [l, i - 1]$），枚举这个 $k$ 转移即可，对于不合法的转移一定比最优的劣，所以可以不用管（其中 $s$ 是 $A$ 的权值前缀和）：

$$dp_i = \max(dp_{i - 1}, \max_{(l, i, w) \in Seg} \left( s_i + w + \max_{l - 1 \le k < i} dp_k - s_k\right)$$

直接树状数组维护后缀 $\max$ 优化 dp 即可，时间复杂度为 $O(n \log n)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define popcnt(x) __builtin_popcountll(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
#define lowbit(x) ((x) & (-(x)))
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
const int N = 1e6 + 10;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
            f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
    if(x < 0){
        putchar('-');
        x = -x;
    }
    if(x > 9)
        write(x / 10);
    putchar(x % 10 + '0');
}
ll ans;
int c, T, n;
int a[N], b[N];
bool vis[N];
namespace BIT{
    int a[N];
    inline void init(){
        for(int i = 1; i <= n; ++i)
          a[i] = 0;
    }
    inline void add(int x, int v){
        for(int i = x; i <= n; i += lowbit(i))
          a[i] += v;
    }
    inline int ask(int x){
        int sum = 0;
        for(int i = x; i; i -= lowbit(i))
          sum += a[i];
        return sum;
    }
};
int m = 0;
int h[N];
ll s[N], dp[N];
vector<pair<int, int>> V[N];
namespace Seg{
    const ll inf = 1e18;
    ll a[N];
    inline void init(){
        for(int i = 1; i <= m + 1; ++i)
          a[i] = -inf;
    }
    inline void add(int x, ll v){
        ++x;
        for(int i = x; i; i -= lowbit(i))
          a[i] = max(a[i], v);
    }
    inline ll askmx(int x){
        ++x;
        ll mx = -inf;
        for(int i = x; i <= m + 1; i += lowbit(i))
          mx = max(mx, a[i]);
        return mx;
    }
}
inline void solve(){
    ans = m = 0;
    n = read();
    for(int i = 1; i <= n; ++i)
      a[i] = read(), vis[i] = 0, V[i].clear();
    for(int i = 1; i <= n; ++i)
      b[i] = read();
    BIT::init();
    for(int num = 0, i = 1; i <= n; ++i){
        if(b[i] >= 0){
            vis[i] |= (BIT::ask(a[i]) != num);
            BIT::add(a[i], 1);
            ++num;
        }
    }
    BIT::init();
    for(int i = n; i >= 1; --i){
        if(b[i] >= 0){
            vis[i] |= (BIT::ask(a[i] - 1) > 0);
            BIT::add(a[i], 1);
        }
    }
    for(int i = 1; i <= n; ++i){
        if(vis[i]){
            ans += b[i];
            continue;
        }
        if(b[i] >= 0)
          h[++m] = i;
    }
    if(!m){
        write(ans);
        putchar('\n');
        return ;
    }
    for(int i = 1; i <= m; ++i){
        // cerr << h[i] << ' ' << a[h[i]] << ' ' << b[h[i]] << '\n'; 
        assert(a[h[i - 1]] <= a[h[i]]);
        s[i] = s[i - 1] + b[h[i]];
    }
    for(int i = 1; i <= n; ++i){
        if(b[i] >= 0)
          continue;
        int x = lower_bound(h + 1, h + m + 1, i) - (h + 1);
        int l = 1, r = x, L = x + 1;
        while(l <= r){
            int mid = (l + r) >> 1;
            if(a[h[mid]] > a[i]){
                L = mid;
                r = mid - 1;
            }
            else
              l = mid + 1;
        }
        int R = x;
        l = x + 1, r = m;
        while(l <= r){
            int mid = (l + r) >> 1;
            if(a[h[mid]] < a[i]){
                R = mid;
                l = mid + 1;
            }
            else
              r = mid - 1;
        }
        if(L <= R){
            // cerr << L << ' ' << R << ' ' << b[i] << '\n';
            V[R].push_back({L, b[i]});
        }
    }
    Seg::init();
    dp[0] = 0;
    Seg::add(0, 0);
    for(int i = 1; i <= m; ++i){
        dp[i] = dp[i - 1];
        for(auto t : V[i]){
            int l = t.fi, w = t.se;
            // cerr << "ask: " << l - 1 << ' ' << i - 1 << ' ' << Seg::askmx(1, l - 1, i - 1) << ' ' << s[i] << '\n';
            dp[i] = max(dp[i], s[i] + w + Seg::askmx(l - 1));
        }
        // cerr << i << ' ' << dp[i] << ' ' << dp[i] - s[i] << '\n';
        Seg::add(i, dp[i] - s[i]);
    }
    write(ans + dp[m]);
    putchar('\n');
}
int main(){
    c = read(), T = read();
    while(T--)
      solve();
    return 0;
}
```
