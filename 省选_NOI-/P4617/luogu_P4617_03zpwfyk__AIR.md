这题一看就是非常典型的二分图博弈题。    

二分图博弈具有以下几个条件：    

1. 共2人参与。     

2. 博弈状态(对应节点)可分为两类，任意合法转移都是在两类状态之间转移，而不能在任意一类状态内部转移。     

3. 不可以转移到已访问状态。

4. 无法转移者输。    

## 解法：

我们把题目中的每座山峰和山谷都看作一个点进行连边，发现这会构成一个二分图。

然后先跑一遍二分图最大匹配，对于任意一座山峰对应的点 $X$ ，它只能有两种情况：

1. $X$ 不属于最大匹配的匹配点，走一步后必然会走到一个匹配点，否则如果遇到一个非匹配点就会形成一条增广路，那么就不符合最大匹配的前提。而走到一个匹配点后，可以不断沿着匹配边走，最后必然会停留在山峰集合，也就是先手必输。因为如果停留在山谷集合，依然相当于找到了一条增广路，不符合前提。
2. $X$ 属于最大匹配的匹配点，由前面可知，此时先手必胜。

如果一个点 $X$ 在所有最大匹配的方案中都属于匹配点，那么我们称 $X$ 为必胜点，此时是先手必胜。

如何判断 $X$ 是不是必胜点？

有三种判断方法：

1. 较暴力的做法，先对于原图求出最大匹配，然后删除当前结点，在进行一次匹配，若最大匹配数量减小，说明当前点是必胜点，不然就是非必胜点。这个方法的缺点很明显：慢。

2. 考虑一个点 $X$ 是必须点，相当于没有点可以取代 $X$ ，因此我们从 $X$ 开始遍历，看是否可以找到一个同侧的未匹配点，如果可以找到，则说明 $X$ 为非必须点。

3. 我们对每一个未匹配点 $X$ 递归，如果这个点 $X$ 能将其他匹配点替换掉，那么说明被替换的点都不是必胜点，打上标记即可。

```c++
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m;
int ans[100005];
bool used[100005];
int go[100005];
vector<int> e[200005];
bool find(int x)
{
    for(int i=0;i<e[x].size();i++)
    {
        int to=e[x][i];
        if(!used[to])
        {
            used[to]=true;
            if(!go[to]||find(go[to]))
            {
                go[to]=x;
                return true;
            }
        }
    }
    return false;
}
void dfs(int x)
{
    ans[x]=1;
    for(int i=0;i<e[x].size();i++)
    {
        int to=e[x][i];
        if(!used[to])
        {
            used[to]=true;
            dfs(go[to]);
        } 
    }
}
signed main()
{
    scanf("%lld%lld",&n,&m);
    int maxget=0;
    for(int i=1;i<=m;i++)
    {
        int u,v;
        scanf("%lld%lld",&u,&v);
        e[u].push_back(v);
    }
    for(int i=1;i<=n;i++)
    {
        memset(used,0,sizeof(used));
        if(find(i))
        {
            maxget++;
            continue;
        }
        memset(used,0,sizeof(used));
        dfs(i);
    }
    for(int i=1;i<=n;i++)
    {
        if(ans[i])printf("Mirko\n");
        else printf("Slavko\n");
    }
}
```
