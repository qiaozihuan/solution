看不明白 $n \leq 30000$ 是何意味。

下文记 $prea_i$ 为原文 $a_i$ 的前缀和。$preb_i$ 和 $prec_i$ 类似。

看到第 $k$ 小套路地想到二分，转为计算有多少个小于等于 $v$。如果 $[x, x + r - 1] \cap [y, y + r - 1] \neq \emptyset$，那么 $(x, y)$ 的贡献就是 $f_{x, y} = prea_{x - 1} + preb_{y - 1} - preb_{x - 1} + prec_{x + r - 1} - prec_{y - 1} + preb_{y + r - 1} - preb_{x + r - 1} + prea_n - prea_{y + r - 1}$，否则就是 $g_{x, y} = prea_{x - 1} + preb_{x + r - 1} - preb_{x - 1} + prea_{y - 1} - prea_{x + r - 1} + preb_{y + r - 1} - preb_{y - 1} + prea_n - prea_{y + r - 1}$。我们发现这些项要么只和 $x$ 相关，要么只和 $y$ 相关，所以枚举 $x$，能使得 $(x, y)$ 贡献小于等于 $v$ 的 $y$ 满足以下二者之一

+ $\begin{cases}
y \in [x, x + r - 1]\\
f_{x, y} \leq v\\
\end{cases}$
+ $\begin{cases}
y \notin [x, x + r - 1]\\
g_{x, y} \leq v\\
\end{cases}$

这就是二维偏序，树状数组维护一下第二维即可，时间复杂度 $\mathcal{O}(n\log n\log V)$。

Code：
```cpp
#include<bits/stdc++.h>
#define mem(a, v) memset(a, v, sizeof(a))

using namespace std;

namespace IO{
    #define SIZ (1 << 18)
    char ibuf[SIZ], *p1 = nullptr, *p2 = nullptr;
    #define gc() (p1 == p2 && (p2 = (p1 = ibuf) + fread(ibuf, 1, SIZ, stdin), p1 == p2) ? EOF : *p1++)
    template <typename tp>
    void rd(tp &x){
        x = 0;
        int f = 1;
        char c = gc();
        for (;!isdigit(c); c == '-' && (f = -1), c = gc());
        for (;isdigit(c); x = x * 10 + (c ^ 48), c = gc());
        x *= f;
    }
    template <typename tp, typename... Arg>
    inline void rd(tp &x, Arg &...args){
        rd(x), rd(args...);
    }
    char obuf[SIZ], *p3 = obuf;
    inline void flush(){
        fwrite(obuf, 1, p3 - obuf, stdout), p3 = obuf;
    }
    inline void pc(const char c){
        p3 - obuf == SIZ && (flush(), 1538), *p3++ = c;
    }
    template <typename tp>
    void prt(tp x, char ed = '\n'){
        x < 0 && (pc('-'), x = -x);
        static char stk[40];
        int stkp = 0;
        do{
            stk[stkp] = char(x % 10), x /= 10, ++stkp;
        } while (x);
        while (stkp){
            pc(char(stk[--stkp] + '0'));
        }
        pc(ed);
    }
    #undef gc
    #undef SIZ
}

using namespace IO;

const int maxn = 30000 + 10;

int n, m, k;
long long a[maxn], b[maxn], c[maxn], val1[maxn], val2[maxn], v1[maxn], v2[maxn];
vector<long long> tmp1, tmp2;

struct{
    int tree[maxn];
    inline int lbw(int x){
        return x & -x;
    }
    inline void add(int x, int k){
        for (;x <= n; tree[x] += k, x += lbw(x));
    }
    inline int query(int x){
        int res = 0;
        for (;x; res += tree[x], x -= lbw(x));
        return res;
    }
} tr[2];

inline int pos1(long long x){
    return upper_bound(tmp1.begin(), tmp1.end(), x) - tmp1.begin();
}

inline int pos2(long long x){
    return upper_bound(tmp2.begin(), tmp2.end(), x) - tmp2.begin();
}

inline bool check(long long x){
    mem(tr[0].tree, 0), mem(tr[1].tree, 0);
    for (int i = 2; i <= m && i + m - 1 <= n; i++){
        tr[0].add(val1[i], 1);
    }
    for (int i = m + 1; i + m - 1 <= n; i++){
        tr[1].add(val2[i], 1);
    }
    int sum = 0;
    for (int l = 1; l + m - 1 <= n; l++){
        const int r = l + m - 1, p1 = pos1(x - v1[l]), p2 = pos2(x - v2[l]);
        sum += tr[0].query(p1) + tr[1].query(p2), l + 1 + m - 1 <= n && (tr[0].add(val1[l + 1], -1), 1538), r + 1 + m - 1 <= n && (tr[0].add(val1[r + 1], 1), tr[1].add(val2[r + 1], -1), 1538);
    }
    return sum >= k;
}

int main(){
    rd(n, m, k);
    for (int i = 1; i <= n; i++){
        rd(a[i]), a[i] += a[i - 1];
    }
    for (int i = 1; i <= n; i++){
        rd(b[i]), b[i] += b[i - 1];
    }
    for (int i = 1; i <= n; i++){
        rd(c[i]), c[i] += c[i - 1];
    }
    for (int l = 1; l + m - 1 <= n; l++){
        const int r = l + m - 1;
        val1[l] = b[l - 1] - c[l - 1] + b[r] - a[r], val2[l] = a[l - 1] + b[r] - b[l - 1] - a[r], tmp1.push_back(val1[l]), tmp2.push_back(val2[l]);
        v1[l] = a[n] + a[l - 1] - b[l - 1] + c[r] - b[r], v2[l] = a[n] + a[l - 1] + b[r] - b[l - 1] - a[r];
    }
    sort(tmp1.begin(), tmp1.end()), tmp1.erase(unique(tmp1.begin(), tmp1.end()), tmp1.end());
    sort(tmp2.begin(), tmp2.end()), tmp2.erase(unique(tmp2.begin(), tmp2.end()), tmp2.end());
    for (int i = 1; i + m - 1 <= n; i++){
        val1[i] = pos1(val1[i]), val2[i] = pos2(val2[i]);
    }
    long long l = 0, r = 1e18;
    while (l < r){
        const long long mid = l + r >> 1;
        check(mid) ? r = mid : l = mid + 1;
    }
    prt(l), flush();

return 0;
}
```
