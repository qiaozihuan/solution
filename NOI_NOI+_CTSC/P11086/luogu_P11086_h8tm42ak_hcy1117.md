## 前言
模拟赛考了这道，场上只会写 $ O(nm) $ 暴力，对着题解瞪了一下午终于看懂了。

这篇题解主要是写给和我一样不懂的人看的证明。

## 思路
#### 暴力
考虑直接 minmax 对抗，记 $ dp_{i,j,0/1}$ 表示第 $i$ 行 $j$ 列是否为先手的答案。转移即：
$$
 dp_{i,j,0} = \min(dp_{i+1,j,1},dp_{i,j+1,1});
$$
$$
 dp_{i,j,1} = \max(dp_{i+1,j,0},dp_{i,j+1,0});
$$

#### 正解

发现对于 ` i - j & 1 ` 相同的位置操作的人都一样，可以分两次求，将最后一位去掉。

对于 `i - j & 1 = 0` 的位置转移变成

$\begin{aligned}
dp_{i,j} = \min(dp_{i+1,j},dp_{i,j+1}) \\         =\min(\max(dp_{i+1,j+1},dp_{i+2,j}),\max(dp_{i+1,j+1},dp_{i,j+2})) \\   
= \max(dp_{i+1,j+1},\min(dp_{i+2,j},dp_{i,j+2}))
\end{aligned}$

我们打表发现一条对角线上有很多连续的相同的值，这正是本题的重要结论（能想到的人真是天才，蒟蒻再此膜拜）：对于一个点 $(i,j)$ 如果其两步内都没有洞，那么 $dp_{i,j} = dp_{i+1,j+1}$。接下来是以我的理解的证明：

- 首先有一个很好证的是 $dp_{i,j}$ 肯定不优于 $dp_{i+1,j+1}$，由转移式子可以看出。
- 接下来要证的就是 $dp_{i,j}$ 不劣与 $dp_{i+1,j+1}$，考虑反证法。
  
  我们记 $(i,j)$ 所在对角线上，它后面的第一个两步内有洞的点为 $(x,y)$，那么按照结论则有 

   $$
    dp_{i,j} = dp_{i+1,j+1} = …… = dp_{x,y}
   $$
    
  首先如果存在更劣的，显然从 $(i,j)$ 不管向下走，还是向右走都有一个更劣的，两者情况是相同的，我们以向右走为例。
 
  1. 因为 $(i,j)$ 两步内无洞，所以在他走出的这两步中不会遇到洞，也就是说不会走到 $(i+1,j+1)$ 考虑不到的洞。

  1. $(i,j)$ 走到的那个更劣的洞不会在 $(x,y)$ 后面和下面，这样的话它会转移到 $dp_{x,y}$，结论就成立了。
  1. 他们不会碰到或越过 $(i,j)$ 所在对角线，假设在对角线上碰到 $(u,v)$，按照上一条则有 $u < x , v< y$，所以 $dp_{u,v} = dp_{x,y}$。
  1. 洞不会在 $(i,j)$ 的对角线的上两条对角线上，这里我们根据第二条，只考虑在 $(x,y)$ 左上方。
     
      - 先说在它上面的第一条对角线。如果有一个 $(u,v)$ 是洞，则它旁边的 $(u,v-1)$ 两步之内有洞，而 $(u,v-1)$ 恰在 $(i,j)$ 的对角线上，且 $u < x,v-1 < y$。故与原来的条件相违背。
     - 同理考虑上面第二条对角线。对于一个洞 $(u,v)$ 会导致 $(u,v-2)$ 两部内有洞，而它也在 $(i,j)$ 对角线上。

   接下来根据上面四条约定，我们可以发现先手有一个策略。根据上方描述的前两步他先走到了 $(i,j+2)$,在 $(i,j)$ 上两条对角线，这时先手在向下走，走到了 $(i,j)$ 上一条对角线，后手只能向右走回到上两条对角线。于是他们两只会在这两条对角线来回走，在走到 $(x,y)$ 后面之前都不会碰到洞，故 $dp_{i,j}$ 不劣与 $dp_{x,y}$，即不劣与 $dp_{i+1,j+1}$。

于是证明完毕，$dp_{i,j} = dp_{i+1,j+1}$。

接下来我们知道这条结论后发现只有两步内有坑的地方才会被影响，所以我们只取出这些地方，并按 $x,y$ 排序（保证转移顺序）进行 dp。注意到我多次提到**对角线**，我们以所在对角线即 $i-j$ 为下标进行转移,以先手为例。

$$
dp_{i-j} = \min(dp_{i-j-1},dp_{i-j+1});
$$

其实这就是一开始的式子的转化。

考虑如何统计答案。我们对于每条对于每条对角线记录上一次进行转移的位置的横坐标 $lst$，则 

$$
ans = ans + (lst - x) \times dp_{x-y};
$$

最后在统计下到对角线开头的点的答案就行了。
## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define pii pair<int,int>
using namespace std;
const int INF = 1e9 + 1;
const int mod = 998244353;
inline void add(int &x,int y){
    x += y;
    x = x >= mod ? x - mod : x < 0 ? x + mod : x;
}
int n,m,k;
map<pii,int> val;
map<pii,bool> vis;
vector<pii> ve;
map<int,int> dp,lst;
int ans;
inline void solve(bool o){
    dp.clear(),lst.clear();
    for(auto [x,y] : ve){
        int id = x - y;
        if((id & 1) == o  && lst.count(id))
            add(ans,(lst[id] - x) * dp[id] % mod);
        if(val.count({x,y})) dp[id] = val[{x,y}];
        else {
            int a = dp.count(id-1) ? dp[id-1] : 0;
            int b = dp.count(id+1) ? dp[id+1] : 0;
            dp[id] = (id & 1) == o ? min(a,b) : max(a,b); 
        }
        lst[id] = x;
    }
    for(auto [fi,se] : dp)
        if((fi & 1) == o)
            add(ans,min(lst[fi],lst[fi] - fi)/*这里是在求min(x,y)*/ * se % mod); 
    return ;
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin >> n >> m >> k;
    for(int i = 1;i <= k;i++){
        int x,y,v;
        cin >> x >> y >> v;
        val[{x,y}] = v;
        for(int dx = 0;dx <= 2;dx++){
            for(int dy = 0;dx + dy <= 2;dy++){
                int u = x - dx,v = y - dy;
                if(u < 1 || v < 1 || vis.count({u,v})) continue;
                vis[{u,v}] = 1,ve.push_back({u,v}); 
            }
        }
    }   
    sort(ve.begin(),ve.end(),[&](pii x,pii y){ return x > y; });
    solve(0),solve(1);
    cout << ans << "\n";
    return 0;
}
```
