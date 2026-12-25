[题面传送门](https://www.luogu.com.cn/problem/P15446)

### 思路

首先注意题目要求的是最大化获胜概率下的期望代价，并且小 A 的决策可以根据当前局面而改变。

![](https://cdn.luogu.com.cn/upload/image_hosting/0kokttmu.png)

当图为上图时，我们考虑小 A 如果知道小 B 当前在的节点为 $1$，他会怎么决策。首先，$1$ 的儿子中有叶子节点，小 A 为了保证获胜概率，必然要前往 $2,3$ 其中一个节点。如果我们知道现在游戏没有结束，那么小 B 一定前往了 $4,5$ 其中之一。现在小 B 可能在 $4,5$ 两个节点，而这两个节点都有叶子节点作为儿子，那么此时小 A 若不用技能，只能从 $6,7$ 中随机一个前往，胜率降低至 $50\%$，因此小 A 此时一定使用技能。

由此我们可以发现，在当前根节点，最小的深度下存在大于 $1$ 个有叶子节点作为子节点的点时，小 A 会使用技能。然后以这一深度的节点作为新的根节点，就可以把这个问题划分为类似的子问题。

于是我们只要对于每次的根节点，从小到大遍历深度，判断这个深度是否需要使用技能即可。处理到叶子节点时，给答案加上到这个节点的概率乘上代价即可。复杂度 $\mathcal O(n)$。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
constexpr int N=1e6+6,mod=1e9+7;
int n,f[N],inv[N],dp[N],dep[N],fa[N],ct[N],rt[N];
vector<int>edge[N],pos[N];
bool v[N];
void dfs(int p,int fa){
    pos[dep[p]=dep[::fa[p]=fa]+1].push_back(p);
    for(int x:edge[p]){
        if(x==fa)continue;
        f[x]=1ll*f[p]*inv[edge[p].size()-(fa!=0)]%mod;
        dfs(x,p);
        if(edge[x].size()==1)v[p]=1;
    }
}
signed main(){
    clock_t _st=clock();
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=1,x,y;i<n;i++)cin>>x>>y,edge[x].push_back(y),edge[y].push_back(x);
    inv[1]=1;for(int i=2;i<=n;i++)inv[i]=1ll*(mod-mod/i)*inv[mod%i]%mod;
    f[1]=1,dfs(1,0);
    rt[1]=1;
    for(int i=2;i<=n;i++){
        for(int x:pos[i]){
            dp[x]=dp[rt[x]=rt[fa[x]]];
            if(v[x])ct[rt[x]]++;
        }
        for(int x:pos[i])if(edge[x].size()>1&&ct[rt[x]]>1)dp[x]++,rt[x]=x;
        for(int x:pos[i])if(v[x])ct[rt[fa[x]]]--;
    }
    int ans=0;
    for(int i=2;i<=n;i++)if(edge[i].size()==1)ans+=1ll*f[i]*dp[i]%mod,ans>=mod&&(ans-=mod);
    cout<<ans<<'\n';
    clock_t _ed=clock();
    cerr<<(_ed-_st)*1.0/CLOCKS_PER_SEC<<'\n';
    return 0;
}
```
