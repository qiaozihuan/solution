很无聊的题啊。写的时候感觉很恶心，写完发现还挺短。

发现这题就是个模拟题。首先对于每种颜色，我们可以用栈直接维护匹配。因为我们肯定是留前面的 $0$ 和后面的 $1$ 更优。然后对于所有没匹配上的位置，我们再拉到外面做一个匹配就可以得到答案了。

考虑对于每个颜色，维护一个计数器 $x$。遇到一个该颜色的 $0$ 就令 $x$ 减一，遇到一个该颜色的 $1$ 就令 $x$ 加一，否则 $x$ 不变。很显然，这种颜色的匹配数就是 $1$ 的个数减去 $x$ 序列的最大值。而所有未匹配的 $1$ 的位置就是 $x$ 序列前缀最大值的位置。

我们希望直接维护 $x$ 序列的权值并实时维护所有未匹配的位置。考虑修改。当我们在 $p$ 处加入 $1$ 或者删去 $0$ 时，相当于对序列 $p$ 到 $n$ 的后缀权值加一。设 $1$ 到 $p-1$ 的权值最大值为 $w$，那么我们可能会多出一个前缀最大值为 $w+1$ 的位置没匹配上。只需要找到第一个权值为 $w+1$ 的位置就行。

加入 $0$ 删去 $1$ 同理。对于找到所有未匹配的 $0$ 的位置，我们只需要把序列反过来做一遍就行。

于是我们使用动态开点线段树维护区间加一，区间最大值，并支持在线段树上二分就行。时间复杂度 $O(n \log n)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define pi pair<int,int>
#define vec vector<int>
#define pb push_back
void in(int &x){
    int f=1;x=0;
    char c=getchar();
    while(!isdigit(c)&&c!='-')c=getchar();
    if(c=='-')f=-1,c=getchar();
    while(isdigit(c))x=x*10+c-'0',c=getchar();
    x*=f;
}
int t,n,m,k,x,y,z,sum,a[200005],b[200005];
int rtl[200005],rtr[200005],RT;
int tot,ls[40000005],rs[40000005];
int mx[40000005],tag[40000005];
void pushup(int x){
    mx[x]=-1e9;
    if(ls[x])mx[x]=max(mx[x],mx[ls[x]]);
    if(rs[x])mx[x]=max(mx[x],mx[rs[x]]);
}
void down(int x,int v){
    mx[x]+=v;tag[x]+=v;
}
void pushdown(int x){
    if(!ls[x])ls[x]=++tot;
    if(!rs[x])rs[x]=++tot;
    down(ls[x],tag[x]);
    down(rs[x],tag[x]);
    tag[x]=0;
}
void upd(int l,int r,int &u,int ql,int qr,int k){
    if(!u)u=++tot;
    if(ql<=l&&r<=qr){down(u,k);return;}
    int mid=(l+r)/2;pushdown(u);
    if(ql<=mid)upd(l,mid,ls[u],ql,qr,k);
    if(mid+1<=qr)upd(mid+1,r,rs[u],ql,qr,k);
    pushup(u);
}
int find(int l,int r,int u,int k){
    if(mx[u]<k)return -1;
    if(l==r)return l;
    int mid=(l+r)/2,ans=-1;pushdown(u);
    ans=find(l,mid,ls[u],k);
    if(ans==-1)ans=find(mid+1,r,rs[u],k);
    return ans;
}
int query(int l,int r,int u,int ql,int qr){
    if(ql>qr||!u)return -1e9;
   if(ql<=l&&r<=qr)return mx[u];
    int mid=(l+r)/2,ans=0;pushdown(u);
    if(ql<=mid)ans=max(ans,query(l,mid,ls[u],ql,qr));
    if(mid+1<=qr)ans=max(ans,query(mid+1,r,rs[u],ql,qr));
    return ans;
}
void add0(int c,int x){
    sum+=max(0,mx[rtl[c]]);
    int w=query(1,n,rtl[c],1,x-1);w=max(w,0);
    int u=find(1,n,rtl[c],w+1);
    upd(1,n,rtl[c],x,n,-1);
    if(u!=-1)upd(1,n,RT,u,n,-1),sum--;
    x=n-x+1;w=query(1,n,rtr[c],1,x-1);w=max(w,0);
    upd(1,n,rtr[c],x,n,1);
    u=find(1,n,rtr[c],w+1);
    if(u!=-1)upd(1,n,RT,n-u+1,n,-1);
    sum-=max(0,mx[rtl[c]]);
}
void add1(int c,int x){
    sum+=max(0,mx[rtl[c]]);
    int w=query(1,n,rtl[c],1,x-1);w=max(w,0);
    upd(1,n,rtl[c],x,n,1);
    int u=find(1,n,rtl[c],w+1);
    if(u!=-1)upd(1,n,RT,u,n,1),sum++;
    x=n-x+1;w=query(1,n,rtr[c],1,x-1);w=max(w,0);
    u=find(1,n,rtr[c],w+1);
    upd(1,n,rtr[c],x,n,-1);
    if(u!=-1)upd(1,n,RT,n-u+1,n,1);
    sum-=max(0,mx[rtl[c]]);
}
signed main(){
    in(n);in(m);sum=0;
    for(int i=1;i<=n;i++)in(a[i]);
    for(int i=1;i<=n;i++)in(b[i]);
    for(int i=1;i<=n;i++){
        if(!b[i])add0(a[i],i);
        else add1(a[i],i),sum++;
    }
    printf("%d\n",sum-max(0,mx[RT]));
    while(m--){
        in(x);in(y);in(z);
        if(!b[x])add1(a[x],x);
        else add0(a[x],x),sum--;
        b[x]=z;a[x]=y;
        if(!b[x])add0(a[x],x);
        else add1(a[x],x),sum++;
        printf("%d\n",sum-max(mx[RT],0));
    }
}
```
