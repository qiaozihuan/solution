先考虑如何判定两个人可以同时胜利，如果两人的怪物清单 $A, B$ 无交，那么一定无法同时胜利。否则我可以挑选出一个 $x\in A\cap B$，并提前走完 $(A\cup B)\setminus x$ 的洞穴，再走到 $x$，就能使两人同时胜利。为了不出现二者有交就能同时胜利的情况，我们必须再构造出另一个人的怪物清单 $C$，满足 $C\subseteq (A\cup B)\setminus x$。

因此可以发现，并不是更小的 $n$ 就越容易构造，而是需要满足某种特定的数量关系。

上述思路是从每个人获得的怪物集合角度来编码每个人的，我们考虑其反面，也就是从每个人缺失怪物的角度来编码。通过手模每个人怪物清单更小的情况后，可以发现一组满足特定条件的构造策略：对于 **大小为 $\bm n$ 的怪物清单**，我可以通过 $n + 1$ 个怪物，在前 $n$ 步内 **区分 $\bm{n+1}$ 个不同的人**。原因在于，考虑怪物构成的集合 $S, |S| = n + 1$，其所有大小为 $n$ 的子集 $S'\subsetneq S$ 一共有 $\binom{n+1}{n} = n+1$ 种。而在前 $n$ 步里，一定会遇到 $n$ 个不同的怪物，而这必然对应着一个确定的 $S'$，也就可以唯一确定一个人。

有了最基础的构造方法，我们尝试将这种基础方法运用一些常见技巧进行拓展，例如 **分组构造法**。将前 $n$ 步遇到的怪物替换为一组大小为 $k$ 的怪物，一组怪物被遇到，当且仅当其中所有的怪物均被遇到。而假设我们分了 $d$ 个组，那么我们让每个人都从中挑出 $\dfrac{12}{k}$ 组，就能用 $d\cdot k$ 个怪物来区分 **恰好** $\binom{d}{\frac{12}{k}}$ 个人了。

该构造需要满足的限制是 $d\cdot k \le 50, k \mid 12$，容易发现随便取一个数就能区分超过五十个人，例如 $d = 12, k = 4$ 可以区分 $220$ 个人，但是这并不是“恰好满足”，如果一个 $n$ 无法被这样表示成组合数的形式，那么他还是无法被构造。


注意到我们这个构造是可以进行拼接的，例如用 $a\cdot b$ 和 $c\cdot d$ 的分组区分不同人的时候，只需要保证每组内 $k\mid 12$，且 $\sum d\cdot k \le 50$ 就能满足要求。于是可以想到利用背包 DP 来具体求出这样一组拼接的方案，再进行构造即可。

打表后容易发现背包能够表示每一个 $\le 50$ 的 $n$，因此构造的正确性有保证。

```cpp
#include <bits/stdc++.h>
#include <bits/extc++.h>
#define fi first
#define se second
#define eb(x) emplace_back(x)
#define pb(x) push_back(x)
#define lc(x) (tr[x].ls)
#define rc(x) (tr[x].rs)
using namespace std;
using namespace __gnu_pbds;
typedef long long ll;
typedef unsigned long long ull;
typedef unsigned int uint;
typedef long double ldb;
typedef __int128 i128;
using pi = pair<int, int>;
const int N = 55;
int n, spos[N];
pi frm[N][N];

ll C(int n, int m) {
    ll res = 1;
    for(int i = 1; i <= m; i++) {
        res = (res * (n - i + 1) / i);
        if(res >= 1e9) return -1;
    }
    return res;
}

void init() {
    for(int i = 0; i < N; i++) {
        for(int j = 0; j < N; j++) {
            frm[i][j] = {-1, -1};
        }
    }
    frm[0][0] = {0, 0};
    for(int k = 1; k <= 12; k++) {
        if(12 % k) continue;
        for(int d = 1; d * k <= 50; d++) {
            ll diff = C(d, 12 / k);
            if(diff == -1) continue;
            for(int i = 0; i + d * k <= 50; i++) {
                for(int j = 0; j + diff <= 50; j++) {
                    if(frm[i][j].fi == -1) continue;
                    if(frm[i + d * k][j + diff].fi != -1) continue;
                    frm[i + d * k][j + diff] = {d, k};                    
                }
            }
        }
    }

    for(int j = 0; j <= 50; j++) {
        for(int i = 0; i <= 50; i++) {
            if(frm[i][j].fi != -1) {
                spos[j] = i;
                break;
            }
        }
    }
}

vector<pi> group;
int idx = 0;

void construct(int d, int k) {
    vector<int> bel[N];
    for(int i = 0; i < d * k; i++) {
        bel[i / k].push_back(idx++);
    }
    int c = 12 / k;
    for(int i = 0; i < (1 << d); i++) {
        if(__builtin_popcount(i) != c) continue;
        for(int j = 0; j < d; j++) {
            if((i >> j) & 1) {
                for(auto itm : bel[j]) {
                    cout << itm << " ";
                }
            }
        }
        cout << "\n";
    }
}

int main()
{
    //freopen("sample.in", "r", stdin);
    //freopen("sample.out", "w", stdout);
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    init();
    cin >> n;
    int curi = spos[n], curj = n;
    while(curj > 0) {
        int d = frm[curi][curj].fi, k = frm[curi][curj].se;
        group.push_back({d, k});
        int diff = C(d, 12 / k);
        curi -= d * k;
        curj -= diff;
    }

    for(auto itm : group) {
        construct(itm.fi, itm.se);
    }

    return 0;
}
```
