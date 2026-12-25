题目大意：有一个 $n \times n$ 的矩阵和若干个 $m$ 种颜色的小球，每个格子中都有若干种小球。给出两种询问，询问 $1$ 是污染 $(x,y)$ ，询问 $2$ 是有多大的概率选到 $k \times k$ 的矩阵满足没有被污染且小球颜色种类大于等于 $k$ 。（个人简化的体面）

题目思路：

观察到一种颜色的小球个数很少，所以我们可以容斥对每个 $k \times k$ 的矩阵做贡献，具体而言，我们对于若干个点，找到框住它们的最小矩阵，然后对可以框住这个矩阵的 $k \times k$ 矩阵做贡献，记得把一个矩阵的答案存在左上角，然后用树状数组来统计并回答询问，这一部分的时间复杂度为 $\mathcal O(2^Sm)$。

对于操作 $1$ ，我们需要找出可以框住这个点的所有矩阵并把它的答案从树状数组中删除，因为每个位置的答案只会被删一次，所以这部分的时间复杂度为 $\mathcal O(n^2\log m)$ ，需要用并查集维护。

这道题的易错点：

1. 并查集数组要多初始化 $1$ 位。
2. $v_i$ 很大，但树状数组只会开 $m$ 位。
3. 操作 $1$ 中删的点的 $x,y$ 均需小于等于 $n-k+1$ 。

代码实现

```cpp
#include<bits/stdc++.h>
#define lowbit(x) x&(-x)
using namespace std;
const int N=3000+10;
const int M=1e5+10;
int n,m,k,q,a[N][N],cnt[N],fa[N][N];
int t[M];
struct node
{
    int x,y;
}s[10];
void tadd(int x,int v)
{
    if(!x)  
        return ;
    for(int i=x;i<=M-10;i+=lowbit(i))
        t[i]+=v;
}
int ask(int x)
{
    int sum=0;
    for(int i=x;i;i-=lowbit(i))
        sum+=t[i];
    return sum;
}
int fd(int i,int x)
{
    if(fa[i][x]==x)
        return x;
    else
        return fa[i][x]=fd(i,fa[i][x]);
}
int read()
{
    int s=0,w=1;
    char ch=getchar();
    while(ch<'0'||ch>'9')
    {
        if(ch=='-')
            w=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9')
        s=s*10+(ch-'0'),ch=getchar();
    return s*w;
}
void add(int x,int y,int xx,int yy,int v)
{
    a[x][y]+=v;
    a[xx+1][y]-=v;
    a[x][yy+1]-=v;
    a[xx+1][yy+1]+=v;
}
void work(int l,int val)    
{
    int minx=n+1,maxx=0,miny=n+1,maxy=0;
    for(int j=0;j<l;++j)
        if((val>>j)&1)
            minx=min(minx,s[j+1].x),maxx=max(maxx,s[j+1].x),miny=min(miny,s[j+1].y),maxy=max(maxy,s[j+1].y);
    int x=max(1,maxx-k+1),y=max(1,maxy-k+1),cnt=0,v=0;
    while(val)
        cnt+=(val&1),val>>=1;
    if(cnt&1)
        v=1;
    else
        v=-1;
    if(x<=minx&&y<=miny)
        add(x,y,minx,miny,v);
}
int main()
{   
    n=read(),k=read(),m=read();
    for(int i=1;i<=m;++i)
    {
        int l=read();
        for(int j=1;j<=l;++j)   
            s[j]=(node){read(),read()};
        for(int j=1;j<(1<<l);++j)
            work(l,j);
    }
    for(int i=1;i<=n;++i)
        for(int j=1;j<=n+1;++j)
            fa[i][j]=j;
    for(int i=1;i<=n;++i)
        for(int j=1;j<=n;++j)
            a[i][j]=a[i][j]+a[i-1][j]+a[i][j-1]-a[i-1][j-1];
    for(int i=1;i<=n-k+1;++i)
        for(int j=1;j<=n-k+1;++j)
            tadd(a[i][j],1);
    q=read();
    while(q--)
    {
        int opt=read();
        if(opt==1)
        {
            int xx=read(),yy=read();
            int x=max(1,xx-k+1),y=max(1,yy-k+1);
            xx=min(xx,n-k+1);yy=min(yy,n-k+1);
            for(int i=x;i<=xx;++i)
            {
                int j=fd(i,fa[i][y]);
                while(j<=yy)
                {
                    tadd(a[i][j],-1);
                    int k=fd(i,j+1);
                    fa[i][j]=k;
                    j=k;
                }
            }
        }
        else
        {
            int v=read();
            if(v>M-10)
            {
                printf("0.00000\n");
                continue;
            }
            double ans=ask(M-10)-ask(v-1);
            ans=1.0*ans/(1.0*(n-k+1)*(n-k+1));
            printf("%.5lf\n",ans);
        }
    }
    return 0;
}
```
