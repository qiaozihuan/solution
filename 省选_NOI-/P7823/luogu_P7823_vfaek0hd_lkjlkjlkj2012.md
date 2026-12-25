### 思路
首先我们可以设 $f_{i,j,k}$ 表示第 $i$ 天，两个变量分别为 $j,k$ 时的最小代价。由于此时一定有一个变量等于 $a_i$，所以可以去掉一维。
此时的转移为：

1. $f_{i-1,j}+|a_i-a_{i-1}| \to f_{i,j}$
2. $f_{i-1,j}+|j-a_{i-1}| \to f_{i,a_{i-1}}$

注意到第一个转移是区间加，第二个则是单点更新，可以用线段树维护第二维。由于 $a_i,a_{i-1}$ 在转移时都已知，所以线段树只需维护 $\min(f_{i,j}+j)$ 和 $\min(f_{i,j}-j)$ 即可。又由于 $j$ 显然只能是 $0$ 或 $a_k$，所以可以离散化 $a$，减小常数（听说动态开点很难通过）。
### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int n,a[100005],b[100005];
struct Tree
{
    int a,b,f;
}t[400005];
Tree operator + (Tree a,Tree b)
{
    Tree c;
    c.f=0;
    c.a=min(a.a,b.a);
    c.b=min(a.b,b.b);
    return c;
}
void down(int x,int l,int r)
{
    t[x*2].a+=t[x].f;
    t[x*2+1].a+=t[x].f;
    t[x*2].b+=t[x].f;
    t[x*2+1].b+=t[x].f;
    t[x*2].f+=t[x].f;
    t[x*2+1].f+=t[x].f;
    t[x].f=0;
}
void modifya(int x,int l,int r,int ml,int mr,int k)
{
    if(ml<=l&&r<=mr)
    {
        t[x].a+=k;
        t[x].b+=k;
        t[x].f+=k;
        return;
    }
    int mid=(l+r)/2;
    down(x,l,r);
    if(ml<=mid)
        modifya(x*2,l,mid,ml,mr,k);
    if(mr>mid)
        modifya(x*2+1,mid+1,r,ml,mr,k);
    t[x]=t[x*2]+t[x*2+1];
}
void modifym(int x,int l,int r,int p,int k)
{
    if(l==r)
    {
        t[x].a=min(t[x].a,k+b[l]);
        t[x].b=min(t[x].b,k-b[l]);
        return;
    }
    int mid=(l+r)/2;
    down(x,l,r);
    if(p<=mid)
        modifym(x*2,l,mid,p,k);
    else
        modifym(x*2+1,mid+1,r,p,k);
    t[x]=t[x*2]+t[x*2+1];
}
Tree query(int x,int l,int r,int ql,int qr)
{
    if(ql<=l&&r<=qr)
        return t[x];
    int mid=(l+r)/2;
    Tree ans={(int)1e16,(int)1e16,0};
    down(x,l,r);
    if(ql<=mid)
        ans=ans+query(x*2,l,mid,ql,qr);
    if(qr>mid)
        ans=ans+query(x*2+1,mid+1,r,ql,qr);
    return ans;
}
int getans(int x,int l,int r)
{
    if(l==r)
        return t[x].b+b[l];
    int mid=(l+r)/2;
    down(x,l,r);
    return min(getans(x*2,l,mid),getans(x*2+1,mid+1,r));
}
signed main()
{
    cin>>n;
    for(int i=1;i<=n;i++)
        cin>>a[i],b[i]=a[i];
    sort(b+1,b+n+1);
    int m=unique(b+1,b+n+1)-b-1;
    for(int i=1;i<=n;i++)
        a[i]=lower_bound(b+1,b+m+1,a[i])-b;
    for(int i=1;i<=4*n+4;i++)
        t[i]={(int)1e16,(int)1e16,0};
    modifym(1,0,n,0,0);
    for(int i=1;i<=n;i++)
    {
        int bmn=query(1,0,n,0,a[i]).b;
        int amn=query(1,0,n,a[i],n).a;
        modifya(1,0,n,0,n,llabs(b[a[i]]-b[a[i-1]]));
        modifym(1,0,n,a[i-1],min(b[a[i]]+bmn,amn-b[a[i]]));
    }
    cout<<getans(1,0,n);
}
```
