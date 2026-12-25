写发题解安慰我受伤的心灵。

这道题一眼瞅就跟仓库建设差不多，集会举办地一定在家庭处，在距离 $L$ 处建一个虚点。

设 $f_{i,j}$ 为考虑了前 $i$ 个家庭，第 $j$ 个举办地在第 $i$ 个家庭的路程开销总和最小值，答案为 $f_{n,4}$。

 $dp$ 式显然如下，其中 $sum_1$， $sum_2$ 是用来计算贡献的，自己手推一下就出来了。

$sum1_i=sum1_{i-1}+a_i$，$sum2_i=sum2_{i-1}+d_i \times a_i$

$f_{i,k}=\min(f_{i,k},f_{j,k-1}+d_i\times(sum1_i-sum1_j)-(sum2_i-sum2_j))$

你在一眼瞅就可以发现，这个式子可以斜率优化，化成如下形式

$d_i \times sum1_j+(f_{i,k}-d_i \times sum1_i+sum2_i)=f_{j,k-1}+sum2_j$

然后直接做就完了。

坑点：横坐标可能相同。

作者因为在 $1$ 处打成了 $k-1$，$2$ 处打成了 $\leq$ 遂调了 $40$ 分钟。

代码实现

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+10;
int n,m,q[N];
long long d[N],a[N],sum1[N],sum2[N],f[N][5];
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
long double X(int i)
{
    return sum1[i];
}
long double Y(int i,int k)
{
    return f[i][k]+sum2[i];//1
}
long double Slope(int i,int j,int k)
{
    if(X(i)==X(j))
        return 1e18;
    else
        return (Y(j,k)-Y(i,k))/(X(j)-X(i));
}
int main()
{
    n=read(),m=read();
    for(int i=1;i<=n;++i)
        d[i]=read(),a[i]=read();
    n++;
    d[n]=m,a[n]=0;
    for(int i=1;i<=n;++i)
        sum1[i]=sum1[i-1]+a[i],sum2[i]=sum2[i-1]+d[i]*a[i];
    memset(f,0x3f,sizeof(f));
    f[0][0]=0;
    for(int k=1;k<=4;++k)
    {
        int l=1,r=0;
        q[++r]=0;
        for(int i=1;i<=n;++i)
        {
            while(l<r&&Slope(q[r-1],q[r],k-1)>=Slope(q[r],i,k-1))//2
                r--;
            q[++r]=i;
            while(l<r&&Slope(q[l],q[l+1],k-1)<=d[i])
                l++;
            int j=q[l];
            f[i][k]=f[j][k-1]+d[i]*(sum1[i]-sum1[j])-(sum2[i]-sum2[j]);
        }
    }
    printf("%lld",f[n][4]);
    return 0;
}
```
