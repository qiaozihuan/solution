逆天不能复合，细节转化为“深度”。

本文均用女方去匹配男方来统计答案。

条件给出不存在满足 $L_i < L_j < R_i < R_j$ 的情况，把 $[L,R]$ 看成区间，就是说不存在区间相交的情况。将区间包含关系转化为图，每个区间为一个节点，以大的区间为父亲，被包含的区间为儿子，则这个图为一个森林。又因为匹配时男方要在左边，女方要在右边，所以每个人只能在自己的树内匹配，森林里每个树答案独立，相乘即为总答案。

现在我们将目光转移到每棵树里来。我们注意到加上“禁止复合”这一条件后答案很难统计，考虑先去掉这一条件，然后利用容斥原理来统计答案。记根节点的深度为 1，若能复合，则节点 $u$ 的可选方案数为其深度 $dep_u$。这是因为深度代表了该节点的女生左边有多少个可匹配的男生。该树的答案即为 $\prod_{u\in T} dep_u $。现在钦定树中在集合 $S$ 中的节点必须复合，那么对于任何 $u \in S$ 可选方案数只能为 1，对于任何 $u \notin S$ 可选方案数为 $dep_u - t_u$，其中 $t_u$ 表示从当前节点到根节点中有多少个节点被钦定复合。枚举所有子集，容斥系数即为 $(-1)^{\left | S \right | }$。时间复杂度 $O(2^n\times n)$，可得 43 pts。

对于这种树上容斥，可以考虑树形 DP。我们设 $g_u=\begin{cases}-1,u\in S\\p_u,u\notin S\end{cases}$，其中 $p_u$ 表示根到 $u$ 的路径上可选点的数量，这里可选点即为不在 $S$ 中的点。我们再设 $f_u$ 表示对于所有可能的 $S$，$\prod_{v\in subtree_u} g_v$ 的和。但是这样 $g_v$ 是有很大的不确定性的，因为并不知道祖先上有多少个点不可选。于是在 DP 状态上再加一维，设 $f_u,i$ 表示对于所有可能的 $S$，且根到 $u$ 的路径上有 $i-1$ 个点不在 $S$ 中，$\prod_{v\in subtree_u} g_v$ 的和。这样就可以转移了。

对于转移，第一种情况，若 $u \in S$，那么 $g_u$ 为 $-1$，所有儿子的情况为 $\prod_{v\in son_u} f_{v,i}$，总贡献即为 $-\prod_{v\in son_u} f_{v,i}$。这是因为 $f_v$ 只考虑 $v$ 子树内的情况，是独立的，应该用乘法原理；$i$ 不变是因为从 $v$ 到根节点仍然只有 $i-1$ 个节点可选。

第二种情况，若 $u \notin S$，那么 $g_u$ 为 $i$，所有儿子的情况为 $\prod_{v\in son_u} f_{v,i+1}$，总贡献即为 $i \times \prod_{v\in son_u} f_{v,i+1}$。这里 $g_u$ 为 $i$ 是因为路径上包括 $u$ 自己共有 $i$ 个点可选；$i$ 加了 1 是因为从 $v$ 到根节点多了 $u$ 可选。

最后，对于每棵树，$f_{root,1}$ 即为答案。

时间复杂度 $O(n^2)$。

代码如下：
```cpp
#include <bits/stdc++.h>
using namespace std;
const int mod=1e9+7;
int mp[6007];
vector<int> G[6007];
vector<int> root;
long long dp[3007][3007],tmp[3007];
int dep[3007];
void dfs(int u,int fa)
{
    // cout<<u<<" "<<fa<<endl;
    dep[u]=dep[fa]+1;
    for(int v:G[u])
    {
        if(v==fa) continue;
        dfs(v,u);
    }
    for(int i=1;i<=dep[u]+1;i++) tmp[i]=1;
    for(int i=1;i<=dep[u]+1;i++)
    {
        for(int v:G[u])
        {
            if(v==fa) continue;
            (tmp[i]*=dp[v][i])%=mod;
        }
    }
    for(int i=1;i<=dep[u];i++)
    {
        dp[u][i]=(tmp[i+1]*i%mod+mod-tmp[i])%mod;
    }
    return;
}
int main()
{
    int t;
    cin>>t;
    while(t--)
    {
        int n;
        cin>>n;
        for(int i=1;i<=n;i++)
        {
            int l,r;
            cin>>l>>r;
            mp[l]=mp[r]=i;
            G[i].clear();
        }
        root.clear();
        stack<int> st;
        st.push(mp[1]);
        for(int i=2;i<=n+n;i++)
        {
            if(!st.empty()&&st.top()==mp[i])
            {
                st.pop();
                if(!st.empty())
                {
                    G[st.top()].push_back(mp[i]);
                    G[mp[i]].push_back(st.top());
                }else{
                    root.push_back(mp[i]);
                }
            }else st.push(mp[i]);
        }
        long long ans=1;
        for(int r:root)
        {
            dfs(r,0);
            (ans*=dp[r][1])%=mod;
        }
        cout<<ans<<endl;
    }
    return 0;
}
```
