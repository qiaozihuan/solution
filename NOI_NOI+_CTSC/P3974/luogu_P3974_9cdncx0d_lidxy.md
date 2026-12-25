## **因为我非常喜欢暴力，所以我用暴力 A 了此题。**
~~考场没打完，后来抵了三小时才过~~
## 题目大意:
一个网格图，每个格子上有很多块财宝，每次从左上角出发，只能向右或者下移动，走到右下角，每次只能捡格子上的一块财宝，一共走几次可以把所有财宝全部捡完。
## 思路：
大体思路，从左下角枚举到右上角（或者从右上角枚举到右下角，我写的是第一个），从每一列不断向上枚举，如果枚举到第一行，就从第二列开始向上枚举，以此类推，到第一行第 $m$ 列结束。
## 实现：
为什么是正确的？

通过观察可以发现左下角的格子只能通过第一列移动过来，并且只能向最后一行移动，所以可以直接模拟题意，把左下角的格子清零，并且把第一列和最后一行的格子减去左下角格子的值。

我们用 `a[i][j].w` 存每个格子的值。

如果这个格子减完之后小于 $0$ 就直接赋值为 $0$（可能不需要，但是抵 bug 的时候好抵）。

然后继续枚举 `a[n-1][1].w`，但是我们发现
如果 `a[n][2].w` `a[n-1][3].w` 都大于零，那么就不知道向哪移动，因此我们用 `a[n-1][2].cun` 来存这个节点可以有多少值继续向后移动（只存在这里，先不进行移动），同时把这个点的值减去 `a[n-1][1].w` ，
当我们枚举到 `a[n][2].w` 的时候先用存的值减，并且把 `a[n][2].w-=a[n-1][2].cun`（这个点存的值不够的话，就把它本身的值减去差的值），如果存的值不够，就继续枚举它上面存的值，加起来大于 `a[n][2].w` 就不需要记录答案，如果小于的话就把答案加上他们的差值，以此类推直到结束。
## 时间复杂度：

我的代码中可能有不必要的枚举，有的地方可以 break ，卡卡常应该能到最优解。
## 代码：
```
#include<bits/stdc++.h>
using namespace std;
#define ll long long
int t,n,m;
ll ans;
struct node
{
    int w,cun;
}a[1003][1003];
inline void dfs(int w,int x,int y)
{
    if(w==0)//如果这个点值为0.
    {
        if(x==1&&y==m)
        {
            cout<<ans<<endl;
            return;
        }
        else
        {
            if(x-1==0)
            {
                if(a[x-1][y].cun)
                {
                    a[x-1][y+1].cun+=a[x-1][y].cun;
                    a[x-1][y+1].w-=a[x-1][y].cun;
                    if(a[x-1][y+1].w<0)a[x-1][y+1].w=0;
                    a[x-1][y].cun=0;
                }
                else
                {
                    a[x-1][y].cun=0;
                }
                dfs(a[n][y+1].w,n,y+1);
                return ;
            }
            else
            {
                if(a[x-1][y].cun)
                {
                    a[x-1][y+1].cun+=a[x-1][y].cun;
                    a[x-1][y+1].w-=a[x-1][y].cun;
                    if(a[x-1][y+1].w<0)
                    {
                        a[x-1][y+1].w=0;
                    }
                    a[x-1][y].cun=0;
                }
                else
                {
                    a[x-1][y].cun=0;
                }
                dfs(a[x-1][y].w,x-1,y);
                return ;
            }
        }
    }
    else
    {
        int w1=w;
        a[x][y].w=0;
        if(x==1)
        {
            ans+=w;
        }
        else
        {
            for(register int i=x-1;i>=1;--i)
            {
                if(a[i][y].cun)
                {
                    a[i][y].cun-=w;//存的剩余
                    w=0-a[i][y].cun;//看看是不是够了
                    if(w<=0)//如果够了
                    {
                        w=0;
                        a[x-1][y+1].cun+=a[x-1][y].cun;
                        a[x-1][y+1].w-=a[x-1][y].cun;
                        if(a[x-1][y+1].w<0)a[x-1][y+1].w=0;
                        a[x-1][y].cun=0;
                        break;
                    }
                    if(a[i][y].cun<0)
                    {
                        a[i][y].cun=0;
                        a[i][y].w-=w;
                        if(a[i][y].w<0)
                        {
                            a[i][y].w=0;
                        }
                    }
                }
                else if(a[i][y].w)
                {
                    a[i][y].w-=w;
                    if(a[i][y].w<0)
                    {
                        a[i][y].w=0;
                    }
                }
                if(i==1)ans+=w;
            }
        }

        for(register int i=y+1;i<=m;++i)
        {
            a[x][i].w-=w1;
            if(a[x][i].w<0)a[x][i].w=0;
            if(a[x+1][i].w||a[x+1][i].cun)
            {
                a[x][i].cun+=w1;
                break;
            }
        }
        if(x==1&&y==m)
        {
            cout<<ans<<endl;
            return;
        }
        else
        {
            if(x-1==0)
            {
                if(a[x-1][y].cun)
                {
                    a[x-1][y+1].cun+=a[x-1][y].cun;
                    a[x-1][y+1].w-=a[x-1][y].cun;
                    a[x-1][y].cun=0;
                }
                else
                {
                    a[x-1][y].cun=0;
                }
                dfs(a[n][y+1].w,n,y+1);
                return ;
            }
            else
            {
                if(a[x-1][y].cun)
                {
                    a[x-1][y+1].cun+=a[x-1][y].cun;
                    a[x-1][y+1].w-=a[x-1][y].cun;
                    if(a[x-1][y+1].w<0)a[x-1][y+1].w=0;
                    a[x-1][y].cun=0;
                }
                else
                {
                    a[x-1][y].cun=0;
                }
                dfs(a[x-1][y].w,x-1,y);
                return ;
            }
        }
    }
}
ll read(){ll x=0,f=1;char ch=getchar();while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}while(ch>='0'&&ch<='9')x=x*10+ch-'0',ch=getchar();return x*f;}
int main()
{
//	freopen("coin.in","r",stdin);
//	freopen("coin.out","w",stdout);
    cin.tie(0);
    cout.tie(0);
    cin>>t;
    while(t--)
    {
        memset(a,0,sizeof(a));
        n=read(),m=read();
        ans=0;
        for(register int i=1;i<=n;++i)
        {
            for(register int j=1;j<=m;++j)
            {
                a[i][j].w=read();
            }
        }
        dfs(a[n][1].w,n,1);
    }
	fclose(stdin);
	fclose(stdout);
    return 0;
}
```
