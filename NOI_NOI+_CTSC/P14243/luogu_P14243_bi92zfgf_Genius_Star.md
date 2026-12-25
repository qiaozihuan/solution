挺好的题，特殊性质挺有启发性的。

### 思路：

先考虑异或一个数 $V$ 后的第 $k$ 小怎么做？显然从高到低位建 trie 维护，然后如果当且位 $V$ 是 $1$ 的话，那么显然作用是交换左右儿子，再新的 trie 上进行类似 trie 上二分的形式找到第 $k$ 小，具体的：

- 左儿子大小 $\ge k$，则在左边，当且位不贡献。

- 否则在右边，当前位贡献 $2^{dep}$。

单次 $O(\log V)$。

再考虑询问一个区间 $[l, r]$ 怎么做？如果 $[l, r]$ 在当且结点的位都相同，即 $r < 2^{dep}$ 或者 $l \ge 2^{dep}$ 时，那么当且点儿子是否交换是确定的，递归到确定的儿子中看作子问题解决即可。

否则，$[l, r]$ 中有些数当且位是 $1$ 有些是 $0$，可以拆分为 $[l, 2^{dep} - 1], [2^{dep}, r]$ 这两个区间然后分别递归下去（注意 $[2^{dep}, r]$ 递归下去是 $[0, r - 2^{dep}]$。

这样最坏是 $O(n \log V)$ 的。

考虑优化一手，你发现上面每次都是以 $2^{dep}$ 划开的，然后有经典 trick，可以把 $[l, r]$ 划分成 $\log V$ 段形如 $[a2^k, a(2^k + 1))$ 的段，而这种段的贡献，在 trie 上可以看作走到 $a$ 之后 $[0, 2^k)$ 取遍的答案。

而这个 $k$ 和它的层数 $dep$ 是相等的，所以可以提前预处理出来；具体的，对于每个点 $u$，维护 $f_{u, k}$ 表示 $u$ 子树内异或的数为 $[0, 2^{dep})$ 取满时第 $k$ 小的答案，转移是容易的，钦定当且位是 $0/1$ 看交不交换左右儿子，然后看 $k$ 和新左儿子的大小关系，如果在右边，则会造成 $f_{rson, k - siz_{lson}} + 2^{dep} \cdot 2^{dep}$ 的贡献，左边就是 $f_{lson, k}$。

预处理出来后，时间复杂度为 $O((n + q) \log V)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
#define popcnt(x) __builtin_popcount(x)
#define open(s1, s2) freopen(s1, "r", stdin), freopen(s2, "w", stdout);
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
const int N = 1e5 + 10, M = 60, mod = 998244353;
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
int n, q, l, r, k, rt, cnt = 1;
int ch[N * M][2], siz[N * M];
vector<int> f[N * M];
inline void ins(ll x){
    int p = rt;
    for(int i = 59; i >= 0; --i){
        int c = (x >> i) & 1;
        if(!ch[p][c])
          ch[p][c] = ++cnt;
        p = ch[p][c];
    }
    ++siz[p];
}
inline void build(int p, int dep = 59){
    int l = ch[p][0], r = ch[p][1];
    if(l)
      build(l, dep - 1);
    if(r)
      build(r, dep - 1);
    siz[p] += siz[l] + siz[r];
    for(int i = 0; i <= siz[p]; ++i)
      f[p].push_back(0);
    if(l || r){
        for(int i = 1; i <= siz[p]; ++i){
            if(i <= siz[l])
              f[p][i] = (f[p][i] + f[l][i]) % mod;
            else
              f[p][i] = (f[p][i] + (f[r][i - siz[l]] + ((1ll << dep) % mod) % mod * ((1ll << dep) % mod)) % mod) % mod;
            if(i <= siz[r])
              f[p][i] = (f[p][i] + f[r][i]) % mod;
            else
              f[p][i] = (f[p][i] + (f[l][i - siz[r]] + ((1ll << dep) % mod) % mod * ((1ll << dep) % mod)) % mod) % mod;
        }
        // for(int i = 1; i <= siz[p]; ++i)
        //   if(f[p][i])
        //     cerr << p << ' ' << i << ' ' << f[p][i] << '\n';
    }
}
inline int ask(int p, ll l, ll r, int k, int dep = 59){
    if(!p || dep == -1)
      return 0;
    if(l == 0 && r == (1ll << (dep + 1)) - 1)
      return f[p][k];
    // cerr << p << ' ' << l << ' ' << r << ' ' << k << ' ' << dep << '\n';
    int L = ch[p][0], R = ch[p][1];
    int sum = 0;
    if(l < (1ll << dep)){
        ll nl = l, nr = min(r, (1ll << dep) - 1);
        if(k <= siz[L])
          sum = (sum + ask(L, nl, nr, k, dep - 1)) % mod;
        else{
            // cerr << "??? " << p << ' ' << nl << ' ' << nr << ' ' << k << ' ' << dep << ' ' << siz[L] << '\n';
            sum = (sum + (1ll * ((1ll << dep) % mod) * ((nr - nl + 1) % mod) % mod + ask(R, nl, nr, k - siz[L], dep - 1)) % mod) % mod;
        }
    }
    if(r >= (1ll << dep)){
        ll nl = max(l, (1ll << dep)), nr = r;
        if(k <= siz[R])
          sum = (sum + ask(R, nl ^ (1ll << dep), nr ^ (1ll << dep), k, dep - 1)) % mod;
        else
          sum = (sum + (1ll * ((1ll << dep) % mod) * ((nr - nl + 1) % mod) % mod + ask(L, nl ^ (1ll << dep), nr ^ (1ll << dep), k - siz[R], dep - 1)) % mod) % mod;
    }
    return sum;
}
int main(){
    // freopen("cosmic.in", "r", stdin);
    // freopen("cosmic.out", "w", stdout);
    f[0].push_back(0);
    rt = 1;
    n = read(), q = read();
    for(int i = 1; i <= n; ++i){
        ll x = read();
        ins(x);
    }
    build(rt);
    // exit(0);
    while(q--){
        ll l = read(), r = read(), k = read();
        write(ask(rt, l, r, k));
        putchar('\n');
    }
	return 0;
}
```
