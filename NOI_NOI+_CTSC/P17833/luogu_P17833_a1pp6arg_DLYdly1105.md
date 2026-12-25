流泪流泪流泪流泪流泪，场上细节少判了一句没调出来，只能交个 $40$ 的暴力跑路了。

首先，我们设 $i$ 能一次跳到的最大的点为 $nxt_i$，能一次跳到 $i$ 的最小的点为 $pre_i$，从 $u$ 到 $v$ 的最短路径就是每次如果在点 $i$，就跳到 $\min(nxt_i,v)$，跳到 $v$ 就停止。

那么第二条最短路径一定是有一步本来要跳到 $nxt_i$，但是跳到了 $nxt_i-1$，而 $nxt_i-1$ 和 $nxt_i$ 到终点需要的最短步数相同，所以总步数也相同，我们称一对 $(x,y)$ 是可替换的当且仅当把原来最短路径上的 $y$ 替换成 $x$，总步数不变。

而为了只有恰好两条最短路径，我们要保证 $u$ 到 $v$ 的最短路径上只有恰好一对 $(nxt_i-1,nxt_i)$ 可替换且 $(nxt_i-2,nxt_i)$ 不可替换。

我们假设确定了终点 $v$，要计算合法的 $u$ 有多少个。

![](https://cdn.luogu.com.cn/upload/image_hosting/0ee8kjyq.webp)

如图，我们根据到 $v$ 的步数把 $v$ 以前的点分为几个大块，那么我们发现上面所说的 $(nxt_i-2,nxt_i)$ 在图里相当于只能经过每个块里第一个和第二个点，恰好一对 $(nxt_i-1,nxt_i)$ 可替换在图里相当于只能经过恰好一次一个块里的第二个点。

那么就可以来dp了，设 $f_{i,j=0/1,k=0/1}$ 表示第 $i$ 个点作为某个块里的第 $j+1$ 个点，不停地跳到 $\min(nxt_i,v)$，经过了 $k$ 次一个块里的第二个点，有多少种合法的终点。

```c++
#include<bits/stdc++.h>
using namespace std;
const int N=2e6+10;
int C,T,n,L,pre[N],nxt[N],f[N][2][2];
long long m,ans,a[N];
void solve(int l,int r)
{
    for(int v=r,x;v>=l;v--)
    {
        f[v][0][0]++;
        if(pre[v]+1<v)
        {
            x=pre[v]+1;
            if(nxt[x]==v)f[x][1][1]+=f[v][0][0];
            if(nxt[x]>v)f[x][1][1]++;
        }
        x=pre[v];
        if(nxt[x]==v)f[x][0][0]+=f[v][0][0],f[x][0][1]+=f[v][0][1];
        if(nxt[x]>v)f[x][0][0]++;
        if(nxt[x]==v+1)f[x][0][1]+=f[v+1][1][1];
        ans+=f[nxt[v]][0][1]+f[nxt[v]][1][1];
    }
    return;
}
int main()
{
    scanf("%d%d",&C,&T);
    while(T--)
    {
        scanf("%d%lld",&n,&m),ans=0;
        for(int i=1;i<=n;i++)
        {
            scanf("%lld",&a[i]),pre[i]=i;
            for(int j=0;j<2;j++)for(int k=0;k<2;k++)f[i][j][k]=0;
        }
        for(int l=1,r=0;l<=n;l++)
        {
            for(r=max(l,r);r<n&&a[r+1]-a[l]<=m;r++);
            nxt[l]=r,pre[r]=min(pre[r],l);
        }
        for(int i=n;i>1;i--)pre[i-1]=min(pre[i-1],pre[i]);
        L=1;
        for(int i=1;i<n;i++)if(a[i+1]-a[i]>m)solve(L,i),L=i+1;
        if(L<=n)solve(L,n);
        printf("%lld\n",ans);
    }
    return 0;
}
```
