这道题先看数据范围，有 $1\le r(i)\le 10$，这么小的数据范围一下就能想到要在这个上面做一些事情。做什么呢？~~不知道啊。~~  
先打暴力，直接在图上每个点跑 SPFA 或 dijkstra，然后求出最短路后再暴力统计。但这样时间复杂度爆炸，考虑用 dijkstra 稳定一点。这样的时间复杂度大约是 $O(n^3+n (n+m)\log{n})$。~~不知道算的对不对。~~   
然后想优化，发现那个 $O(n^3)$ 是统计答案爆出来的，考虑在跑最短路时就统计答案。  
如何统计呢？我们假设有一种方法可以**在松弛操作时，只将起点感兴趣的点放入队列（或优先队列）中**，那么每次取点时增加答案即可。  
这时就可以考虑在 $r(i)$ 的小范围上优化。  
如此一来，可以在每次做完最短路之后从 $rank=10$ 的点集开始往 $rank=1$ 的点集递减遍历。令当前已经遍历过的最短路径长度为`mi`，正在遍历的点到起点的最短路径长度为`dis[i]`，则若`mi>dis[i]`，答案增加。  
但是这样还是过不了，因为它还是在求完最短路之后才统计答案，需要继续优化。  
考虑按 $r(i)$ 把图分层（其实上面已经分了），然后可以求每个节点到某一层的最短路。  
那么就可以想到记录每个点到每个 $rank$ 值为 $i(1\le i\le 10)$ 的点集的最短路长度。  
令 `dis1[i][j]`表示节点 $j$ 到第 $i$ 层的最短路，那么就可以写出如下代码求`dis1[i][j]`：
```cpp
void spfa1(int x)//使用SPFA.
{
    memset(dis1[x],0x3f,sizeof(dis1[x]));
    memset(r,false,sizeof(r));//入队记录。
    queue<int> q;
    for(auto &i:R[x])//到自己层的距离为0.
    {
        dis1[x][i]=0;
        r[i]=true;
        q.push(i);
    }
    while(!q.empty())
    {
        int tmp=q.front();
        q.pop();
        r[tmp]=false;
        for(auto &i:G[tmp])
        {
            if(dis1[x][i.v]>dis1[x][tmp]+i.w)
            {
                dis1[x][i.v]=dis1[x][tmp]+i.w;
                if(!r[i.v])
                {
                    q.push(i.v);
                    r[i.v]=true;
                }
            }
        }
    }
}
```
然后观察一下如何才能限制只有起点感兴趣的点才跑最短路。结合最短路跑完之后统计答案的思想，可以将`dis1[i][j]`扩展成节点 $j$ 到大于等于 $i$ 层的最短路长度。即 $dis1_{i,j}=\min_{k=i}^{10}{dis1_{k,j}}$ .   
然后跑一遍最短路，限制节点即可。  
完整代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=30010;
int ran[MAXN],n,m,dis1[15][MAXN],dis2[MAXN],ans;
bool r[MAXN],vis[MAXN];
struct node
{
    int v,w;
    node(int v_=0,int w_=0):v(v_),w(w_){}
};
vector<node> G[MAXN];
vector<int> R[15];//将点分层。
void spfa1(int x)
{
    memset(dis1[x],0x3f,sizeof(dis1[x]));
    memset(r,false,sizeof(r));
    queue<int> q;
    for(auto &i:R[x])
    {
        dis1[x][i]=0;
        r[i]=true;
        q.push(i);
    }
    while(!q.empty())
    {
        int tmp=q.front();
        q.pop();
        r[tmp]=false;
        for(auto &i:G[tmp])
        {
            if(dis1[x][i.v]>dis1[x][tmp]+i.w)
            {
                dis1[x][i.v]=dis1[x][tmp]+i.w;
                if(!r[i.v])
                {
                    q.push(i.v);
                    r[i.v]=true;
                }
            }
        }
    }
}
void change(int x)
{
    for(int i=1;i<=n;i++) dis1[x][i]=min(dis1[x][i],dis1[x+1][i]);
}
void spfa2(int x)
{
    memset(dis2,0x3f,sizeof(dis2));
    memset(r,false,sizeof(r));
    memset(vis,false,sizeof(vis));
    queue<int> q;
    q.push(x);
    dis2[x]=0;
    r[x]=true;
    while(!q.empty())
    {
        int tmp=q.front();
        q.pop();
        r[tmp]=false;
        if(!vis[tmp])
        {
            ans++;
            vis[tmp]=true;
        }
        for(auto &i:G[tmp])
        {
            if(dis2[i.v]>dis2[tmp]+i.w)
            {
                dis2[i.v]=dis2[tmp]+i.w;
                if(!r[i.v]&&dis2[i.v]<dis1[ran[x]+1][i.v])//这样入队的一定是起点感兴趣的点。
                {
                    q.push(i.v);
                    r[i.v]=true;
                }
            }
        }
    }
}
int main(  )
{
    cin>>n>>m;
    for(int i=1;i<=n;i++) 
    {
        scanf("%d",&ran[i]);
        R[ran[i]].push_back(i);
    }
    for(int i=1;i<=m;i++)
    {
        int u,v,w;
        scanf("%d%d%d",&u,&v,&w);
        G[u].push_back(node(v,w));
        G[v].push_back(node(u,w));
    }
    for(int i=1;i<=10;i++) spfa1(i);
    for(int i=9;i>=1;i--) change(i);//先更新高层，这样才能保证dis[i][j]取到节点j到大于等于i层的最短路长度。
    for(int i=1;i<=n;i++) spfa2(i);
    cout<<ans;
}
```
感谢观看，如有错误欢迎指出。
