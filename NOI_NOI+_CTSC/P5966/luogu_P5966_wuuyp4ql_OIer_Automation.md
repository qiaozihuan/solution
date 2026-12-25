## LG5966. [POI 2016] Hydrorozgrywka

额……我有一个不同与其他做法的设计。

仙人掌肯定考虑圆方树，考虑继用普通树上的 dp 设计：令 $f_i$ 表示从 $i$ 点出发，不走出 $i$ 点所在子树是否必胜。显然这个数组只对圆点有意义，因此转移是较为简单可以分类讨论出来的：

* 如果当前点的子树中存在**可以到达的**必胜点或**可以逼迫对方走的**必败点，那么这个点必胜。

  **可以到达的**必胜点指的是在当前点子树内所有大小大于 $2$ 的方点，在其原图对应环上两个方向上的第一个必胜点（没有则不考虑），且到当前点距离为偶数的点。因为我们选择这个方向走，沿途的点都是必败，所以不会提前走到其他的点，而走到这个点时先手可以走入这个必胜的子树，因此先手必胜。

  **可以逼迫对方走的**必败点指的是在所有大小等于 $2$ 的方点，沿着原图对应边到达的必败点。因为此时后手先走而必败，因此先手必胜。

* 否则如果当前点子树内的没有必胜点的方点的大小和为奇数，那么这个点必胜。

  因为先手一定可以通过走奇环来切换先后手的顺序，而因为其他的方点没有使先手必胜的点，从而当后手先走时其必败，因此先手必胜。

我们可以在子树内方点统计有多少个必胜点到当前点的距离为偶数和没有必胜点的环的大小和，那么转移的总复杂度是 $O(n)$ 的。

然而考虑到我们走完 $i$ 所在子树后可以接着走子树外的环，那么这个做法是否有正确性？答案是有的。考虑如果存在一个圆点在不走出子树的情况下必胜，说明要么走到了一个非根的结点（这种情况正确性显然），要么说明回到根节点的最后一步是先手走的，进一步说明我们可以在这个点走入子树达到切换先后手顺序的目的，而后面面临的选择都是一样的，那么我们可以根据后面的必胜性决定当前的决策，不难看出我们总能找到必胜策略，因此认为这个点必胜是没有问题的。

这样可以求出以某一个点为起点时的必胜性，对于所有点的必胜性只需要进行换根 dp 即可做到 $O(n)$。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
#define il inline

const int N=5e5+5,M=1e6+5;

int n,m,vcc,tot,top;
int dfn[N],low[N],stk[N],sum[M],cnt[M];
bitset<N>dp;
vector<int>g[N],h[M],que[N];

il void AddEdge(int u,int v,vector<int> g[]){g[u].push_back(v),g[v].push_back(u);}
il void Tarjan(int u){
    dfn[u]=low[u]=++tot;
    if(g[u].empty())return ;
    stk[++top]=u;
    for(int v:g[u]){
        if(!dfn[v]){
            Tarjan(v),low[u]=min(low[u],low[v]);
            if(low[v]>=dfn[u]){
                int w;AddEdge(++vcc,u,h);
                do AddEdge(vcc,w=stk[top--],h);
                while(v!=w);
            }
        }else low[u]=min(low[u],dfn[v]);
    }
}
il void Dfs1(int u,int f){
    for(int v:h[u])if(v!=f)Dfs1(v,u);
    if(u<=n){
        for(int v:h[u])if(v!=f)sum[u]+=sum[v],cnt[u]+=cnt[v];
        dp[u]=cnt[u]||(sum[u]&1);
    }else{
        int sz=h[u].size(),pre,nxt;
        if(sz==2)return cnt[u]=!dp[h[u][1]],void();
        for(pre=1;pre<sz;pre++)if(dp[h[u][pre]])break;
        if(pre==sz)sum[u]=sz;
        else{
            for(nxt=sz-1;nxt;nxt--)if(dp[h[u][nxt]])break;
            if(!(pre&1)||!((sz-nxt)&1))cnt[u]=1;
        }
    }
}
il void Dfs2(int u,int f){
    if(u<=n){
        sum[u]+=sum[f],cnt[u]+=cnt[f],dp[u]=cnt[u]||(sum[u]&1);
        for(int v:h[u])if(v!=f){
            int _sm=sum[u]-sum[v],_c=cnt[u]-cnt[v];
            if(_c||(_sm&1))que[v-n].push_back(0);
            Dfs2(v,u);
        }
    }else{
        int _u=u-n,sz=h[u].size();
        if(sz==2)return cnt[u]=!que[_u].size(),Dfs2(h[u][1],u);
        for(int i=1;i<sz;i++)if(dp[h[u][i]])que[_u].push_back(i);
        for(int i=1,p=0,_sz=que[_u].size();i<sz;i++){
            int v=h[u][i],pre=-1,nxt=-1;
            sum[u]=cnt[u]=0;
            if(p<_sz&&que[_u][p]<i)p++;
            if(p)pre=que[_u][p-1];
            if(p<_sz&&que[_u][p]==i)p++;
            if(p<_sz)nxt=que[_u][p];
            if(pre==-1&&nxt==-1)sum[u]=sz;
            else{
                if(pre==-1)pre=que[_u].back()-sz;
                if(nxt==-1)nxt=que[_u].front()+sz;
                if(!((i-pre)&1)||!((nxt-i)&1))cnt[u]=1;
            }
            Dfs2(v,u);
        }
    }
}

int main(){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n>>m,vcc=n;
    for(int i=1,u,v;i<=m;i++)cin>>u>>v,AddEdge(u,v,g);
    Tarjan(1),Dfs1(1,0),Dfs2(1,0);
    for(int i=1;i<=n;i++)cout<<(dp[i]?1:2)<<"\n";
}
```
