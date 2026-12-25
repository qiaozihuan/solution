四维偏序，并求带权最长上升子序列。

通常解决偏序问题会有两种方式，一种是 K-D Tree，能做到时间复杂度为 $O(n^{1-\frac{1}{k}})$ 单次查询；一种是 cdq 分治，能做到 poly log 的复杂度。

本题解采用 cdq 分治。

不妨先考虑三维偏序是怎么 cdq 分治的，我们先对其中一维排序，对第二维分治，对第三维用数据结构维护。同样类比二维偏序，我们是对其中一维偏序，对第二维用数据结构维护。所以实际上排序和较为简单的数据结构都只能处理一维，像树套树等数据结构可以处理两维，但是比较难写。

所以除了第一维和最后一维，其余的维就只有通过 cdq 分治解决。

cdq 分治需要考虑三部分，其中左右两边独立的答案递归求解，左边对右边的贡献用一些方式求。

考虑还是对第一维排序，然后先对第二维 cdq 分治，如果要求左边对右边的贡献，我们则是再对整个区间排序（按第二维），然后再 cdq 分治，这样问题就变成了三维偏序，可以用三维偏序的方式解决。

所以高位偏序问题的 cdq 套 cdq 实际上是每层左半部分对右半部分的贡献用下一层 cdq 分治算。这也造成中间部分的代码基本相似，非常好写。

复杂度为 $O(n\log^{d+1} n)$，其中 $d$ 为 cdq 分治套的层数。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define __MY_TEST__ 0
#define int long long
#define sort stable_sort
inline int read()
{
    int re=0,f=1;
    char ch=getchar();
    while(!isdigit(ch)){if(ch=='-') f=-1; ch=getchar();}
    while( isdigit(ch)) re=(re<<3)+(re<<1)+(ch^48),ch=getchar();
    return re*f;
}
const int N=100005;
array<int,7>a[N];
bool fg[N];
int un[N<<3],tot;
struct BIT
{

int c[N];
void init()
{
    for(int i=1;i<=tot;i++) c[i]=-1e16;
}
int lowbit(int x)
{
    return x&(-x);
}
void add(int x,int xx)
{
    while(x<=tot) c[x]=max(c[x],xx),x+=lowbit(x);
}
void init(int x)
{
    while(x<=tot) c[x]=-1e16,x+=lowbit(x);
}
int ask(int x)
{
    int re=-1e16;
    while(x) re=max(re,c[x]),x-=lowbit(x);
    return re;
}

}t;
void cdq2(int l,int r)
{
    if(l==r) return ;
    int mid=(l+r)>>1;
    cdq2(l,mid);
    sort(a+l,a+mid+1,[&](array<int,7>x,array<int,7>y)
    {
        for(int i=2;i<3;i++) if(x[i]!=y[i]) return x[i]<y[i];
        return x[3]<y[3];
    });
    sort(a+mid+1,a+r+1,[&](array<int,7>x,array<int,7>y)
    {
        for(int i=2;i<3;i++) if(x[i]!=y[i]) return x[i]<y[i];
        return x[3]<y[3];
    });
    int i=l,j=mid+1;
    while(j<=r)
    {
        while(i<=mid&&a[i][2]<=a[j][2])
        {
            if(!a[i][5]) t.add(a[i][3],a[i][6]);
            i++;
        }
        if(a[j][5]) a[j][6]=max(a[j][6],a[j][4]+t.ask(a[j][3]));
        j++;
    }
    for(int j=l;j<i;j++) if(!a[j][5]) t.init(a[j][3]);
    sort(a+l,a+r+1,[&](array<int,7>x,array<int,7>y)
    {
        for(int i=1;i<3;i++) if(x[i]!=y[i]) return x[i]<y[i];
        return x[3]<y[3];
    });
    cdq2(mid+1,r);
}
void cdq(int l,int r)
{
    if(l==r) return ;
    int mid=(l+r)>>1;
    cdq(l,mid);
    for(int i=l;i<=mid;i++) a[i][5]=0;
    for(int i=mid+1;i<=r;i++) a[i][5]=1;
    sort(a+l,a+r+1,[&](array<int,7>x,array<int,7>y)
    {
        for(int i=1;i<3;i++) if(x[i]!=y[i]) return x[i]<y[i];
        return x[3]<y[3];
    });
    cdq2(l,r);
    sort(a+l,a+r+1,[&](array<int,7>x,array<int,7>y)
    {
        for(int i=0;i<3;i++) if(x[i]!=y[i]) return x[i]<y[i];
        return x[3]<y[3];
    });
    cdq(mid+1,r);
}
signed main(){
#if __MY_TEST__
    freopen(".in","r",stdin);
    freopen(".out","w",stdout);
#endif
    int n=read();
    for(int i=1;i<=n;i++)
    {
        for(int j=0;j<4;j++) a[i][j]=read();
        un[++tot]=a[i][3];
        a[i][6]=a[i][4]=read();
    }
    sort(un+1,un+tot+1);
    tot=unique(un+1,un+tot+1)-un-1;
    for(int i=1;i<=n;i++) a[i][3]=lower_bound(un+1,un+tot+1,a[i][3])-un;
    sort(a+1,a+n+1,[&](array<int,7>x,array<int,7>y)
    {
        for(int i=0;i<3;i++) if(x[i]!=y[i]) return x[i]<y[i];
        return x[3]<y[3];
    });
    t.init();
    cdq(1,n);
    int ans=-1e16;
    for(int i=1;i<=n;i++) ans=max(ans,a[i][6]);
    cout<<ans<<endl;
}
```
