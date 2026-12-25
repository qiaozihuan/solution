不好想的构造题。~~足足想了我两个小时。~~

首先我们可以一眼看出，对于非负整数，肯定要与前面所有数连上才是最优的。而对于负数，往前连的边肯定越少越好。~~毕竟加正数变大，加负数变小。~~

于是我们就将任务转化成了：在负数往前连边尽可能少，权值和尽可能小的情况下，保证图的连通。我们继续分析，对于一个负数：如果它后面有比它还大的数，那肯定将它与这个最大的数相连，这样即保证了最大边权，这个负数点也没有被孤立；若后面没有比它大的数了，那它肯定要往前连一条边，使所有连上它的点（包括自己）与前面的联通块相连。这样我们就处理处理出了每一个点往前连了多少条边，即对与每一个点的逆序对数量。我们把它用数组记录下来，可以证明（用数学归纳法即可）一定可以构造出一组排列满足这个数组记录的逆序对数量。

得出逆序对数量数组后，从后往前扫，用树状数组上倍增即可构造出一种方案。时间复杂度 $O(n\log{n})$ 即可解决。
```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
#define int long long//十年OI一场空，不开__见祖宗
#define double long double
#define unisgne dunsigned int
using namespace std;
using namespace __gnu_cxx;
using namespace __gnu_pbds;
int t,n,ans,maxx,a[200005],w[200005],id[200005],lg[200005],tre[200005],num[200005];
int read()
{
    int x=0,op=1;
    char c=getchar();
    while(c<'0'||c>'9')
    {
        if(c=='-')op=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9')
    {
        x=(x<<1)+(x<<3)+(c^48);
        c=getchar();
    }
    return x*op;
}
void write(int x)
{
    if(x<0)
    {
        x*=-1;
        putchar('-');
    }
    if(x>=10)write(x/10);
    putchar(x%10+'0');
    return;
}
int lowbit(int x)
{
    int i=x&(-x);
    return i;
}
void update(int x,int k)
{
    while(x<=n)
    {
        tre[x]+=k;
        x+=lowbit(x);
    }
    return;
}
signed main()
{
    t=read();
    while(t--)
    {
        n=read();//多测不清空，爆零两行泪
        ans=0;maxx=-2e18;
        fill(w+1,w+n+1,0);
        fill(tre+1,tre+n+1,0);
        for(int i=2;i<=n;i++)
            lg[i]=lg[i/2]+1;
        for(int i=1;i<=n;i++)
            a[i]=read();
        for(int i=n;i>=1;i--)//处理后缀最大值位置数组
            if(a[i]>maxx)
            {
                id[i]=i;
                maxx=a[i];
            }
            else id[i]=id[i+1];
        for(int i=2;i<=n;i++)
            if(a[i]>=0)//非负数全连
                w[i]=i-1;
            else if(i==id[i])//若后面没有比它大的数了，往前连一条边
                w[i]++;
            else w[id[i]]++;//如果它后面有比它还大的数，将它与这个最大的数相连
        for(int i=1;i<=n;i++)//计算最大值
            ans+=w[i]*a[i];
        write(ans);
        putchar('\n');
        for(int i=1;i<=n;i++)//树状数组O(n)建树
        {
            tre[i]++;
            if(i+lowbit(i)<=n)
                tre[i+lowbit(i)]+=tre[i];
        }
        for(int i=n;i>=1;i--)//这里采用前将w[]数组记录的答案当正序对进行构造，最后进行转换的思路
        {
            int it=0,cnt=0;
            for(int j=lg[n];j>=0;j--)
                if(it+(1<<j)<=n&&cnt+tre[it+(1<<j)]<=w[i])//倍增
                   it+=(1<<j),cnt+=tre[it];
            num[i]=it+1;
            update(it+1,-1);//删除用过的数
        }
        for(int i=1;i<=n;i++)
        {
            write(n+1-num[i]);//转换
            putchar(' ');
        }
        putchar('\n');
    }
    return 0;
}
```
~~求过TAT。~~
