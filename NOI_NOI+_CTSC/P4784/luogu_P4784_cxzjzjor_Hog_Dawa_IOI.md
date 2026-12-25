题外话：[双倍经验](https://www.luogu.com.cn/problem/P6192)。（从这里也可以看出它实质上就是斯坦纳树板题。）
### 题意
在 Byteland 有 $n$ 个城市，并且其中有 $k$ 个国王经常来访的主要城市。

其中有 $m$ 条道路，每条道路连接两个城市。然而不幸的是，这些道路的环境极差使得国王无法全速驶过。

对于每条道路，第 $i$ 条道路翻修的成本是 $c_i$。你的任务是选择性的翻修道路使得 $k$ 个主要城市都可以经过翻修后的道路互相连通，且总成本尽量小。

数据范围：$1 \leq c_i \leq 10^9\, ,1 \le k \le \min(n,5) \, ,1 \le n \le 10^5 \, ,1 \le m \le 2 \times 10^5$。      
### 思路
城市和道路可以看做是一张图，选择道路翻修可以看做构造生成树，$k$ 个主要城市可以看做关键点。    
把我们选中的边放在一起，就组成了一棵斯坦纳树。   
我们使用动态规划来求最小斯坦纳树的权值和，设 $f_{i,j}$ 表示以第 $i$ 个点为根，关键点连通情况为 $j$ 的最小权值和。         
这里的 $j$ 指的是：如果第 $i$ 个关键点在这个状态中被连通了，那么 $j$ 这个数从低到高的第 $i$ 位为 $1$，否则为 $0$。
![](https://cdn.luogu.com.cn/upload/image_hosting/yuc8dg4l.png)     
那么接下来分 $2$ 种情况进行分类讨论：

1. 把以同一个点为根的两种状态合并，新状态的权值和为两个状态的权值和之和。即设根节点为 $i$，母状态为 $s$，子状态为 $t$，则 $f_{i,s}=f_{i,t}+f_{i,s-t}$。   
这里我们需要枚举子集，这里有一个很妙的小方法：设一个表示集合的二进制数 $s$ 的一个子集的二进制表示为 $t$，则下一个子集的二进制表示为 $s$ 与 $t-1$ 进行与操作之后的值。这样转移的复杂度是 $3^k$，共有 $n$ 个点，所以这一部分的复杂度为 $O(n \times 3^k)$。      

2. 在一个限定的状态中，进行边的松弛，则新状态的权值和为孩子节点的权值和加上两个点之间的边权。即设根节点为 $u$，孩子节点为 $v$，边权为 $w$，则 $f_u=f_v+w$。  
这个方程很像最短路里面的转移式子，所以可以考虑用最短路的思想转移。但这道题卡 SPFA，必须要用堆优化 Dijkstra。单次松弛时间复杂度为 $O((n+m) \log n)$，枚举集合的复杂度为 $O(2^k)$，所以这一部分的总复杂度为 $O((n+m) \log n \times 2^k)$。    

综上，我们可以完成动态规划的状态转移，时间复杂度为 $O(n \times 3^k+(n+m) \log n \times 2^k)$。最终的答案为 $f_{u,2^k-1}$，其中 $u$ 为任意一个关键点，$2^k-1$ 表示每个关键点都被连通。
### 代码
注意 $f$  数组的初始化。
```cpp
#include<queue>
#include<cstdio>
#include<cstring>
using namespace std;
struct sss{int end,nxt,quan;}bian[400005];bool ff[100005];
int n,m,k,a,b,c,s,fir[100005],num,point;long long f[100005][35];
struct node
{
    int whe;
    bool operator <(const node &xxx)const
    {return f[whe][s]>f[xxx.whe][s]||whe==s&&whe>xxx.whe;}
};
priority_queue<node>dij;
int main()
{
    scanf("%d%d%d",&n,&k,&m),memset(f,0x3f3f3f,sizeof(f));
    for(int i=1;i<=k;i++) scanf("%d",&point),f[point][1<<(i-1)]=0;
    for(int i=1;i<=m;i++) scanf("%d%d%d",&a,&b,&c),
    bian[++num].end=b,bian[num].nxt=fir[a],bian[num].quan=c,fir[a]=num,
    bian[++num].end=a,bian[num].nxt=fir[b],bian[num].quan=c,fir[b]=num;
    for(s=1;s<(1<<k);s++)
    {
        for(int i=1;i<=n;i++) 
        {
            for(int t=s&(s-1);t;t=(t-1)&s) if(f[i][s]>f[i][t]+f[i][s^t]) f[i][s]=f[i][t]+f[i][s^t];
            if(f[i][s]!=f[0][0]) ff[i]=1,dij.push((node){i});
        }
        while(!dij.empty())
        {
            node who=dij.top();dij.pop(),ff[who.whe]=0;
            for(int i=fir[who.whe];i;i=bian[i].nxt)
            if(f[bian[i].end][s]>f[who.whe][s]+bian[i].quan)
            {
                f[bian[i].end][s]=f[who.whe][s]+bian[i].quan;
                if(!ff[bian[i].end]) dij.push((node){bian[i].end}),ff[bian[i].end]=1;
            }
        }
    }
    printf("%lld",f[point][(1<<k)-1]);
}
```
