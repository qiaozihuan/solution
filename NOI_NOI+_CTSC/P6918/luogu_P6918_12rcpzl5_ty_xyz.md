个人感觉这题前半部分和后半部分完全割裂。~~烂题~~

图是有向图，代价计算既要从 $x$ 到 $b+1$，又要从 $b+1$ 到 $x$。考虑把正图和反图都建出来，跑最短路得到两个路径长度，这是简单的。

然后考虑怎么算最小值。观察一个点对答案的贡献是怎样的：这个点要给同一个子集内的点发送信息，并且又要接收子集内的点的信息。那么，设 $s(x)$ 为点 $x$ 到总部的路径长，$t(x)$ 为总部到点 $x$ 的路径长，$d(x)=s(x)+t(x)$，则一个子集 $S$ 对答案的贡献就是 $\sum\limits_{x\in S}d(x)\times(|S|-1)$，应该很好理解。

发现对于一个点来说，跟哪些点分在一个子集对贡献没有关系，只跟子集大小有关系。那么感性理解一下，$d$ 值小的点应该分在一起，于是我们就可以把点按照 $d$ 值从小到大排序，得到一个 $\mathcal{O}(sb^2)$ 的做法。具体来说，定义 $f_{i,j}$ 为前 $i$ 个集合分了 $j$ 个点的最小代价，于是就有

$$f_{i,j}=\min_{i-1\le k<j}(f_{i-1,k}+(\sum_{l=k+1}^jd(l))\times(j-k-1))$$

发现这个方程可以写成 $f_{i,j}=f_{i-1,k}+w(k,j)$ 的形式，尝试套用四边形不等式优化。发现 $w$ 满足四边形不等式，则对于$f_{i,j}$ 的最优决策点 $opt_{i,j}$，满足 $opt_{i-1,j}\le opt_{i,j}\le opt_{i,j+1}$。于是，我们正序枚举 $i$，倒序枚举 $j$，即可把时间复杂度优化到 $\mathcal{O}(s(s+b))$。加上 Dijsktra 算法的时间复杂度，总时间复杂度为 $\mathcal{O}(r\log_2r+s(s+b))$。滚动数组下空间是 $\mathcal{O}(n+r)$ 的。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
struct edge
{
    int id,d;
    bool operator<(edge a)const{return d>a.d;}
};
vector<edge>g[5001][2];
int n,b,s,m,d[5001][2],w[5000],opt[5001];//滚动数组
long long f[5000],sum[5000];
bool vis[5001][2];
priority_queue<edge>q;
void dijsktra(bool tp)//tp 为 0 是正图，为 1 是反图
{
    for(int i=1;i<=n;i++)d[i][tp]=500000001;
    d[b+1][tp]=0;//注意 b+1 并不一定等于 n
    q.push(edge{b+1,0});
    while(!q.empty())
    {
        int u=q.top().id;
        q.pop();
        vis[u][tp]=1;
        for(auto&[v,w]:g[u][tp])
        {
            if(!vis[v][tp]&&d[v][tp]>d[u][tp]+w)
            {
                d[v][tp]=d[u][tp]+w;
                q.push(edge{v,d[v][tp]});
            }
        }
    }
}
signed main()
{
    scanf("%d%d%d%d",&n,&b,&s,&m);
    for(int i=1,x,y,z;i<=m;i++)
    {
        scanf("%d%d%d",&x,&y,&z);
        g[x][0].push_back(edge{y,z});
        g[y][1].push_back(edge{x,z});
    }
    dijsktra(0);
    dijsktra(1);
    for(int i=1;i<=b;i++)w[i]=d[i][0]+d[i][1];
    sort(w+1,w+b+1);
    for(int i=1;i<=b;i++)
    {
        sum[i]=sum[i-1]+w[i];
        f[i]=5000000000000000001ll;
    }
    for(int i=1;i<=s;i++)
    {
        opt[b+1]=b;//存 b+1 的决策点，转移要用
        for(int j=b;j>=i;j--)
        {
            for(int k=opt[j];k<=opt[j+1];k++)
            {
                if(f[j]>f[k]+(sum[j]-sum[k])*(j-k-1))
                {
                    f[j]=f[k]+(sum[j]-sum[k])*(j-k-1);
                    opt[j]=k;
                }
            }
        }
    }
    printf("%lld\n",f[b]);
    return 0;
}
```
