给定一组 $n,m$，问 $n \times m$ 的纵横无四盘面中最多可以有多少个 $1$。

评价是玩纸笔谜题玩的。

首先对于 $n = 2$ 的情况，当 $m = 2$ 或 $m = 3$ 时无脑塞满就行，否则考虑第一列先填三个 $1$，接着肯定要填 $0$。为了让它连出去，第二行第三、四、五列肯定是 $1$，从而前后都是 $0$。接着又可以推出第一行，如此循环往复。注意第二行第一列还可以再贪一个。可以说明这样是最优的。

然后是 $n = 3$ 的情况，$m \le 3$ 依然无脑填满，否则把 $n = 2$ 中的第一行镜像到第三行即可。也可以说明这样是最优的。然后 $m = 2, m = 3$ 的情况同理。

考虑 $n,m \ge 4$ 的情况。由于每行及每列上每四个数总要空一个，因此上界会是 $0.75nm$ 左右的一个数。为了达到这个值，考虑前四列。如果前三行的空位所在列有重合，那么第四行就填不了三个 $1$，与我们期望的结构不符。因此，前三行的空位所在列必定互不相同，第四行的空位所在列刚好又是前三列都没有空位的那一列。容易说明，接下来每一列的模式都是对上面的循环。

当 $n$ 或 $m$ 能被 $4$ 整除的时候随便哪种联通的构造都是最优的，但是它们不一定能被 $4$ 整除，导致不同的构造在最后几列的优劣不同。一个简单粗暴的方法是把每种可能的构造方式（共 $4! = 24$ 种）全都试一遍，保留每个合法的方案，然后取答案最大的那个。

时间复杂度 $O(nm)$，常数因子也可以接受，可以通过本题。


实现很丑陋。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int Maxn=1000,Maxm=1000;
int T,n,m,sum;
bool ifswap;
int ans[Maxn+10][Maxm+10];
int nsum,nans[Maxn+10][Maxm+10];
bitset<Maxm+10> vis[Maxn+10];
int f[10];
bitset<10> u;
int cnt(int x,int y)
{
    if(x<1||x>n||y<1||y>m) return 0;
    if(vis[x][y]) return 0;
    vis[x][y]=true;
    return 1+cnt(x-1,y)+cnt(x+1,y)+cnt(x,y-1)+cnt(x,y+1);
}
int check()
{
    for(int i=1;i<=n;i++)
        for(int j=1;j<=m;j++)
            vis[i][j]=1^nans[i][j];
    if(nans[1][1]) return cnt(1,1);
    return cnt(1,2);
}
void dfs(int step)
{
    if(step==4)
    {
        nsum=0;
        for(int i=1;i<=n;i++)
            for(int j=1;j<=m;j++)
            {
                if(j%4==f[i%4]) nans[i][j]=0;
                else nans[i][j]=1,nsum++;
            }
        if(nsum<=sum) return;
        if(check()<nsum) return;
        sum=nsum;
        for(int i=1;i<=n;i++)
            for(int j=1;j<=m;j++)
                ans[i][j]=nans[i][j];
        return;
    }
    for(int i=0;i<4;i++)
    {
        if(u[i]) continue;
        u[i]=true;
        f[step]=i;
        dfs(step+1);
        u[i]=false;
    }
    return;
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    cin>>T;
    while(T--)
    {
        cin>>n>>m;
        ifswap=false;
        sum=0;

        if(n==2)
        {
            if(m<=4)
            {
                for(int i=1;i<=n;i++)
                    for(int j=1;j<=m;j++)
                        ans[i][j]=0;
                for(int i=1;i<=n;i++)
                    for(int j=1;j<=3;j++)
                        ans[i][j]=1;
            }
            else
            {
                for(int i=1;i<=n;i++)
                    for(int j=1;j<=m;j++)
                    {
                        if(i%4==1&&j%4==0) ans[i][j]=0;
                        else if(i%4==2&&j%4==2) ans[i][j]=0;
                        else if(i%4==3&&j%4==1) ans[i][j]=0;
                        else if(i%4==0&&j%4==3) ans[i][j]=0;
                        else ans[i][j]=1;
                    }
            }
        }
        else if(m==2)
        {
            ifswap=true,swap(n,m);
            if(m<=4)
            {
                for(int i=1;i<=n;i++)
                    for(int j=1;j<=m;j++)
                        ans[i][j]=0;
                for(int i=1;i<=n;i++)
                    for(int j=1;j<=3;j++)
                        ans[i][j]=1;
            }
            else
            {
                for(int i=1;i<=n;i++)
                    for(int j=1;j<=m;j++)
                    {
                        if(i%4==1&&j%4==0) ans[i][j]=0;
                        else if(i%4==2&&j%4==2) ans[i][j]=0;
                        else if(i%4==3&&j%4==1) ans[i][j]=0;
                        else if(i%4==0&&j%4==3) ans[i][j]=0;
                        else ans[i][j]=1;
                    }
            }
        }
        else if(n==3)
        {
            if(m<=4)
            {
                for(int i=1;i<=n;i++)
                    for(int j=1;j<=m;j++)
                        ans[i][j]=0;
                for(int i=1;i<=n;i++)
                    for(int j=1;j<=3;j++)
                        ans[i][j]=1;
            }
            else
            {
                for(int i=1;i<=n;i++)
                    for(int j=1;j<=m;j++)
                    {
                        if(i%4==1&&j%4==0) ans[i][j]=0;
                        else if(i%4==2&&j%4==2) ans[i][j]=0;
                        else if(i%4==3&&j%4==0) ans[i][j]=0;
                        else ans[i][j]=1;
                    }
            }
        }
        else if(m==3)
        {
            ifswap=true,swap(n,m);
            if(m<=4)
            {
                for(int i=1;i<=n;i++)
                    for(int j=1;j<=m;j++)
                        ans[i][j]=0;
                for(int i=1;i<=n;i++)
                    for(int j=1;j<=3;j++)
                        ans[i][j]=1;
            }
            else
            {
                for(int i=1;i<=n;i++)
                    for(int j=1;j<=m;j++)
                    {
                        if(i%4==1&&j%4==0) ans[i][j]=0;
                        else if(i%4==2&&j%4==2) ans[i][j]=0;
                        else if(i%4==3&&j%4==0) ans[i][j]=0;
                        else ans[i][j]=1;
                    }
            }
        }

        if(n<=3||m<=3)
        {
            for(int i=1;i<=n;i++)
                for(int j=1;j<=m;j++)
                    sum+=ans[i][j];
            cout<<sum<<"\n";
            if(!ifswap)
            {
                for(int i=1;i<=n;i++)
                {
                    for(int j=1;j<=m;j++)
                        cout<<ans[i][j];
                    cout<<"\n";
                }
            }
            else
            {
                for(int j=1;j<=m;j++)
                {
                    for(int i=1;i<=n;i++)
                        cout<<ans[i][j];
                    cout<<"\n";
                }
            }
            continue;
        }

        sum=0;
        for(int i=1;i<=n;i++)
            for(int j=1;j<=m;j++)
                ans[i][j]=0;
        dfs(0);
         cout<<sum<<"\n";
         for(int i=1;i<=n;i++)
        {
            for(int j=1;j<=m;j++)
                cout<<ans[i][j];
            cout<<"\n";
        }
    }
    return 0;
}
```
