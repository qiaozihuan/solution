省流：线段树优化动态规划。

考虑一个暴力，我们只关心两个数的值和处理到了第几个数，所以得出 $dp_{i,v1,v2}$，转移只需要枚举从哪来即可，离散化一遍即可四次方。

考虑到每个位置都至少有一个等于 $k_{i}$，直接去掉一维，得出 $dp_{i,v1}$，另一个数就是 $k_{i}$，转移也不需要枚举每种情况了了，找可以被达到的情况即可，也就是只需要枚举是从上一个数的 $k[i]$ 转移得到或者 $v_{i}$ 转移得到，得到三次方，显然可以滚动，得到 $dp_{i}$。

进一步我们观察一下实际上一次转移对着数组干了什么，从 $k_{i-1}$ 转移来实际上就是一次全局加，从另外一个数调整到 $k_{i}$ 就是 $pre_{j}$ 加 $k_{i}$ 和 $j$ 的绝对值，我们将式子拆开，发现我们根据比 $k_{i}$ 大或小维护两种情况即可。

线段树可以实现以上需要的功能。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=3e5+5;
int n,k[N],f[N],a[N],b[N],cnt;
struct node{
    int v1,v2,lazy,v;
}tree[N*4];
void pu(int i){
    tree[i].v1=min(tree[i<<1|1].v1,tree[i<<1].v1);
    tree[i].v2=min(tree[i<<1|1].v2,tree[i<<1].v2);
    tree[i].v=min(tree[i<<1|1].v,tree[i<<1].v);
}
void ad(int i,int x){
    tree[i].v1+=x;tree[i].v2+=x;tree[i].lazy+=x;tree[i].v+=x;
}
void pd(int i){
    int x=tree[i].lazy;tree[i].lazy=0;
    ad(i<<1,x);ad(i<<1|1,x);
}
void bl(int i,int l,int r){
    int md=l+r>>1;
    tree[i].v1=tree[i].v2=1e17;tree[i].v=1e17;
    if(l==0)tree[i].v1=tree[i].v2=0;
    if(l==r)return;
    bl(i<<1,l,md);
    bl(i<<1|1,md+1,r);
    pu(i);
}
void ud1(int i,int l,int r,int L,int R,int x){
    if(l>R||r<L)return;
    if(l>=L&&r<=R){
        ad(i,x);return;
    }
    pd(i);
    int md=l+r>>1;
    ud1(i<<1,l,md,L,R,x);
    ud1(i<<1|1,md+1,r,L,R,x);
    pu(i);
}
void ud2(int i,int l,int r,int pos,int x){
    if(l>pos||r<pos)return;
    if(l==r){
        tree[i].v1=min(tree[i].v1,x-a[l]);tree[i].v2=min(tree[i].v2,x+a[l]);tree[i].lazy=0;tree[i].v=min(tree[i].v,x);return;
    }
    int md=l+r>>1;
    pd(i);
    ud2(i<<1,l,md,pos,x);ud2(i<<1|1,md+1,r,pos,x);pu(i);
}
int qu1(int i,int l,int r,int L,int R){
    if(l>R||r<L)return 1e18;
    if(l>=L&&r<=R)return tree[i].v1;
    pd(i);int md=l+r>>1;
    return min(qu1(i<<1,l,md,L,R),qu1(i<<1|1,md+1,r,L,R));
}
int qu2(int i,int l,int r,int L,int R){
    if(l>R||r<L)return 1e18;
    if(l>=L&&r<=R)return tree[i].v2;
    pd(i);int md=l+r>>1;
    return min(qu2(i<<1,l,md,L,R),qu2(i<<1|1,md+1,r,L,R));
}
signed main(){
    cin>>n;for(int i=1;i<=n;i++)cin>>k[i],a[i]=b[i]=k[i];
    sort(a+1,a+n+1);
    cnt=unique(a+1,a+n+1)-a-1;
    for(int i=1;i<=n;i++)b[i]=lower_bound(a+1,a+cnt+1,b[i])-a;
    for(int i=1;i<=cnt+1;i++)f[i]=1e16;
    f[0]=0;
    bl(1,0,cnt);
    for(int i=1;i<=n;i++){
        int x=abs(k[i]-k[i-1]);
        f[i]=min(qu1(1,0,cnt,0,b[i])+k[i],qu2(1,0,cnt,b[i],cnt)-k[i]);
        ud1(1,0,cnt,0,cnt,x);
        ud2(1,0,cnt,b[i-1],f[i]);
    }
    cout<<tree[1].v;
    return 0;
}
```

:::
