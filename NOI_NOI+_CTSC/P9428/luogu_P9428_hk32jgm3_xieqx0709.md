### 题意
给你一棵树，树上有 $m$ 个特殊的节点。

你的终点是根节点，每一步你可以选择：
- 老老实实向上走一步。
- 跳到你到根节点路径上的第一个（即离你最近的）特殊节点，但有 $p$ 的概率失败。即有 $p$ 的概率那个特殊节点失效，然后视为你向上走一步。

求随机选择起点，到达根节点的最短期望时间。
### 思路
~~显然~~如果你就在特殊节点，那么你是没必要跳的（你有高达 $p$ 的概率不动），所以你选择向上走一步，最短时间期望加 $1$。

否则如果你上面有特殊节点你就尝试跳一跳。~~一下子可以走好多步呢喵！~~

当然你也有可能失败，但是你第一次失败了这个特殊节点也就失效了，下一次你可以尝试跳的更远。

设你到根节点的路上有 $cnt$ 个特殊节点，则你尝试跳，无论失败与否，对最短时间期望的影响都为 $0$。

但是如果你太非酋了，以 $p^{cnt}$ 的概率全失败了~~spider man喵~~，那么对最短时间期望的影响就为 $1 \times p^{cnt}$。

设 $dp_i$ 为从 $i$ 节点到 $1$ 的最短时间期望，$f_i$ 为 $i$ 点是否为特殊节点。

综上，若当前节点为 $u$，有儿子节点 $v$，则：
- 若 $f_i = 0$，有 $dp_v = dp_u + p^{cnt}$。
- 若 $f_i = 1$，有 $dp_v = dp_u + 1$。

最终答案即为所有节点的最短时间期望相加除以 $n$。

~~感觉不难，建议降蓝~~，具体实现见代码。
### 代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define ull unsigned long long
#define double long double
#define endl '\n'
#define pb push_back
#define gc getchar
#define is isdigit
#define dou(___) cout<<fixed<<setprecision(___)
#define use_rng mt19937 rng(time(0))
using namespace std;
const int inf=LLONG_MAX-1;

int n,m;
double p,dp[1000005],pre[1000005],ans;//pre是预处理p^i的
vector<int> e[1000005];
bool f[1000005];
inline void dfs(const int u,const int from,int cnt)
{
    for(auto v:e[u])
        if(v!=from)
        {
            if(f[u])dp[v]=dp[u]+1;
            else dp[v]=dp[u]+pre[cnt];
            dfs(v,u,cnt+f[u]);
        }
}

signed main(){
    ios_base::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>m>>p,dou(2),pre[0]=1;
    for(int i=1;i<=n;i++)
        pre[i]=pre[i-1]*p;
    for(int i=1,u,v;i<n;i++)
        cin>>u>>v,e[u].pb(v),e[v].pb(u);
    while(m--){int x;cin>>x,f[x]=1;}
    dfs(1,0,0);
    for(int i=1;i<=n;i++)
        ans+=dp[i];
    cout<<ans/n;
    return 0;
}
```
