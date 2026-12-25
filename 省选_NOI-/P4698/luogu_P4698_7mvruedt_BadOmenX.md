## 分析：

很容易想到的贪心，优先选择价值大且人数少的订单，对于每一个订单又优先选择容量小且花费小的房间。

所以先对房间和订单排序，房间按照容量与花费排序，订单按价值和人数排序。然后二分查找找到一个人数足够花费最小的房间，记录得到的收益，然后对所有收益排序取最大的 $o$ 个。

但问题在于一个房间可能已经被之前的订单占用了，所以用并查集维护一下，如果一个房间 $x$ 被使用了，就令 $fa_{x}$ 等于 $x−1$，因为显然这样是最优的。当然注意一下当搜到的房间的 $fa$ 为 $0$ 时不能记录。

## Code：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+7;
int n,m,o,fa[N],mon[N];
long long ans;
struct Room {
    int cos,p;
    bool operator < ( const Room A ) const {
        return p==A.p ? cos>A.cos : p>A.p; 
    }
}a[N];
struct Custom {
    int val,num;
    bool operator < ( const Custom A ) const {
        return val==A.val ? num<A.num : val>A.val;
    }
}b[N];
inline int read()
{
    int x=0; char ch=getchar();
    while( ch<'0' || ch>'9' ) ch=getchar();
    while( ch>='0' && ch<='9' ) {
        x=x*10+ch-'0'; ch=getchar();
    }
    return x;
}
int search(int v)
{
    int l=1, r=n, mid, ret=0;
    while( l<=r ) {
        mid=l+r>>1;
        if( a[mid].p>=v ) ret=mid, l=mid+1;
        else r=mid-1;
    }
    return ret;
}
int find(int x)
{
    return fa[x]==x ? x : fa[x]=find(fa[x]);
}
int main()
{
    n=read(), m=read(), o=read();
    for(int i=1; i<=n; ++i) {
        a[i].cos=read(), a[i].p=read(); fa[i]=i;
    }
    for(int i=1; i<=m; ++i) {
        b[i].val=read(), b[i].num=read();
    }
    sort(a+1,a+n+1); sort(b+1,b+m+1);
    //for(int i=1; i<=n; ++i) cout<<a[i].cos<<' '<<a[i].p<<'\n';
    //for(int i=1; i<=m; ++i) cout<<b[i].val<<' '<<b[i].num<<'\n';
    int x,tot=0,sum=0;
    for(int i=1; i<=m; ++i) {
        x=search(b[i].num);
        x=find(x);
        if( x ) {
            if( b[i].val-a[x].cos<=0 ) continue;
            mon[++tot]=(b[i].val-a[x].cos);
            fa[x]=x-1;
        }
    }
    sort(mon+1,mon+tot+1);
    for(int i=tot; i>0; --i) {
        ans+=mon[i]; sum++;
        if( sum==o ) break;
    }
    printf("%lld\n",ans);
    return 0;
}
```
