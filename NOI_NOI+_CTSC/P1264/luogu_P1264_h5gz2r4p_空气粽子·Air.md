我们发现，这道题的每个队似乎构成了一个图的关系，且 $n$ 极小。我们可以在每个 $i,j$ 中间连一条权值 $a_{i,j}$ 的边，再去枚举每一个队，使其赢下所有能赢的比赛（即：现在已知这个队的胜场加上这个队还需要比的所有场次），再考虑如何判定这个队能不能夺冠。  
一种朴素的想法是直接把与这个队相连边割掉，然后枚举每个点，使得枚举到的点胜一些场次，但总胜场不超过当前队的胜场。  
显然，上面的解法是不能通过此题的，因为枚举和割边的复杂度太高，考虑如何快速判断一个队能否夺冠。  
想要快速判断，就不能使用“割边”这样的做法。所以，只能保留所有边，再跑一种算法，再来判断。考虑本题夺冠的性质：一个队能夺冠当且仅当其他所有队可以通过某种策略使得拿到的分不高于这个队能拿到的最高分数。  
所以，如果当前队能夺冠，每个队能通过剩余场次拿到的分数就不能高于 $sum-w_i$，其中，$sum$ 是当前队能拿到的最高分数，$w_i$ 是题目初始给的分数。  
而我们一共有 $\sum_{i=1}^n{\sum_{j=1}^n{a_{i,j}}}$ 场剩余场次，所以我们只需要判断是否有策略使得 $\sum_{i=1}^n{(ans_i-w_i)}=\sum_{i=1}^n{\sum_{j=1}^n{a_{i,j}}}$，其中，$ans_i$ 是第 $i$ 队最后拿到的分数。  
所以，我们只需要判断是否存在这个策略即可。我们可以将 $a_{i,j}$ 场的场次分配给每个二元组 $(i,j)$，再对每个二元组 $i,j$ 判断如何分配才能使得 $ans_i$ 和 $ans_j$ 都小于 $sum$。  
发现若两个二元组有相同项，那么这两个二元组就会互相干扰，而若贪心分配 $a_{i,j}$，就可能使得答案错误。  
所以，本题有如下特点：  

- 队伍之间可能互相干扰。  
- 队伍之间呈现出图的关系。
- 是一个带容量的分配问题。

于是考虑网络流。  
枚举每个队，判断是否能夺冠。因为每个 $(i,j)$ 要分配 $a_{i,j}$ 个单位的流量，所以将比赛和队伍看作节点，每场比赛若是两个队 $i,j$ 之间的，则这个代表比赛节点向 $i,j$ 连容量无穷大的边，源点 $s$ 向这个点连容量 $a_{i,j}$ 的边。然后对于每个代表队伍的节点，向汇点 $t$ 连容量为 $sum-w_i$ 的边。若该网络的最大流与 $\sum_{i=1}^n{\sum_{j=1}^n{a_{i,j}}}$ 相等，则该队可以夺冠。  
完整代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=30,inf=2e9+7,N=MAXN+MAXN*MAXN;
int w[MAXN],d[MAXN],n,a[MAXN][MAXN],sum[MAXN],s,t,dis[N],now[N],num,cut;
struct node
{
    int v,w,id;
    node(int v_=0,int w_=0,int id_=0):v(v_),w(w_),id(id_){}
};
vector<node> G[N];
void add(int u,int v,int w)
{
    G[u].push_back(node(v,w,G[v].size()));
    G[v].push_back(node(u,0,G[u].size()-1));
}
int new_node()
{
    return ++cut;
}
bool bfs()
{
    for(int i=s;i<=t;i++) dis[i]=inf;
    queue<int> q;
    q.push(s);
    dis[s]=0;
    now[s]=0;
    while(!q.empty())
    {
        int tmp=q.front();
        q.pop();
        for(auto &i:G[tmp])
        {
            if(i.w>0&&dis[i.v]==inf)
            {
                q.push(i.v);
                now[i.v]=0;
                dis[i.v]=dis[tmp]+1;
                if(i.v==t) return true;
            }
        }
    }
    return false;
}
int dfs(int x,int sum)
{
    if(x==t) return sum;
    int res=0;
    for(int i=now[x];i<G[x].size();i++)
    {
        auto &e=G[x][i];
        now[x]=i;
        if(e.w>0&&dis[e.v]==dis[x]+1)
        {
            int k=dfs(e.v,min(sum,e.w));
            if(k==0) dis[e.v]=inf;
            else
            {
                e.w-=k;
                G[e.v][e.id].w+=k;
                sum-=k;
                res+=k;
                if(sum<=0) break;
            }
        }
    }
    return res;
}
int main(  )
{
    cin>>n;
    s=0,t=n+n*n+1;
    for(int i=1;i<=n;i++) scanf("%d%d",&w[i],&d[i]);
    for(int i=1;i<=n;i++)
        for(int j=1;j<=n;j++)
        {
            scanf("%d",&a[i][j]);
            sum[j]+=a[i][j];
            num+=a[i][j];
        }
    num/=2;
    for(int k=1;k<=n;k++)
    {
        memset(dis,0,sizeof(dis));
        memset(now,0,sizeof(now));
        cut=n;
        for(int i=s;i<=t;i++) G[i].clear();
        int ma=w[k]+sum[k];//这个队能拿到的最大分数。
        for(int i=1;i<=n;i++)
            for(int j=i+1;j<=n;j++)//建图。
            {
                if(i==j) continue;
                int id=new_node();
                add(s,id,a[i][j]);
                add(id,i,inf);
                add(id,j,inf);
            }
        int ans=0;//goto跳过的内容中不能定义变量，故上移。
        for(int i=1;i<=n;i++)
        {
            if(w[i]<=ma) add(i,t,ma-w[i]);
            else goto nxt;//这个队伍不可能夺冠。
        }
        while(bfs()) ans+=dfs(s,inf);
        if(ans==num) cout<<k<<" ";
        nxt:;
    }
}
```
