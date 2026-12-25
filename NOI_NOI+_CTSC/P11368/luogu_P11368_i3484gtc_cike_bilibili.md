# 思路
看到每一次把 $a$ 数组累加到 $b$ 数组就可以想到大概是个历史版本和问题，考虑转化问题。

操作是单点修改操作，可以发现每一次修改都有一个时间维度的生效区间，设第 $i$ 次操作 $(x_i,y_i)$ 的生效区间是 $[i,j]$，那么它的含义就是将矩形 $x \in [i,j],y \in [x_i,n]$ 对 $y_i$ 取 max。

因为 max 是不可差分的，所以直接在 $i$ 和 $j+1$ 的位置打标记不是很好做，但我们发现如果不在时间维度上考虑，正难则反地在序列下标上考虑，发现每次都是在版本后缀上区间取 max，这样就好做了，在序列下标上扫描线时用 beats 维护历史版本和。

简单提一下历史版本和的做法，维护一个 $c$ 数组表示 $h_i-t \times a_i$，推一下式子发现都是 $a$ 和 $c$ 数组都是区间加（beats 上的操作也可以看作区间加），就能直接维护了。

# Code


```cpp
#include <bits/stdc++.h>
#define int long long
#define ls (i<<1)
#define rs (i<<1|1)
#define ll long long
#define ull unsigned long long
using namespace std;
inline int read(){
    int ans=0,w=1;
    char ch=getchar();
    while(ch<48||ch>57){
       if(ch=='-')w=-1;
       ch=getchar();
    }
    while(ch>=48&&ch<=57){
       ans=(ans<<1)+(ans<<3)+ch-48;
       ch=getchar();
    }
    return w*ans;
}
const int INF=1e9;
int n,m;
int lst[1000005];
int a[1000005];
struct to_add{
    int l,r,pos,val;
    bool operator<(const to_add &a)const{
        if(pos==a.pos)return l<a.l;
        return pos<a.pos;
    }
}ta[4000005];
int top;
struct tree{
    int l,r;
    int mn,se,cnt;
    int a,c;//a是sum
    int tag;
    int taga,tagc;
}tree[4000005];
void pushup(int i){
    tree[i].a=tree[ls].a+tree[rs].a;
    tree[i].c=tree[ls].c+tree[rs].c;
    tree[i].mn=min(tree[ls].mn,tree[rs].mn);
    tree[i].cnt=0;
    if(tree[ls].mn==tree[i].mn)tree[i].cnt+=tree[ls].cnt;
    if(tree[rs].mn==tree[i].mn)tree[i].cnt+=tree[rs].cnt;
    tree[i].se=INF;
    if(tree[ls].mn!=tree[i].mn)tree[i].se=min(tree[ls].mn,tree[i].se);
    if(tree[ls].se!=tree[i].mn)tree[i].se=min(tree[ls].se,tree[i].se);
    if(tree[rs].mn!=tree[i].mn)tree[i].se=min(tree[rs].mn,tree[i].se);
    if(tree[rs].se!=tree[i].mn)tree[i].se=min(tree[rs].se,tree[i].se);
}
void pushtag(int x,int val,int taga,int tagc){
    if(tree[x].mn<val){
        tree[x].mn=val;
        tree[x].a+=taga*tree[x].cnt;
        tree[x].c+=tagc*tree[x].cnt;
        tree[x].taga+=taga;
        tree[x].tagc+=tagc;
        tree[x].tag=val;
    }
}
void pushdown(int i){
    if(tree[i].tag){
        pushtag(ls,tree[i].tag,tree[i].taga,tree[i].tagc);
        pushtag(rs,tree[i].tag,tree[i].taga,tree[i].tagc);
        tree[i].tag=tree[i].taga=tree[i].tagc=0;
    }
}
void build(int i,int l,int r){
    tree[i].l=l,tree[i].r=r;
    tree[i].tag=0;
    if(l==r){
        tree[i].mn=0,tree[i].se=INF;
        tree[i].cnt=1;
        return;
    }
    int mid=l+r>>1;
    build(ls,l,mid),build(rs,mid+1,r);
    pushup(i);
}
void add(int i,int l,int r,int val,int T){
    if(tree[i].l>r||tree[i].r<l)return;
    if(val<=tree[i].mn)return;
    if(tree[i].l>=l&&tree[i].r<=r&&val>tree[i].mn&&val<tree[i].se){
        pushtag(i,val,val-tree[i].mn,-T*(val-tree[i].mn));
        return;
    }
    pushdown(i);
    add(ls,l,r,val,T),add(rs,l,r,val,T);
    pushup(i);
}
int ask(int i,int l,int r,int t){
    if(tree[i].l>r||tree[i].r<l)return 0;
    if(tree[i].l>=l&&tree[i].r<=r)return tree[i].a*(t+1)+tree[i].c;
    pushdown(i);
    return ask(ls,l,r,t)+ask(rs,l,r,t);
}
vector<int>q[1000005];
int ans[1000005];
signed main(){
    n=read(),m=read();
    for(int i=1;i<=n;i++)lst[i]=1;
    for(int i=1;i<=m;i++){
        int x=read(),y=read();
        if(i-1)ta[++top]={lst[x],i-1,x,a[x]};
        lst[x]=i;
        a[x]=y;
        q[x].push_back(i);
    }
    for(int i=1;i<=n;i++){
        ta[++top]={lst[i],m,i,a[i]};
    }
    sort(ta+1,ta+1+top);
    int now=1;
    build(1,1,m);
    for(int i=1;i<=n;i++){
        while(now<=top&&ta[now].pos<=i){
            add(1,ta[now].l,ta[now].r,ta[now].val,i);
            ++now;
        }
        for(int j:q[i]){
            ans[j]=ask(1,1,j,i);
        }
    }
    for(int i=1;i<=m;i++)cout<<ans[i]<<'\n';
    return 0;
}
```
