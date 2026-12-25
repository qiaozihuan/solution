## 思路分析

初始一看，以为是 DP 或者复杂的分类讨论，但仔细分析后会发现，这道题只需要贪心就能解决。

首先解决数据的储存，二维差分即可），先记录每个格子有多少个不能取的动物，再用 $sum$ 减掉。

贪心的策略其实也很简单，只是思维过程比较麻烦。

先取除四个角之外能放动物最多的一个点，再取一对角（枚举），取最大值，即是最优。

## 正确性证明

根据题目给出的公式可知：得分是凸函数，凸函数在“拆开分配”的顶点上取最大值，顶点就是整种动物放进同一个格子。

因此，把动物放到尽可能少的格子里更优，那么找出中间部分能放最多的格子一定最优。

对于角落，如果已经取了某个点 $P$，令动物 $Q$ 的覆盖区间不包含 $P$，$Q$ 在上下左右哪个方向，则该方向的最外行一定不被包含。

则可证明取角就是当前的最优（可能存在同样优的，但我们无需考虑）。

而取该角的对角同理也是最优的（按照同样的思路简单思考即可得证）。

那么最多取这三个点就是最优的。

## 代码实现

根据思路，贪心选取中间点，再枚举角取最优，就可以了。

此题得解。

```cpp
#include <bits/stdc++.h>
#define int unsigned long long
using namespace std;
const int N=1e3+10;
const int M=1e5+10;
int n,X,Y;
int d[9][N][N];
struct gdf{
    int xs,ys,xx,xy,c;
}c[M];
int cx[4],cy[4];
int id[4][4];

bool in(int i,int x,int y)
{
    return c[i].xs<=x&&c[i].xx>=x&&c[i].ys<=y&&c[i].xy>=y;
}

int C2(int x)
{
    return x*(x-1)/2;
}

void build(int k,int p,int q)
{
    for(int i=1;i<=n;i++)
    {
        if(p<4&&!in(i,cx[p],cy[p]))continue;
        if(q<4&&!in(i,cx[q],cy[q]))continue;
        d[k][c[i].xs][c[i].ys]+=c[i].c;
        d[k][c[i].xs][c[i].xy+1]-=c[i].c;
        d[k][c[i].xx+1][c[i].ys]-=c[i].c;
        d[k][c[i].xx+1][c[i].xy+1]+=c[i].c;
    }
    for(int i=1;i<=X;i++)
        for(int j=1;j<=Y;j++)
            d[k][i][j]+=d[k][i-1][j]+d[k][i][j-1]-d[k][i-1][j-1];
}

signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>X>>Y;

    int sum=0;
    for(int i=1;i<=n;i++)
    {
        cin>>c[i].xs>>c[i].ys>>c[i].xx>>c[i].xy>>c[i].c;
        sum+=c[i].c;
    }

    cx[0]=1;cy[0]=1;
    cx[1]=1;cy[1]=Y;
    cx[2]=X;cy[2]=1;
    cx[3]=X;cy[3]=Y;
    id[0][1]=5;id[0][2]=6;id[1][3]=7;id[2][3]=8;

    build(0,9,9);
    for(int k=0;k<4;k++)build(k+1,k,9);
    build(5,0,1);build(6,0,2);build(7,1,3);build(8,2,3);

    int ans=0;
    for(int i=1;i<=X;i++)
    {
        for(int j=1;j<=Y;j++)
        {
            int fP=d[0][i][j];
            int base=C2(sum-fP);
            for(int a=0;a<4;a++)
            {
                for(int b=a+1;b<4;b++)
                {
                    if(cx[a]==cx[b]&&cy[a]==cy[b])continue;
                    bool pa=(i==cx[a]&&j==cy[a]);
                    bool pb=(i==cx[b]&&j==cy[b]);
                    if(pa)
                    {
                        if(d[b+1][i][j]==0)ans=max(ans,base+C2(fP));
                        continue;
                    }
                    if(pb)
                    {
                        if(d[a+1][i][j]==0)ans=max(ans,base+C2(fP));
                        continue;
                    }
                    int fa=d[a+1][i][j],fb=d[b+1][i][j];
                    int fab=id[a][b]?d[id[a][b]][i][j]:0;
                    if(fab)continue;
                    int oa=fb,ob=fa,bo=fP-fa-fb;
                    ans=max(ans,base+max(C2(oa+bo)+C2(ob),C2(oa)+C2(ob+bo)));
                }
            }
        }
    }

    cout<<ans;

    return 0;
}
```

:::info[AI使用说明]
本篇为个人手写，文章排版由 Claude 辅助调整。
:::
