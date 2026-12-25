> 给出二进制串 $S$，对于每个 $k\in[1,n]$ 划分成 $k$ 个串，使得异或值最大。求最大异或值以及方案数，用题目给定方式输出结构。

首先，无论怎么异或，位数不变。因此若使异或最大，每次划分出的串长度尽量都为 $1$，剩下最长串。下面对 $k$ 的情况进行讨论。最大值的构造是容易的，下面讨论主要为计数方案。

若 $S$ 前导零个数 $t\ge k-1$，显然只能选首个 $1$ 的后缀，这部分的贡献就是 $\dbinom{t}{k-1}$，即首个 $1$ 前面有 $t$ 个可选择的空隙，在这些空隙选 $k-1$ 分成 $k$ 组的方案数。特别的，当 $k=n$ 时，方案为 $1$。另外，若串全零，那么空隙应该为 $t-1$ 个。

下面讨论更一般的情况，使异或最大必然已经固定位数为 $n-k+1$，只需后缀排序，容易找到对应 $k$ 的后缀，称其为**代表元**。根据贪心策略，仅有末位需要与其他进行异或，而异或取决于 $1$ 的数量，因此只需与代表元后缀匹配上前 $n-k$ 位即可（注意模运算的存在，因此要对异或计算特殊处理），**所有匹配的后缀都能作为答案**。这个过程实际上就是按照 $height$ 数组来合并，即对 $height_i=k$ 在 $len=\min(k+1,len_{sa_i},len_{sa_{i-1}})$ 处合并 $(sa_i,sa_{i-1})$，可以用并查集实现。

另外，在后缀排序时需要注意不要越界，否则你会收获很多发 RE。

::::info[Code]
```cpp
#include <vector>
#include <cstring>
#include <numeric>
#include <iostream>

using ll = long long;

using namespace std;

const int N = 6e6 + 10;
const ll  P = 998244353;

ll fac[N], ifac[N];
int sa[N], rk[N], ork[N], buc[N], id[N], ht[N];

struct DSU {
    vector <int> fa, siz;
    DSU (int n = 0) { fa.resize (n + 5); iota (fa.begin (), fa.end (), 0); siz.assign (n + 5, 1); }
    int find (int x) { return fa[x] == x ? x : fa[x] = find (fa[x]); }
    bool unite (int x, int y) { x = find (x), y = find (y); if (x == y) return false; if (siz[x] < siz[y]) swap (x, y); siz[x] += siz[y]; fa[y] = x; return true; }
};

ll qpow (ll base, ll k) {
    ll ret = 1;
    while (k) {
        if (k & 1) ret = ret * base % P;
        base = base * base % P;
        k >>= 1;
    }
    return ret;
}

void SA (string& s) {
    int m = 1 << 7, p = 0, n = s.size ();
    memset (buc, 0, m + 1 << 2);
    memset (sa, 0, n + 1 << 2);
    memset (rk, 0, n + 1 << 2);
    memset (ht, 0, n + 1 << 2);
    memset (id, 0, n + 1 << 2);
    memset (ork, 0, n + 1 << 2);
    s = ' ' + s;
    for (int i = 1; i <= n; i ++) buc[rk[i] = s[i]] ++;
    for (int i = 1; i <= m; i ++) buc[i] += buc[i - 1];
    for (int i = n; i; i --)      sa[ buc[ rk[i] ] -- ] = i;
    for (int w = 1; ; m = p, p = 0, w <<= 1) {
        for (int i = n - w + 1; i <= n; i ++) id[++ p] = i;
        for (int i = 1; i <= n; i ++)         if (sa[i] > w) id[++ p] = sa[i] - w;
        memset (buc, 0, m + 1 << 2);
        memcpy (ork, rk, n + 1 << 2);
        p = 0;
        for (int i = 1; i <= n; i ++) buc[ rk[i] ] ++;
        for (int i = 1; i <= m; i ++) buc[i] += buc[i - 1];
        for (int i = n; i; i --)      sa[ buc[ rk[ id[i] ] ] -- ] = id[i];
        for (int i = 1; i <= n; i ++) 
            if (ork[sa[i - 1]] == ork[sa[i]] && ((sa[i - 1] + w > n) ? 0 : ork[sa[i - 1] + w]) == ((sa[i] + w > n) ? 0 : ork[sa[i] + w])) rk[sa[i]] = p;
            else rk[sa[i]] = ++ p;
        if (p == n) break ;
    }
    for (int i = 1, k = 0; i <= n; i ++) {
        if (k) k --;
        while (s[i + k] == s[ sa[rk[i] - 1] + k ]) ++ k;
        ht[rk[i]] = k;
    }
}

int bel[N], ways[N]; 
ll val[N], pre[N], pw2[N], presum[N];
vector < pair <int, int> > unite[N];

ll comb (int n, int m) { if (n < m || n < 0 || m < 0) return 0ll; return fac[n] * ifac[m] % P * ifac[n - m] % P; }

void work () {
    string s; cin >> s;
    int n = s.size ();
    if (n == 1) {
        cout << s << " 1 " << s << " 1\n";
        return ;
    }
    SA (s);
    for (int i = 1; i <= n; i ++) pre[i] = (pre[i - 1] * 2ll + (s[i] - '0')) % P, presum[i] = presum[i - 1] + (s[i] == '1');
    int t = 1;
    for (; t <= n - 1; t ++) if (s[t] == '1') { t --; break ; }
    for (int i = n; i; i --) {
        int t = n - sa[i] + 1;
        while (t && !bel[t]) bel[t --] = sa[i];
    }
    for (int i = 2; i <= n; i ++) unite[min (ht[i] + 1, min (n - sa[i] + 1, n - sa[i - 1] + 1))].emplace_back (sa[i], sa[i - 1]); // 匹配的末位是由 1 数量决定，故直接匹配 l-1 位即可，即 ht[i]-1
    DSU dsu (n);

    auto getval = [&](int l, int r) { return (pre[r] - pre[l - 1] * pw2[r - l + 1] % P + P) % P; };

    for (int k = 1; k <= n; k ++) {
        int len = n - k + 1;
        val[k] = getval (bel[len], bel[len] + len - 1);
        if ((presum[n] - (presum[bel[len] + len - 1] - presum[bel[len] - 1]) & 1)) val[k] = (val[k] + (s[bel[len] + len - 1] == '0' ? 1 : -1) + P) % P; // 对异或的特殊处理
        for (const auto& [x, y] : unite[len]) dsu.unite (x, y);
        if (k == n) ways[k] = 1; 
        else if (t == n) ways[k] = comb (t - 1, k - 1);
        else if (t >= k - 1) ways[k] = comb (t, k - 1);
        else ways[k] = dsu.siz[ dsu.find (bel[len]) ];
    }
    
    ll A = 0, B = 0, C = 0, D = 0;
    for (int i = 1; i <= n; i ++) {
        A ^= val[i];
        B ^= ways[i];
        C ^= val[i] * i; 
        D ^= ways[i] * 1ll * i; 
    }
    cout << A << ' ' << B << ' ' << C << ' ' << D << "\n";

    for (int i = 1; i <= n + 1; i ++) bel[i] = 0, ways[i] = pre[i] = presum[i] = 0, unite[i].clear ();
}

int main (void) {

    int up = 3e6; fac[0] = 1; pw2[0] = 1;
    for (int i = 1; i <= up; i ++) pw2[i] = pw2[i - 1] * 2ll % P, fac[i] = fac[i - 1] * i % P;
    ifac[up] = qpow (fac[up], P - 2); for (int i = up - 1; ~i; i --) ifac[i] = ifac[i + 1] * (i + 1) % P;

    ios :: sync_with_stdio (false);
    cin.tie (nullptr), cout.tie (nullptr);
    int t; cin >> t;
    while (t --) work ();

    return 0;
}
```
::::
