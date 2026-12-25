首先可以用 cdq 或者线段树二分（后者复杂度更优）的求出当前 $i$ 左侧第一个满足条件的 $L_i$ 和右侧第一个满足条件的 $R_i$，那么当这个数要在某个区间中有贡献，就要满足 $L_i<l\le i\le r\le R_i$，我们考虑怎么计算这个贡献。

我们先把它拆成两个式子，分别是 $L_i+1\le l < i+1$ 和 $i\le r < R_i$。我们先只考虑第二个式子的话，只需要在树状数组上差分即可，然后在考虑第一个式子，我们可以把第一个式子看成是时间，然后就用扫描线做就可以了。

我打的是 cdq 的，常数有点大，加了归并排序优化
:::success[cpp]
```
#include <bits/stdc++.h>
using namespace std;
using ll = long long;
const int N=1e6;
struct node{int x,y,id,L,R;}a[N+10],tmp[N+10];
struct ask{int l,r,x,id,fl,d;}p[5*N+10];
int tr[N+10],mx[N+10],mi[N+10],ans[N+10];
void add(int x,int k){
    while(x<N+10) tr[x]+=k,x+=(x&(-x));
}
int query(int x){
    int res=0;
    while(x>0) res+=tr[x],x-=(x&(-x));
    return res;
}
void add_max(int x,int k){
    while(x<N+10) mx[x]=max(mx[x],k),x+=(x&(-x));
}
void add_max_clear(int x){
    while(x<N+10) mx[x]=0,x+=x&(-x);
}
int query_max(int x){
    int res=0;
    while(x>0) res=max(res,mx[x]),x-=(x&(-x));
    return res;
}
void add_min(int x,int k){
    while(x<N+10) mi[x]=min(mi[x],k),x+=(x&(-x));
}
void add_min_clear(int x){
    while(x<N+10) mi[x]=2e9,x+=x&(-x);
}
int query_min(int x){
    int res=2e9;
    while(x>0) res=min(res,mi[x]),x-=(x&(-x));
    return res;
}
bool cmp_x(const node &a,const node &b){
    if(a.x!=b.x) return a.x>b.x;
    return a.y>b.y;
}
bool cmp_id(const node &a,const node &b){
    return a.id>b.id;
}
bool cmp_l(const ask &a,const ask &b){
    if(a.l!=b.l) return a.l<b.l;
    return a.fl<b.fl;
}
void merge_x(int l,int mid,int r){
    int i=l,j=mid+1,k=l;
    while(i<=mid&&j<=r){
        if(cmp_x(a[i],a[j])) tmp[k++]=a[i++];
        else tmp[k++]=a[j++];
    }
    while(i<=mid) tmp[k++]=a[i++];
    while(j<=r) tmp[k++]=a[j++];
    for(int i=l;i<=r;i++) a[i]=tmp[i];
}
void cdql(int l,int r){
    if(l>=r) return;
    int mid=(l+r)>>1;
    cdql(l,mid);
    cdql(mid+1,r);
    int j=l-1;
    for(int i=mid+1;i<=r;i++){
        while(j<mid&&a[j+1].x>=a[i].x) j++,add_max(N-a[j].y+1,a[j].id);
        a[i].L=max(a[i].L,query_max(N-a[i].y+1));
    }
    for(int i=l;i<=j;i++) add_max_clear(N-a[i].y+1);
    merge_x(l,mid,r);
}
void cdqr(int l,int r){
    if(l>=r) return;
    int mid=(l+r)>>1;
    cdqr(l,mid);
    cdqr(mid+1,r);
    int j=l-1;
    for(int i=mid+1;i<=r;i++){
        while(j<mid&&a[j+1].x>=a[i].x) j++,add_min(N-a[j].y+1,a[j].id);
        a[i].R=min(a[i].R,query_min(N-a[i].y+1));
    }
    for(int i=l;i<=j;i++) add_min_clear(N-a[i].y+1);
    merge_x(l,mid,r);
}
int main() {
    ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
    int n,q,m;
    cin>>n>>q;
    for(int i=1;i<N+10;i++) mi[i]=2e9;
    for(int i=1;i<=n;i++) a[i].R=n+1;
    for(int i=1;i<=n;i++) cin>>a[i].x,a[i].id=i;
    for(int i=1;i<=n;i++) cin>>a[i].y;
    cdql(1,n);
    sort(a+1,a+1+n,cmp_id);
    cdqr(1,n);
    for(int i=1;i<=q;i++){
        cin>>p[i].l>>p[i].r;
        p[i].id=i;
        p[i].fl=1;
    }
    m=q;
    for(int i=1;i<=n;i++){
        int id=a[i].id;
        p[++m]={a[i].L+1,0,id,id,0,1};
        p[++m]={a[i].L+1,0,a[i].R,id,0,-1};
        p[++m]={id+1,0,id,id,0,-1};
        p[++m]={id+1,0,a[i].R,id,0,1};
    }
    sort(p+1,p+1+m,cmp_l);
    for(int i=1;i<=m;i++){
        if(p[i].fl==0){
            int x=p[i].x,d=p[i].d;
            add(x,d);
        }else{
            int x=p[i].r;
            ans[p[i].id]=query(x);
        }
    }
    for(int i=1;i<=q;i++) cout<<ans[i]<<"\n";
    return 0;
}
```
:::
