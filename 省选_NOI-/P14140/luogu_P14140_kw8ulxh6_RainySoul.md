非常套路题。

首先离线询问，对右端点 $r$ 扫描线，答案线段树上的叶子节点存选择 $[j,r]$ 这段的答案。

考虑加入一个数 $a_r$ 的会对哪些区间造成贡献，设 $res$ 为前缀中第 $k$ 个小于 $a_r$ 的数的位置，左端点落在在 $[res+1,r]$ 时 $a_r$ 都是可被选择的，于是对这段做一个区间加 $1$。

然后就是查询前缀中第 $k$ 个小于 $a_r$ 的数的位置，这个随便上数据结构搞一搞就可以了。我选择对值域扫描线，从小到大一个一个 $a$ 加入，然后写线段树上二分统计答案。

时间复杂度 $O((n+q)\log n)$。开大时限之后线段树已经不需要卡常了。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1000010;

inline int read(){
    int x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=x*10+c-'0';
        c=getchar();
    }
    return x*f;
}

struct zyx{
    int l,loc;
};
vector<zyx> v[N];

int n,k,q,a[N],co[N],back[N],chaxun[N];

struct SegmentTree{
    int w[N<<2];
    void pushup(int u){
        w[u]=w[u*2]+w[u*2+1];
    }
    void add(int u,int l,int r,int x){
        if(l==r){
            w[u]++;
            return;
        }
        int mid=(l+r)>>1;
        if(x<=mid)add(u*2,l,mid,x);
        else add(u*2+1,mid+1,r,x);
        pushup(u);
    }
    int querycnt(int u,int l,int r,int x,int y){
        if(x<=l&&r<=y){
            return w[u];
        }
        int mid=(l+r)>>1;
        int res=0;
        if(x<=mid)res+=querycnt(u*2,l,mid,x,y);
        if(y>mid)res+=querycnt(u*2+1,mid+1,r,x,y);
        return res;
    }
    int queryrank(int u,int l,int r,int y,int &k){
        if(r<=y&&w[u]<k){
            k-=w[u];
            return 0;
        }
        if(l==r)return l;
        int mid=(l+r)>>1;
        if(y<=mid)return queryrank(u*2,l,mid,y,k);
        int now=queryrank(u*2+1,mid+1,r,y,k);
        if(now==0)now=queryrank(u*2,l,mid,y,k);
        return now;
    }
}T;

struct SegmentTree2{
    int w[N<<2],lazy[N<<2];
    void pushdown(int u){
        if(!lazy[u])return;
        w[u*2]+=lazy[u];
        w[u*2+1]+=lazy[u];
        lazy[u*2]+=lazy[u];
        lazy[u*2+1]+=lazy[u];
        lazy[u]=0;
    }
    void add(int u,int l,int r,int x,int y,int k){
        if(x<=l&&r<=y){
            w[u]+=k;
            lazy[u]+=k;
            return;
        }
        int mid=(l+r)>>1;
        pushdown(u);
        if(x<=mid)add(u*2,l,mid,x,y,k);
        if(y>mid)add(u*2+1,mid+1,r,x,y,k);
    }
    int query(int u,int l,int r,int x){
        if(l==r)return w[u];
        int mid=(l+r)>>1;
        pushdown(u);
        if(x<=mid)return query(u*2,l,mid,x);
        else return query(u*2+1,mid+1,r,x);
    }
}ans;

int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    n=read(),k=read(),q=read();
    for(int i=1;i<=n;i++)a[i]=read(),back[a[i]]=i;
    for(int i=1;i<=q;i++){
        int l=read(),r=read();
        v[r].push_back((zyx){l,i});
    }
    for(int i=1;i<=n;i++){//枚举颜色
        if(back[i]==1||T.querycnt(1,1,n,1,back[i])<k)chaxun[i]=0;
        else{
            int t=k;
            int temp=T.queryrank(1,1,n,back[i],t);
            chaxun[i]=temp;
        }
        T.add(1,1,n,back[i]);
    }
    for(int r=1;r<=n;r++){
        ans.add(1,1,n,chaxun[a[r]]+1,r,1);
        for(int j=0;j<(int)v[r].size();j++){
            int l=v[r][j].l;
            co[v[r][j].loc]=ans.query(1,1,n,l);
        }
    }
    for(int i=1;i<=n;i++){
        cout<<co[i]<<'\n';
    }
    return 0;
}
```
