进行一步转化，将边序列倍长。考虑对于每个 $l$，求出最近的 $r$，使得 $\left[l,r\right]$ 内的边存在时，图中存在奇环。容易发现有单调性，于是可以用 LCT 配合双指针，但这太难了。考虑并查集。发现我们并不能删去左端点，于是可以使用整体二分，但这太难了。考虑到一个技巧： [【UR #23】地铁规划](https://uoj.ac/problem/693)。但这太难了。我们可以用线段树分治。

具体地，我们用线段树分治维护连边。初始我们不往线段树上放置连边。我们现在处理 $l=1$，暴力向右推动指针至最近的合法的 $r$。在指针移动途中，设现在移动到了 $r'$，根据单调性，$\left[l,r'\right]$ 间的点必然需要 $r'$ 这条边，于是将 $r'$ 加到这个区间上即可。


```cpp
#include<bits/stdc++.h>
#define ls mid<<1
#define rs mid<<1|1
using namespace std;
using pii=pair<int,int>;
const int N=2e5+3,INF=0x3f3f3f3f;
pii st[N*10],e[N*2];
int fa[N*2],d[N*2],R[N*2];
int n,m,q,top;
vector<int>t[N*4];
int find(int x){return fa[x]^x?find(fa[x]):x;}
void merge(int x,int y){
    if(x==y)return;
    if(d[x]>d[y])swap(x,y);
    int k=d[x]==d[y];
    st[++top]={x,k};
    fa[x]=y;d[y]+=k;
}
int add(int i){
    auto [u,v]=e[i];
    int k1=find(u),k2=find(u+n),k3=find(v),k4=find(v+n);
    merge(k1,k4);merge(k2,k3);
    return fa[k1]==fa[k2]||fa[k3]==fa[k4];
}
void upd(int x,int y,int k,int l=1,int r=2*m,int p=1){
    if(x<=l&&r<=y)return t[p].push_back(k);
    int mid=l+r>>1;
    if(x<=mid)upd(x,y,k,l,mid,ls);
    if(y>mid)upd(x,y,k,mid+1,r,rs);
}
void undo(int old){
    while(top>old){
        auto [x,del]=st[top--];
        d[fa[x]]-=del;fa[x]=x;
    }
}
void solve(int k,int l=1,int r=2*m,int p=1){
    int old=top;
    for(auto x:t[p]){
        if(k)break;
        k=add(x);
    }
    if(l==r){
        R[l]=R[l-1];
        while(!k&&R[l]<2*m){
            k=add(++R[l]);
            if(l<2*m)upd(l+1,min(R[l],2*m),R[l]);
        }
        if(!k)R[l]=INF;
    }else{
        int mid=l+r>>1;
        solve(k,l,mid,ls);
        solve(k,mid+1,r,rs);
    }
    undo(old);
}
int main(){
    int u,v,w,x,y,z;
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>m>>q;
    for(int i=1;i<=m;++i)cin>>x>>y,e[i]=e[i+m]={x,y};
    iota(fa+1,fa+1+2*n,1);solve(0);
    for(;q--;)cin>>x>>y,puts(R[y+1]<=x+m-1?"YES":"NO");
    return 0;
}
```

当然也可以不转化题意，跑的非常快：


```cpp
#include<bits/stdc++.h>
#define ls mid<<1
#define rs mid<<1|1
using namespace std;
using pii=pair<int,int>;
const int N=2e5+3;
pii st[N*10],e[N];
int d[N*2],R[N],fa[N*2];
vector<int>t[N*4];
int n,m,q,top;
int find(int x){return fa[x]^x?find(fa[x]):x;}
void merge(int x,int y){
    if(x==y)return;
    if(d[x]>d[y])swap(x,y);
    int k=d[x]==d[y];
    st[++top]={x,k};
    fa[x]=y;d[y]+=k;
}
int add(int i){
    auto [u,v]=e[i];
    int k1=find(u),k2=find(u+n),k3=find(v),k4=find(v+n);
    merge(k1,k4);merge(k2,k3);
    return fa[k1]==fa[k2]||fa[k3]==fa[k4];
}
void upd(int x,int y,int k,int l=1,int r=m,int p=1){
    if(x<=l&&r<=y)return t[p].push_back(k);
    int mid=l+r>>1;
    if(x<=mid)upd(x,y,k,l,mid,ls);
    if(y>mid)upd(x,y,k,mid+1,r,rs);
}
void solve(int k,int l,int r,int p){
    int old=top;
    for(auto x:t[p]){
        if(k)break;
        k=add(x);
    }
    if(l==r){
        R[l]=R[l+1];
        while(!k&&R[l]>=l){
            if(l>1)upd(1,l-1,R[l]);
            k=add(R[l]--);
        }
    }else{
        int mid=l+r>>1;
        solve(k,mid+1,r,rs);
        solve(k,l,mid,ls);
    }
    while(top>old){
        auto [x,del]=st[top--];
        d[fa[x]]-=del;fa[x]=x;
    }
}
int main(){
    int u,v,w,x,y,z;
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>m>>q;
    for(int i=1;i<=m;++i)cin>>x>>y,e[i]={x,y};
    for(int i=1;i<m;++i)upd(i+1,m,i);
    iota(fa,fa+1+2*n,0);R[m+1]=m;solve(0,1,m,1);
    for(int i=1;i<=q;++i)cin>>x>>y,puts(y<=R[x]?"YES":"NO");
    return 0;
}
```
