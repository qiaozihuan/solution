## 题意

有一个 $n$ 个点的连通图（$n$ 未知），图的形态未知，每个点都有一个初始为 $1$ 的权值，玩家从随机一点出发，只知道当前节点的度数和权值，每次可以移动到相邻节点并修改原节点的权值为 $[1,X]$ 中的整数（每个节点对它相邻节点的编号是固定的）。对于每个 $D\in[1,R]$，求有多少无序点对的距离为 $D$。

记移动次数为 $C$，边数为 $M$，要求 $\frac{C}{M}\le14$。

$n\le200,X=3$。

## 做法

考虑建一棵 dfs 生成树，并记录每个节点所有的返祖边。具体的，令权值为 $1$ 表示这个点未被访问过，权值为 $2$ 表示这个点为根的子树正在被访问，权值为 $3$ 表示这个点为根的子树已经被完全访问，递归遍历即可。

接下来要确定每条返祖边的另外一个节点，由于 $X=3$，考虑将每个节点三进制表示。具体的，第 $i$ 次 dfs 把每个节点的权值设为节点编号三进制下第 $i$ 位加一，同时通过返祖边获取另外一个节点编号第 $i$ 位的值，从而得到另外一个节点的编号。由于遍历的是返祖边，所以另外一个节点的权值一定在该轮更新过。

知道了图中所有的边，直接跑 floyd 就好了。

跑一次 dfs 每条边要遍历两次（构建 dfs 树时非树边遍历四次），一共跑 $1+\lceil\log_3 n\rceil$ 次。由于 $n\le200$，$\lceil\log_3 n\rceil\le 5$。

$$
\frac{C}{M}=\frac{2M(1+\lceil\log_3 n\rceil)+2(M-n+1)}{M}\le\frac{14M-2(n-1)}{M}=14-\frac{2(n-1)}{M}\le14-\frac{2(n-1)}{\frac{n(n-1)}{2}}=14-\frac{4}{n}<14
$$

## 参考实现

:::success[Code]
```cpp
namespace solve
{
    using namespace std;
    const int N=205;
    int idx=0,K=0;
    int dis[N][N],bit[N][5];
    const int pw[]={1,3,9,27,81,243};
    struct node
    {
        int fa,fa_id,tot,id;
        vector<pair<int,int>>sons;
        vector<pair<int,int>>oth;
    }p[N];
    int dfs_build(int fa)
    {
        int col=Color();
        if(col>=2) return Move(LastRoad(),Color()),-col;
        int now_id=idx++;
        p[now_id].fa=fa,p[now_id].fa_id=LastRoad(),p[now_id].tot=NumberOfRoads(),p[now_id].id=now_id;
        for(int i=1;i<=p[now_id].tot;i++)
            if(i!=p[now_id].fa_id)
            {
                Move(i,2);
                int id=dfs_build(now_id);
                if(id>0) p[now_id].sons.push_back({i,id});
                else if(id==-2) p[now_id].oth.push_back({i,0});
            }
        if(~p[now_id].fa) Move(p[now_id].fa_id,3);
        return now_id;
    }
    void dfs(int u,int k)
    {
        for(auto &[id,v]:p[u].sons)
            Move(id,bit[u][k]),dfs(v,k);
        for(auto &[id,val]:p[u].oth)
        {
            Move(id,Color());
            val+=(Color()-1)*pw[k];
            Move(LastRoad(),Color());
        }
        if(~p[u].fa_id) Move(p[u].fa_id,bit[u][k]);
    }
    void Inspect(int R)
    {
        dfs_build(-1);
        while(pw[K+1]<idx) K++;
        for(int i=0;i<idx;i++)
        {
            int x=i;
            for(int j=K;j>=0;j--)
                bit[i][j]=x/pw[j]+1,x%=pw[j];
        }
        for(int i=0;i<=K;i++)
            dfs(0,i);
        for(int i=0;i<idx;i++)
            for(int j=0;j<idx;j++)
                dis[i][j]=idx;
        for(int i=0;i<idx;i++)
        {
            for(auto &[_,v]:p[i].sons) dis[i][v]=dis[v][i]=1;
            for(auto &[_,v]:p[i].oth) dis[i][v]=dis[v][i]=1;
        }
        for(int i=0;i<idx;i++)
            dis[i][i]=0;
        for(int k=0;k<idx;k++)
            for(int i=0;i<idx;i++)
                for(int j=0;j<idx;j++)
                    dis[i][j]=min(dis[i][j],dis[i][k]+dis[k][j]);
        vector<int>cnt(N);
        for(int i=0;i<idx;i++)
            for(int j=i;j<idx;j++)
                cnt[dis[i][j]]++;
        for(int i=1;i<=R;i++)
            Answer(i,cnt[i]);
    }
}
```
:::
