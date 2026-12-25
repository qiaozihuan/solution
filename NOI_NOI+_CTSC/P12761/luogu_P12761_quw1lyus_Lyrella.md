# 题解

简单计数题。

考虑第一问，直接我们将区间按照右端点排序贪心即可。

考虑第二问，我们首先可以离散化，把整个路线划分成若干段。我们先考虑一个暴力的 dp，设 $f_{i,j}$ 表示考虑了前 $i$ 段我们已经填了 $j$ 个点使得所有与前 $i$ 段有交的区间合法的方案数。转移是简单的，考虑当前段是否要填关键点，如果要那么就从一个 $f_{k,j-1}$ 转移过来再乘上当前段的长度；否则就继承前面的信息。这样的复杂度是 $\mathcal O(n^3)$ 的，你用一些简单的优化可以做到 $\mathcal O(n^2)$，但是这不重要。因为考虑到你的 dp 状态数已经是 $\mathcal O(n^2)$ 了，所以我们尝试干掉一维。

考虑到我们选择关键点的时候是贪心的，所以其实我们上面的 dp 中第二维有很多东西是无意义的，所以我们考虑一个新的 dp，设 $f_i$ 表示考虑了前 $i$ 段并且钦定必须填第 $i$ 段，在满足贪心填关键点且合法的情况下的方案数。

我们考虑转移，因为是按照贪心来进行 dp 的，所以我们的想法是从选择第 $i$ 个关键点转移到选择第 $i+1$ 个关键点，然后就有转移：
$$
f_i=\text{len}_i\sum f_j
$$
其中 $\text{len}_i$ 是当前段的长度，$f_j$ 是可以转移的段。接下来我们就只需要考虑哪些 $j$ 是合法的，然后就可以快速转移了。

注意到我们贪心求第一问的时候实际上每次选择的是关键点的右边界，因为我们是排序然后每次取没有被覆盖的区间的右端点。如果我们倒着做一遍那么我们就能得到每个关键点的左边界，那是不是就做完了？

其实不然。可以参考样例一的解释，就是说虽然一个关键点填的区间我们确定了，但是具体填到某个位置之后我们能够进行转移的区间可能不太一样。考虑一个区间在当前段的左边，那么我们就不能从这个区间的左边转移过来，因为这里我们会漏掉这个区间，就不满足全部覆盖的要求了。所以我们要处理出这个限制，显然这个东西是单调的，于是你就提前预处理出这个限制，然后正常扫一遍进行 dp，转移用单调队列维护即可。当然你也可以像我一样写一个树状数组，前提是你要天生自带小常数。时间复杂度 $\mathcal O(n\log n)$。

# 彩蛋

笔者在贪心求第一问进行排序的时候误将 $n$ 写成了离散化的 $m$ 并且大样例没测出来，最后成功 100->48。

# 代码

```cpp
/*
 * @Author: Nekopedia 
 * @Date: 2025-10-20 11:36:23 
 * @Last Modified by: Nekopedia
 * @Last Modified time: 2025-10-20 11:48:57
 */
#include <bits/stdc++.h>
#define ll long long
#define gc() (p1 == p2 and (p2 = (p1 = buf) + fread(buf, 1, S, stdin), p1 == p2) ? EOF : *p1++)
#define pc putchar
using namespace std;
const int N = 2e6 + 5, S = 1 << 22, p = 1e9 + 7, inf = 2e9;
const ll INF = 2e18;
char buf[S], *p1, *p2;
inline ll rd(){
    ll x = 0, f = 1; char c = gc();
    while(! isdigit(c)){if(c == '-')f = - f; c = gc();}
    while(isdigit(c)){x = (x << 3) + (x << 1) + (c ^ 48); c = gc();}
    return x * f;
}
inline void wt(ll x){
    if(x < 0)pc('-'), x = - x; static short st[20], top(0);
    do st[++top] = x % 10, x /= 10; while(x);
    while(top)pc(st[top--] ^ 48);
}
void fileio(const string &s){
    freopen((s + ".in").c_str(), "r", stdin);
    freopen((s + ".out").c_str(), "w", stdout);
}

inline int Add(int x, int y){return x - p + y >= 0 ? x - p + y : x + y;}
inline int Sub(int x, int y){return x < y ? x - y + p : x - y;}
inline int Mul(int x, int y){return 1ll * x * y % p;}
inline int Mo(ll x){return (x % p + p) % p;}
inline void ADD(int &x, int y){x = x - p + y >= 0 ? x - p + y : x + y;}
inline void SUB(int &x, int y){x = x < y ? x - y + p : x - y;}
inline void MUL(int &x, int y){x = 1ll * x * y % p;}
inline void MO(ll &x){x = (x % p + p) % p;}
inline int qmi(int x, int y){int s = 1; for(; y; y >>= 1, MUL(x, x))if(y & 1)MUL(s, x); return s;}
inline void exgcd(ll a, ll b, ll &x, ll &y){if(! b)return x = 1, y = 0, void(); exgcd(b, a % b, y, x); y -= a / b * x;}
inline int Inv(int q){ll x, y; exgcd(q, p, x, y); return MO(x), x;}
inline void Max(int &x, int y){if(x < y)x = y;}
inline void Min(int &x, int y){if(x > y)x = y;}

int n, L, m, pos[N], lm[N], rm[N], lq[N];
int tr[N], ma[N], f[N], len[N], ans1, ans2, id[N];
struct qay{int l, r;}a[N];

inline void mdf(int x, int y){for(; x <= m; x += x & - x)ADD(tr[x], y);}
inline int qry(int x){int s = 0; for(; x; x ^= x & - x)ADD(s, tr[x]); return s;}
inline int get(int l, int r){if(l > r)return 1; return Sub(qry(r), qry(l - 1));}

inline bool cmp1(qay a, qay b){return a.r == b.r ? a.l < b.l : a.r < b.r;}
inline bool cmp2(qay a, qay b){return a.l == b.l ? a.r > b.r : a.l > b.l;}

const string FileName = "detect";
signed main(){
    fileio(FileName);
    for(int T = rd(); T--; ){
        L = rd(), n = rd(); ans1 = m = 0;
        for(int i = 1, l, r; i <= n; ++i){
            l = rd(), r = rd();
            pos[++m] = l, pos[++m] = r;
            a[i] = {l, r};
        }
        sort(pos + 1, pos + 1 + m); pos[++m] = L + 1;
        m = unique(pos + 1, pos + 1 + m) - pos - 1;
        for(int i = 1; i <= m; ++i)ma[i] = tr[i] = lq[i] = 0;
        for(int i = 1; i < m; ++i)len[i] = pos[i + 1] - pos[i];
        for(int i = 1; i <= n; ++i){
            a[i].l = lower_bound(pos + 1, pos + 1 + m, a[i].l) - pos;
            a[i].r = lower_bound(pos + 1, pos + 1 + m, a[i].r) - pos;
            Max(ma[a[i].r], a[i].l);
        }
        for(int i = 1; i <= m; ++i)lq[i] = max(ma[i], lq[i - 1]);
        sort(a + 1, a + 1 + n, cmp1); int rr = 0;
        for(int i = 1; i <= n; ++i)if(rr <= a[i].l)rr = rm[++ans1] = a[i].r;
        ans1 = 0; sort(a + 1, a + 1 + n, cmp2); rr = L + 1;
        for(int i = 1; i <= n; ++i)if(rr >= a[i].r)rr = lm[++ans1] = a[i].l;
        reverse(lm + 1, lm + 1 + ans1);
        for(int i = 1; i <= m; ++i)id[i] = 0;
        for(int i = 1; i <= ans1; ++i)for(int j = lm[i]; j < rm[i]; ++j)id[j] = i;
        for(int i = 1; i <= m; ++i)if(id[i]){
            f[i] = Mul(get(max(lm[id[i] - 1], lq[i]), rm[id[i] - 1] - 1), len[i]);
            mdf(i, f[i]);
        }
        //
        // for(int i = 1; i <= ans1; ++i)wt(lm[i]), pc(' '), wt(rm[i]), pc('\n');
        // for(int i = 1; i < m; ++i)wt(id[i]), pc(' '); pc('\n');
        // for(int i = 1; i < m; ++i)wt(lq[i]), pc(' ');
        //
        ans2 = get(lm[ans1], rm[ans1] - 1); wt(ans1); pc(' '); wt(ans2); pc('\n');
    }
    return 0;
}
// 于是纵横万相穷通 也守心底灵通
// 合眼识得星沉地动 也岿然不动
// 敢令岁月乌有 逍遥长驻 敢归云间宿
// 遥祝远行人 有道不孤
```
