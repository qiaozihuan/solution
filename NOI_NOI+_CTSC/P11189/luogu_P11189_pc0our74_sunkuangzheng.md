$\textbf{Lemma 1}$：如果存在 $a_u > a_{fa_u}$ 则一定无解。

- Proof：设 $f_u$ 是 $u$ 这个点最终权值增加了多少，子树加、到根链减两种操作都会使得 $f_u \ge f_{fa_u}$。

以下称树合法，当且仅当 $\forall u \in [2,n],a_u \le a_{fa_u}$。

$\textbf{Lemma 2}$：如果树合法且 $a_1 \le 0$，则一定有解。
- Proof：直接从下往上把每个点的权值都变成其父亲即可。

结合以上两条观察，我们只需要用若干次 2 操作，在始终保证合法的情况下将根的权值减到非正数即有解。

不难注意到减法操作对合法性的影响是单调的，即多做一次链减只可能让树从合法变成不合法，而不可能让树从不合法变成合法。

考虑设计一个 DP，设 $dp_u$ 表示 $u$ 子树内最多进行的链减操作数是多少，则有解当且仅当 $dp_1 \ge a_1$。叶子节点有 $dp_u = \inf$。

$\textbf{Lemma 3}$：对于任意节点 $u$，做链减时会优先选择 $a_v$ 最大的儿子 $v$。
- Proof：调整法。

由于 $a_i$ 高达 $10^{12}$，暴力的每次选一条链减 $1$ 肯定不可取。考虑动态维护最大的 $a_v$ 集合 $S$，每次给这个集合里所有 $a_v$ 减 $1$。$S$ 发生变化有这几种可能情况：

- $a_v$ 减到了比不在 $S$ 中的 $a_v'$ 还小。
- $S$ 中的某个 $v$ 的 $dp_v$ 值不够减了。
- $a_u$ 的值不够减了。

用堆维护 $S$ 的 $dp$ 值，每次二分出减多少次会使得 $S$ 发生变化。$u$ 的每个儿子只会出入堆一次，故总的时间复杂度为 $\mathcal O(n \log n)$。

```cpp
/**
 *    author: sunkuangzheng
 *    created: 13.10.2024 15:14:54
**/
#include<bits/stdc++.h>
#ifdef DEBUG_LOCAL
#include <mydebug/debug.h>
#endif
using ll = long long;
const int N = 5e5+5;
const ll inf = 1e13;
using namespace std;
int T,n,fa[N],C; vector<int> g[N]; ll a[N],dp[N];
void dfs(int u){
    if(!g[u].size()) return dp[u] = inf,void();
    for(int v : g[u]) if(dfs(v),dp[v] == -inf) dp[u] = -inf;
    if(dp[u] == -inf) return ;
    sort(g[u].begin(),g[u].end(),[&](int x,int y){return a[x] > a[y];});
    if(a[g[u][0]] > a[u]) return dp[u] = -inf,void();
    int m = g[u].size(),ct = 1,p = 1; ll Mx = -inf,val = a[u],now = a[g[u][0]];
    priority_queue<ll,vector<ll>,greater<ll>> q; q.push(dp[g[u][0]]); ll tg = 0;
    while(ct){
        ll nxt = (p == m ? -inf : a[g[u][p]]); 
        ll l = 0,mx = max(Mx,nxt),r = val - mx;
        while(l <= r){
            ll mid = (l + r) / 2;
            auto ck = [&](ll x){return val - x  >= now - x / ct && (x + ct - 1) / ct <= q.top() - tg 
                && x <= val - mx && now - (x + ct - 1) / ct >= nxt;};
            if(ck(mid)) l = mid + 1; else r = mid - 1;
        }l --;
        if(l < ct){
            if(p != m && l == 0 && nxt == now) ct ++,q.push(dp[g[u][p]] + tg),p ++;
            else if(l == 0 && q.top() - tg == 0){
                Mx = max(Mx,now),q.pop(),ct --;
                if(ct == 0){
                    if(p != m) ct ++,q.push(dp[g[u][p]] + tg),now = a[g[u][p ++]];
                    else return ;
                }
            }else{
                ll sm = 0;
                while(q.size()) sm += q.top() - tg,q.pop();
                dp[u] += min(sm,l); return ;
            }
        }else{
            l = l / ct * ct;
            dp[u] += l,val -= l,tg += l / ct,now -= l / ct;
        }
    }
}void los(){
    cin >> n;
    for(int i = 1;i <= n;i ++) g[i].clear();
    for(int i = 2;i <= n; i++) cin >> fa[i],g[fa[i]].push_back(i);
    for(int i = 1;i <= n;i ++) cin >> a[i],dp[i] = 0;
    dfs(1);
    cout << (dp[1] < a[1] ? "Shuiniao\n" : "Huoyu\n");
    // printarr(1,n,dp);
}int main(){
    ios::sync_with_stdio(0),cin.tie(0);
    for(cin >> C >> T;T --;) los();
}
```
