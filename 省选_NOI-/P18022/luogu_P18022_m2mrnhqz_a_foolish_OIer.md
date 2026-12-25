有两种可能物品，考虑转化 $(A,B,C) \to (A-B,C)$，此时相当于预先所有都取 $B$，要转化恰好 $n$ 个 $A$。

对同编号的考虑，记编号 $x$ 有 $s$ 个可能的物品，价值从大到小分别为 $w_1,w_2,\ldots,w_k$，则转化了 $j$ 次的最大价值 $f(j)=\sum \limits_{i=1}^j w_i+\min(j,s-j) \cdot x$。

此时相当于要把这么多 $f$ 卷起来，直接做显然是不行的，考虑 $f$ 的性质。

由于 $w$ 从大到小排序，所以不考虑 $\min(j,s-j)\cdot x$ 这一项，差分序列 $h$ 是单调不降的，考虑算上这一项对差分序列 $h$ 的影响，显然是对一个前缀加 $x$，一个后缀减 $x$，差分的差分唯一变化的就是中间的项，此时还 $+2x$ 肯定保持单调不降。

于是所有 $f$ 的差分序列都是单调不降的，此时要求转化 $n$ 次的最大值，相当于取了 $n$ 个差分（要求每一个序列都从前面取），由于单调不降，于是直接从前取是符合贪心策略的，取最大的 $n$ 个差分就做完了。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define endl '\n'

const int N = 1e6 + 10;

int n,m,k;
int f[N],g[N];
vector <int> vv[N];

void solve(){
    cin >> n; m = n + n;
    int sum = 0,mx = 0;
    for (int i = 1 ; i <= m ; i++){
        int A,B,C;
        cin >> A >> B >> C;
        sum += B;
        vv[C].push_back(A - B);
        mx = max(mx,C);
    }
    for (int i = 1 ; i <= mx ; i++){
        if (vv[i].empty()) continue;
        sort(vv[i].begin(),vv[i].end());
        int sz = vv[i].size(); g[0] = 0;
        for (int j = 1 ; j <= sz ; j++){
            int now = vv[i].back(); vv[i].pop_back();
            g[j] = g[j - 1] + now;
        }
        for (int j = 0 ; j <= sz ; j++) g[j] += min(j,sz - j) * i;
        for (int j = 1 ; j <= sz ; j++) f[++k] = g[j] - g[j - 1];
    }
    sort(f + 1,f + k + 1,greater<int>());
    int ans = sum;
    for (int i = 1 ; i <= n ; i++) ans += f[i];
    cout << ans << endl;
}
signed main(){
    #ifndef ONLINE_JUDGE
        freopen("test.in","r",stdin);
        freopen("test.out","w",stdout);
    #endif
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    int T = 1; //cin >> T;
    while (T--) solve();
    return 0;
}
```
