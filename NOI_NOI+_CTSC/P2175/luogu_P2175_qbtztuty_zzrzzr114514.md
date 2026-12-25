## 题面大意

将 $N$ 个学生分为两队，满足对于任意一个学生，与他组队的学生必须愿意与他组队，求两队人数差最小时两队的人数。如果无法满足条件，输出 `No solution`。

## 解题思路

我们可以把题面重新表述为：如果甲不愿意和乙同队，那么甲和乙必须在不同队伍。

我们便可以建出原图的补图，进行二分图判断。若该图是二分图，则有合法的组队方案，否则输出 `No solution`。

可以知道，在同一个联通块中，不同颜色的节点一定在不同的队伍里。那不同的连通块呢？我们可以想到使用分组背包进行选择每一个连通块内的节点选择，然后找到最大的小于等于 $\frac{n}{2}$ 的选择即可。

## 代码实现

```cpp
#include <bitset>
#include <cstdio>
#include <queue>
#include <vector>

using std::bitset;
using std::pair;
using std::queue;
using std::vector;

int main()
{
    int n;
    scanf("%d",&n);

    vector gra(n+1,vector(n+1,true));
    for(int i=1;i<=n;++i)
    {
        int tmp;
        scanf("%d",&tmp);
        while(tmp)
        {
            gra[i][tmp]=false;
            scanf("%d",&tmp);
        }
    }

    for(int i=1;i<=n;++i)
    {
        for(int j=i;j<=n;++j)
        {
            if(i==j)
            {
                gra[i][j]=false;
            }
            else if(gra[i][j]||gra[j][i])
            {
                // 注意！！！
                // 只要 i 和 j 间有一个人不想和另一个人
                // 我们在补图中就需要有这条边

                gra[i][j]=true;
                gra[j][i]=true;
            }
        }
    }


    // 普通的二分图染色

    vector col(n+1,0);
    vector<pair<int,int>> peo;

    for(int i=1;i<=n;++i)
    {
        if(col[i]) continue;

        queue<int> q;
        q.emplace(i);
        col[i]=1;
        int cnt1=0;
        int cnt2=0;

        while(!q.empty())
        {
            int u=q.front();
            q.pop();

            if(col[u]==1) ++cnt1;
            else ++cnt2;

            for(int v=1;v<=n;++v)
            {
                if(!gra[u][v]) continue;

                if(!col[v])
                {
                    col[v]=3-col[u];
                    q.emplace(v);
                }
                else if(col[v]==col[u])
                {
                    puts("No solution");
                    return 0;
                }
            }
        }
        peo.emplace_back(cnt1,cnt2);
    }


    // 普通的分组背包

    bitset<1001> dp;
    dp[0]=true;

    for(const auto &[a,b]:peo)
    {
        dp=dp<<a|dp<<b;
    }


    for(int i=n>>1;i>=0;--i)
    {
        if(!dp[i]) continue;

        printf("%d %d",i,n-i);
        return 0;
    }

    puts("No solution");
    return 0;
}

```
