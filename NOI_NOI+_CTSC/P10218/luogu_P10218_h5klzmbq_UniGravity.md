## Solution P10218 [省选联考 2024] 魔法手杖
### 前言
本人水平有限，考试时只想出来了最简单的暴力。本篇题解参考了[Liuxizai](https://liuxizai.ac.cn/archives/solution-lg10218.html)和[AC_Evil](https://www.luogu.com.cn/article/rl47y9yv)的题解，在此表示非常感谢。

本篇题解旨在将 Trie 树上贪心的过程讲的更加清楚。

### 做法
对于异或，可以想到使用 01Trie。

01Trie 有一个思想就是逐位确定答案的值，可以从这个角度思考，考虑求出 $val(S,x)$ 的每一位值。

发现一个性质，$a\oplus b\le a+b$。

首先判断掉特殊情况，对于 $\sum_ib_i\le m$ 显然可以全部选择，答案即为 $\min\{a_i\}+2^k-1$，因为此时 $x$ 越大越好。

接下来考虑在 01Trie 上贪心。记节点 $u$ 的子树中 $a$ 的最小值为 $mina_u$，$b$ 的和为 $sumb_u$。因为求和时只与 $a$ 的最小值有关，计算代价时与 $b$ 的和有关。

我们设计这样一个函数 $\text{dfs}(idx,dep,amin,bsum,x,ans)$ 表示节点为 $idx$，$dep$ 为当前位，$amin$ 表示按加法计算的 $a$ 的最小值，$bsum$ 表示花费的代价，即按加法计算的 $b$ 的值，$x$ 和 $ans$ 是需要贪心求出的答案。

贪心分为以下几种情况：
- 因为要求最大的答案，所以首先判断 $ans$ 的第 $dep$ 位是否能为 $1$，如果则一定要为 $1$。如果为 $1$，则左右子树必须有一个为加法运算，否则异或无法使得二者的第 $dep$ 位均为 $1$。
  - 假设左子树是加法运算，首先需要保证代价在范围内，即 $bsum+sumb_{ls}\le m$。接下来判断是否能满足 $a_i+x\ge ans$ 的条件，因为优先保证条件满足，所以对于这个式子我们需要让 $x$ 尽量大，$ans$ 尽量小。那么 $x$ 的小于 $dep$ 的非确定位则全部置为 $1$，$ans$ 的非确定位置为 $0$。判断条件即为 $\min\{amin,mina_{ls}\}+(x\mid (2^k-1))\ge(ans\mid 2^k)$。那么 $amin$ 更新为 $\min\{amin,mina_{ls}\}$，$ans$ 变为 $ans\mid2^k$。
  - 假设右子树是加法运算，则条件与上述类似，需要注意的是 $x$ 的第 $dep$ 位需要是 1，因为要使得左子树的异或值大于 $ans$。判断条件变为 $\min\{amin,mina_{ls}\}+(x\mid2^k\mid (2^k-1))\ge(ans\mid 2^k)$。
- 否则确定了 $ans$ 这位为 $0$，直接对左右子树分别考虑。
  - $x$ 的第 $dep$ 位为 $0$，此时右子树这一位均为 $1$，均大于等于 $ans$，对答案没有贡献。只需调用 $\text{dfs}(ls,dep-1,amin,bsum,x,ans)$。
  - 否则同理，左子树对答案没有贡献，调用 $\text{dfs}(rs,dep-1,amin,bsum,x\mid2^k,ans)$，注意 $x$ 的值有发生变化。
  
至此这题已全部讲述完毕，时间复杂度是 $O(\sum nk)$，具体细节可以见代码。

### 代码
注意 `__int128` 的运算，同时记得给 $mina_0$ 赋值为 INF。
```cpp
#include <bits/stdc++.h>
#define ll __int128
#define int long long
using namespace std;
inline ll read() {
    ll x = 0, f = 1;
    char c = getchar();
    while (c < '0' || '9' < c) {
        if (c == '-') f = -1;
        c = getchar();
    }
    while ('0' <= c && c <= '9') {
        x = x * 10 + (ll)(c - '0');
        c = getchar();
    }
    return x * f;
}
inline void write(ll x) {
    if (x < 0) {
        putchar('-');
        x = -x;
    }
    if (x > 9) write(x / 10);
    putchar(x % 10 + '0');
}

const int N = 500005, M = 12000005;
const ll INF = ((ll)1) << ((ll)120);

int n, m, k;
int b[N], ch[M][2], tot, sumb[M];
ll a[N], mina[M], mainans;

inline int add() {
    tot++;
    ch[tot][0] = ch[tot][1] = 0;
    mina[tot] = (ll)1 << k;
    sumb[tot] = 0;
    return tot;
}

inline void insert(ll a, int b) {
    int pos = 1, c;
    mina[pos] = min(mina[pos], a);
    sumb[pos] += b;
    for (int i = k - 1; ~i; i--) {
        c = a >> i & 1;
        if (ch[pos][c] == 0) ch[pos][c] = add();
        pos = ch[pos][c];
        mina[pos] = min(mina[pos], a);
        sumb[pos] += b;
    }
}

inline void solve(int pos, int dep, ll amin, int bsum, ll x, ll ans) {
    if (dep == -1) {
        mainans = max(mainans, ans);
        return;
    }
    ll base = (ll)1 << dep, all = base - 1;
    if (!pos) {
        mainans = max(mainans, amin + (x | all | base));
        return;
    }

    bool f = false; // ans can be 1
    if (bsum + sumb[ch[pos][0]] <= m && min(amin, mina[ch[pos][0]]) + (x | all) >= (ans | base)) {
        solve(ch[pos][1], dep - 1, min(amin, mina[ch[pos][0]]), bsum + sumb[ch[pos][0]], x, ans | base);
        f = true;
    }
    if (bsum + sumb[ch[pos][1]] <= m && min(amin, mina[ch[pos][1]]) + (x | all | base) >= (ans | base)) {
        solve(ch[pos][0], dep - 1, min(amin, mina[ch[pos][1]]), bsum + sumb[ch[pos][1]], x | base, ans | base);
        f = true;
    }
    if (f) return;
    solve(ch[pos][0], dep - 1, amin, bsum, x, ans);
    solve(ch[pos][1], dep - 1, amin, bsum, x | base, ans);
}

inline void work() {
    scanf("%lld %lld %lld", &n, &m, &k);
    ll maxa = (ll)1 << k;
    for (int i = 1; i <= n; i++) {
        a[i] = read();
    }
    for (int i = 1; i <= n; i++) {
        scanf("%lld", &b[i]);
    }
    mainans = 0;
    tot = 0;
    add();
    mina[0] = maxa;
    for (int i = 1; i <= n; i++) insert(a[i], b[i]);
    if (sumb[1] <= m) { // special test
        write(mina[1] + maxa - 1);
        putchar('\n');
        return;
    }
    solve(1, k - 1, maxa, 0, 0, 0);
    write(mainans);
    putchar('\n');
}

signed main() {
    //freopen("xor2.in", "r", stdin);
    //freopen("xor.out", "w", stdout);
    int c, T;
    scanf("%lld %lld", &c, &T);
    while (T--) work();   
    return 0;
}
```
