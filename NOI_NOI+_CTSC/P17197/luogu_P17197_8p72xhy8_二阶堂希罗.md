比较重要的一点是观察**一个点在什么条件下可以做出贡献**。那么我们考虑一个点和区间满足什么样的关系才会被删除。

首先我们模拟一遍整个序列，找到对于每一个点的三个因素：

 1. 被删除时的左端点 $lft$，也就是左边第一个大于他的数。

 2. 被删除时的右端点 $rgt$，也就是右边第一个大于他的数。

 3. 被删除时的时间 $tim$。

对于现在询问的子区间，如果 $lft,rgt$ 其中有一个不在区间内，则当前点缺少两边数字中的其中一个，不能被删除。如果不缺少，那么当前点在当前子区间被删除的时间一定和当前点在整个区间被删除的时间 $tim$ 相等。

具体一下这个条件，如果区间的端点是 $l,r$，时间是 $T$，则点 $i$ 被删除当且仅当：

 - $l \le lft$

 - $rgt \le r$

 - $tim \le T$。

可以发现这就是一个三维偏序问题，使用 CDQ 分治解决即可。

::::info[代码]
```cpp
#include<iostream>
#include<cstdio>
#include<queue>
#include<algorithm>
#define int long long
using namespace std;
int n,Q,a[200005],ans[200005],pre[200005],nxt[200005],stk[200005],top,lft[200005],rgt[200005],c[200005],tim[200005];
struct node{
    int l,r,t,id;
}q[400005],b[400005];
void update(int x,int v){
    while(x<=n+1) c[x]+=v,x+=(x&(-x));
}
int getsum(int x){
    int res=0;
    while(x>0) res+=c[x],x-=(x&(-x));
    return res;
}
void solve(int k,int l,int r){
    if(l==r) return;
    int mid=(l+r)/2,i=l,j=mid+1,tot=l;
    solve(k*2,l,mid),solve(k*2+1,mid+1,r);
    while(i<=mid||j<=r){
        if(j>r||(i<=mid&&q[i].r<=q[j].r)){
            if(q[i].id==0) update(q[i].t,1);
            b[tot++]=q[i];i++;
        }else{
            if(q[j].id!=0) ans[q[j].id]-=getsum(q[j].t);
            b[tot++]=q[j];j++;
        }
    }
    for(int o=l;o<=mid;o++) if(q[o].id==0) update(q[o].t,-1);
    for(int o=l;o<=r;o++) q[o]=b[o];
}
bool cmp(node x,node y){
    if(x.l==y.l) return x.id<y.id;
    return x.l>y.l;
}
signed main(){
    cin>>n>>Q;
    for(int i=1;i<=n;i++){
        cin>>a[i];
        lft[i]=i-1,rgt[i]=i+1;
        while(top>0&&a[stk[top]]<a[i]){
            nxt[stk[top]]=i;
            top--;
        }
        pre[i]=stk[top];stk[++top]=i;
    }
    while(top>0) nxt[stk[top]]=n+1,top--;
    queue<int>qq;
    for(int i=1;i<=n;i++){
        if(lft[i]==pre[i]&&rgt[i]==nxt[i]) tim[i]=1,qq.push(i);
        else tim[i]=n+1;
    }
    while(qq.size()){
        int x=qq.front();qq.pop();
        rgt[lft[x]]=rgt[x];
        lft[rgt[x]]=lft[x];
        if(tim[lft[x]]==n+1&&lft[lft[x]]==pre[lft[x]]&&rgt[lft[x]]==nxt[lft[x]]) tim[lft[x]]=tim[x]+1,qq.push(lft[x]);
        if(tim[rgt[x]]==n+1&&lft[rgt[x]]==pre[rgt[x]]&&rgt[rgt[x]]==nxt[rgt[x]]) tim[rgt[x]]=tim[x]+1,qq.push(rgt[x]);
    }
    for(int i=1;i<=n;i++) q[i]=(node){pre[i],nxt[i],tim[i],0};
    for(int i=1;i<=Q;i++){
        int l,r,t;cin>>l>>r>>t;
        q[n+i]={l,r,t,i};
        ans[i]=r-l+1;
    }
    sort(q+1,q+n+Q+1,cmp);
    solve(1,1,n+Q);
    for(int i=1;i<=Q;i++) cout<<ans[i]<<'\n';
    return 0;
}
```
::::
