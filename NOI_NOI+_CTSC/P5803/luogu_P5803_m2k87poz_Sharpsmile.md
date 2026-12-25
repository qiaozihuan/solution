# P5803 [SEERC2019] Tree Permutations 

模拟赛考的，猜性质选手赢麻了。找到这个题的原因是同学在主页上看到了大佬建议给这个题评难度的帖子点进去发现是模拟赛的原题。

## 题意 

有一颗以 $1$ 为根的有根树，对于点 $1<i\leq n$ ，其父亲是 $p_i\leq i-1$，和父亲之间边的权值是 $w_i\leq n-1$。现在给定了一个长度为 $2n-2$ 的数组 $b$，是把  打乱之后得到的。

定义一棵树是合法的，当且仅当这棵树的 $\{p_2,\cdots p_n,w_2,\cdots w_n\}$ 通过任意方式排列可以得到 $b$。

定义 $f_k$ 表示所有合法的树中，点 $n$ 的深度恰为 $k$（$1$ 的深度为 $0$），从 $n$ 到 $1$ 路径上边权和的最大值。

## 解法
不妨令 $cnt_i$ 为 $i$ 在 $b$ 中出现的次数，$pre_i$ 为 $cnt_i$ 的前缀和。

首先我们考虑确定 $p$ 长啥样。或者说我们不需要确定 $p$ 的全貌，我们只需要知道 $1-n$ 的链长成啥样即可。因为在选好这个链之后，$p$ 剩下的部分我们只需要贪心的取最小的一些即可。因为这样即可以尽量满足 $p_i\leq i-1$ 的性质，同时剩下用于赋边权的部分也可以尽量大。

同时因为 $p_i\leq i-1$，也就是每个点可以匹配上一个前缀，所以一个必要的要求就是 $pre_i\geq i$，此时我们贪心按照顺序依次取最小的即可，否则一定不行。

我们考虑如何取这个链，会发现这实际上就是相当于是选出若干点 $s_1,s_2,\cdots s_k,s_{k+1}$ ，满足 $s_1=1,s_{k+1}=n$ 然后使  $p_{s_i+1}=p_{s_i}$。

而我们这样 “跳跃” 着选择这些路径上的点，相对于贪心的取，显然是会影响到一些点的。具体的，我们选择 $s_i$ 之后，$(s_i,s_{i+1})$ 这部分的可以匹配的前缀中就会少一个，但是对 $s_{i+1}$ 之后没有影响。

那么通过全局来看，也就是所有没有被选择的点的选择会少一个。

这意味着所有满足 $pre_{i-1}={i-1}$ 的 $i$，都必须被选择，而剩下的只要满足 $cnt_i\not =0$ 也可以被选择（除了 $n$ 和 $1$，$n$ 因为不会被后面指向所以可以无视 $cnt$ 限制，$1$ 因为是根，如果没有 $1$ 显然全局无解）。

所以记 $l$ 为 $pre_{i-1}=i-1$ 的位置数量，$t$ 为 $pre_{i-1}>i-1,cnt_i>0$ 的数量，那么有且仅有 $k\in[l,l+t]$ 时有解。

再贪一下心，那些可以选择在不在链上的点，被选已经不会再影响 $n$ 深度为 $k$ 的树是否存在了。那么我们在加入这些点的时候从小到大加显然是最优的。

然后考虑维护边权，我们想要知道，现在剩下的元素中，最大的 $k$ 个的和。可以使用各种数据结构 $\log$ 解决。

但是考虑一个性质。就是我们的 $k$ 是递增的。我们维护一个指向当前用到的最小元素的指针，当前使用的元素个数 $ct$，答案 $now$，再开一个桶维护当前元素剩余的个数。

如果当前的元素个数不够，就移那个指针然后用桶维护一下每个位置能加多少直到够了为止。然后我们会发现需要删除一些元素。会发现删除的元素不重复且至少出现过一次，如果当前被删除的元素大于指针指向的，也就是他为 $now$ 做了贡献，就减掉他的一份贡献的同时，$ct-\rightarrow ct-1$，然后继续更新即可。

这样均摊复杂度就是线性的，现在是最优解。

赛时代码很丑陋。

```cpp
//#include<bits/stdc++.h>
#include <iostream>
#include <cstdio>
#include <math.h>
#include <algorithm>
#include <istream>
#include <string>
#include <queue>
#include <deque>
#include <random>
#include <stack>
#include <set>
#include <string.h>
#include <map>
#include <unordered_map>
#include <sstream>
#include <bitset>
#include <fstream>
#include <climits>
#include <time.h>
using namespace std;
//#pragma GCC optimize(3)
//#pragma GCC optimize("Ofast")

//#include "atcoder/all"
// using namespace atcoder;

#define endl "\n"
#define int long long
#define double long double
#define pii pair<int, int>
#define p1(x) (x).first
#define p2(x) (x).second
#define lc(x) ((x) << 1)
#define rc(x) ((x) << 1 | 1)
#define i128 __int128_t
int n;
int cnt[100030];
int sc[100030];
bool vis[100030];
int NOW;
vector<int> T;
int ct = 0;
int lim;
int res = 0;
inline void upd() {
    while (ct) {
        if (!cnt[lim])
            lim--;
        int t = min(ct, cnt[lim]);
        cnt[lim] -= t;
        ct -= t;
        res += t * lim;
    }
}
inline void slv() {
    cin >> n;
    lim = n;
    vector<int> E;
    for (int i = 1; i <= 2 * n - 2; i++) {
        int x;
        cin >> x;
        cnt[x]++;
        sc[x]++;
    }
    E.push_back(1);
    NOW = 1;
    for (int i = 1; i < n; i++) {
        sc[i] += sc[i - 1];
        if (sc[i] == i)
            E.push_back(i + 1), vis[i + 1] = 1, cnt[i + 1]--, NOW++;
        else if (sc[i] < i) {
            for (int i = 1; i <= n - 1; i++) cout << -1 << " ";
            return;
        }
    }
    E.push_back(n);
    int lst = 1;
    for (int x : E) {
        for (int i = lst + 1; i < x; i++)
            if (cnt[i])
                T.push_back(i);
        lst = x;
    }
    auto it = T.begin();
    ct = NOW;
    for (int i = 1; i <= n - 1; i++) {
        if (NOW < i && it != T.end()) {
            NOW++, vis[*it] = 1;
            ct++;
            if (!cnt[*it])
                ct++, res -= *it;
            else
                cnt[*it]--;
            it++;
        }
        if (NOW != i)
            cout << -1 << " ";
        else {
            upd();
            cout << res << " ";
        }
    }
}

signed main() {
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    // freopen("serialize.in", "r", stdin);
    // freopen("serialize.out", "w", stdout);
    slv();
    cout.flush();
    return 0;
}
/*
 */
```
