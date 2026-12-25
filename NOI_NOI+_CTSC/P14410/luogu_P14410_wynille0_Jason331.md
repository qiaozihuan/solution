### 前置芝士

- 排序
- 背包 DP

## 解法

首先将每个员工离开和返回的时刻从小到大排序。

对于每两个相邻的时刻，我们假设这两个时刻分别对应员工 $x,y$（更早的时刻对应员工 $x$）。

接下来我们分类讨论在什么条件下能保证两个时刻之间门是关着的：

1. $x$ 离开，$y$ 离开：$x$ 需要持有钥匙才能关门；无论是否持有钥匙，$y$ 都能离开。
2. $x$ 离开，$y$ 返回：$x$ 持有钥匙才能关门；$y$ 需要持有钥匙才能顺利进入。
3. $x$ 返回，$y$ 离开：无论是否持有钥匙，$x$ 都能关门，$y$ 也能顺利进入。
4. $x$ 返回，$y$ 返回：无论是否持有钥匙，$x$ 都能关门；$y$ 需要持有钥匙才能顺利进入。

将这些情况看作一个图。

发现对于情况 3 可以直接计入答案，情况 1、4 的贡献可以转化为需要拿钥匙的员工的点权，情况 2 可以转化为在节点 $x$ 和节点 $y$ 之间连边的边权。

**注意：情况 3 在 $x = y$ 时的贡献应该计入当前员工的点权。**

最后这个问题就转化成了：在给定的图上选 $K$ 个点，一个边被选到当且仅当其两个端点都被选到，目标为最大化选到的点权与边权之和。

仔细分析会发现，**这个图是一个森林，森林中的每个树都是一条链**，我们可以把所有的链拼成一条长链，将新增的边边权设为 $0$，这样是和原来的问题等价的，于是这又可以看作一个序列上的问题：

在长度为 $N$ 的序列上选 $K$ 个元素，每个元素有自己的价值 $v_i$，相邻的两个元素 $i,i + 1$ 都被选了会产生额外价值 $w_i$，需要最大化所有价值之和。

这类似于一个背包 DP，我们设 $f_{i,j,0/1}$ 表示考虑前 $i$ 个元素，选了 $j$ 个元素，第 $i$ 个元素是否选择的最大价值。

转移是显然的：

$$
\begin{aligned}
f_{i,j,0} &= \max(f_{i - 1,j,1},f_{i - 1,j,0})
\\
f_{i,j,1} &= \max(f_{i - 1,j - 1,1} + w_i,f_{i - 1,j - 1,0}) + v_i
\end{aligned}
$$

答案就是 $\max(f_{n,k,0},f_{n,k,1})$。

时间复杂度 $O(NK)$，空间复杂度 $O(K + N)$（这是因为上面的 DP 可以压缩成一维）。

### 实现注意事项

别忘了加上开头的一段时间和结尾的一段时间。

不要让 $f_{i,0,1}$ 被用到。

:::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;

constexpr int N = 2010;

struct node {int p,id;}nl[N * 2];
struct edge {int to,v;}nxt[N];

bool cmp(const node &a,const node &b) {return a.p < b.p;}

int n,m,k,_vl[N],head[N],tail[N],sum,vl[N],el[N],dp[N][2];
vector <pair <int,int> > kl;

int main()
{
    scanf("%d %d %d",&n,&m,&k);
    for(int i = 0;i < n;i++)
    {
        scanf("%d %d",&nl[i << 1].p,&nl[i << 1 | 1].p);
        nl[i << 1].id = i << 1,nl[i << 1 | 1].id = i << 1 | 1;
    }
    sort(nl,nl + 2 * n,cmp);
    sum = nl[0].p + (m - nl[2 * n - 1].p);
    for(int i = 0;i < n;i++) nxt[i] = edge{-1,0};
    for(int i = 0;i < 2 * n - 1;i++)
    {
        const bool p1 = nl[i].id & 1,p2 = nl[i + 1].id & 1;
        const int dis = nl[i + 1].p - nl[i].p;
        if(!p1 && !p2)
            _vl[nl[i].id >> 1] += dis;
        else if(!p1 && p2)
        {
            if(nl[i].id >> 1 == nl[i + 1].id >> 1)
                _vl[nl[i].id >> 1] += dis;
            else
                nxt[nl[i + 1].id >> 1] = edge{nl[i].id >> 1,dis};
        }
        else if(p1 && !p2)
            sum += dis;
        else if(p1 && p2)
            _vl[nl[i + 1].id >> 1] += dis;
    }
    for(int i = 0;i < n;i++)
        tail[i] = head[i] = i;
    for(int i = 0;i < n;i++)
    {
        if(nxt[i].to == -1) continue;
        tail[head[nxt[i].to]] = tail[i];
        head[tail[i]] = head[i] = head[nxt[i].to];
    }
    for(int i = 0;i < n;i++)
        if(head[i] == i)
            kl.push_back(make_pair(tail[i],i));
    for(int i = 0;i < kl.size() - 1;i++)
        nxt[kl[i].second].to = kl[i + 1].first;
    int cnt = 1;
    for(int i = kl[0].first;~i;i = nxt[i].to,cnt++)
        vl[cnt] = _vl[i],el[cnt] = nxt[i].v;
    for(int i = 1;i <= n;i++)
        for(int j = k;j;j--)
        {
            dp[j][0] = max(dp[j][0],dp[j][1]);
            if(j > 1)
                dp[j][1] = max(dp[j - 1][1] + el[i - 1],dp[j - 1][0]) + vl[i];
            else dp[j][1] = vl[i];
        }
    printf("%d\n",sum + max(dp[k][0],dp[k][1]));
    return 0;
}
```
:::

如有助，勿忘赞。
