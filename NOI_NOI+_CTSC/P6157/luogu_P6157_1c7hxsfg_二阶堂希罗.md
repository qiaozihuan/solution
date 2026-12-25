首先考虑小 A 怎么选择。如果 $w_x$ 为次大值，$w_y$ 为最大值，则此时答案为 $w_x$ 最大。证明：若 $w_y$ 为最大值，则选出的答案即为 $w_x$，选择次大值答案最大，若 $w_y$ 不为最大值，则答案对 $w_y$ 取模后一定小于次大值。

因此对于小 A 就是找出链上的最大值和次大值，小 B 就是找出树上去掉前面小 A 取的两个值之后的最大值和次大值。前者我们使用树剖加线段树维护，后者使用 multiset 维护即可。

注意一点：同一个人取的两个值不能相同，因此线段树维护严格次小值，使用 multiset 时也要注意。

下附代码：

```cpp
#include<iostream>
#include<cstdio>
#include<vector>
#include<set>
#define int long long
using namespace std;
int n,q,a[100005],dep[100005],son[100005],siz[100005],f[100005],dfn[100005],nfd[100005],tot,top[100005];
struct node{
    int mx,vmx;
}tr[400005];
vector<int>s[100005];
multiset<int>st;
void dfs(int x,int fa){
    siz[x]=1;dep[x]=dep[fa]+1;f[x]=fa;
    for(int i=0;i<s[x].size();i++){
        int y=s[x][i];
        if(y==fa) continue;
        dfs(y,x);siz[x]+=siz[y];
        if(siz[son[x]]<siz[y]) son[x]=y;
    }
}
void dfs2(int x,int fa,int tp){
    dfn[x]=++tot,nfd[tot]=x,top[x]=tp;
    if(son[x]) dfs2(son[x],x,tp);
    for(int i=0;i<s[x].size();i++){
        int y=s[x][i];
        if(y==fa||y==son[x]) continue;
        dfs2(y,x,y);
    }
}
node pushup(node x,node y){
    node res;res.mx=res.vmx=0;
    res.mx=max(x.mx,y.mx);
    if(res.mx!=x.mx) res.vmx=max(res.vmx,x.mx);
    if(res.mx!=y.mx) res.vmx=max(res.vmx,y.mx);
    if(res.mx!=x.vmx) res.vmx=max(res.vmx,x.vmx);
    if(res.mx!=y.vmx) res.vmx=max(res.vmx,y.vmx);
    return res;
}
void build(int k,int l,int r){
    if(l==r){
        tr[k].mx=a[nfd[l]];
        return;
    }
    int mid=(l+r)/2;
    build(k*2,l,mid);build(k*2+1,mid+1,r);
    tr[k]=pushup(tr[k*2],tr[k*2+1]);
}
void update(int k,int l,int r,int x,int v){
    if(r<x||l>x) return;
    if(l==r){
        tr[k].mx+=v;
        return;
    }
    int mid=(l+r)/2;
    update(k*2,l,mid,x,v);
    update(k*2+1,mid+1,r,x,v);
    tr[k]=pushup(tr[k*2],tr[k*2+1]);
}
node query(int k,int l,int r,int x,int y){
    node res;res.mx=res.vmx=0;
    if(r<x||l>y) return res;
    if(x<=l&&r<=y) return tr[k];
    int mid=(l+r)/2;
    res=pushup(query(k*2,l,mid,x,y),query(k*2+1,mid+1,r,x,y));
    return res;
}
node getans(int x,int y){
    node res;res.mx=res.vmx=0;
    while(top[x]!=top[y]){
        if(dep[top[x]]>=dep[top[y]]) res=pushup(res,query(1,1,n,dfn[top[x]],dfn[x])),x=f[top[x]];
        else res=pushup(res,query(1,1,n,dfn[top[y]],dfn[y])),y=f[top[y]];
    }
    if(dep[x]>dep[y]) swap(x,y);
    res=pushup(res,query(1,1,n,dfn[x],dfn[y]));
    return res;
}
signed main(){
    cin>>n;
    for(int i=1;i<n;i++){
        int x,y;cin>>x>>y;
        s[x].push_back(y);
        s[y].push_back(x);
    }
    for(int i=1;i<=n;i++) cin>>a[i],st.insert(a[i]);
    dfs(1,0);dfs2(1,0,1);build(1,1,n);
    cin>>q;
    while(q--){
        int op,x,y;cin>>op>>x>>y;
        if(op==0){
            st.erase(st.find(a[x]));
            a[x]+=y;st.insert(a[x]);
            update(1,1,n,dfn[x],y);
        }else{
            node ans=getans(x,y);
            if(ans.vmx==0){
                cout<<-1<<endl;
                continue;
            }
            cout<<ans.vmx<<' ';
            st.erase(st.find(ans.mx));
            st.erase(st.find(ans.vmx));
            auto id=st.end();id--;
            auto ip=st.lower_bound((*id));ip--;
            cout<<*(ip)<<endl;
            st.insert(ans.mx);st.insert(ans.vmx);
        }
    }
    return 0;
}
```
