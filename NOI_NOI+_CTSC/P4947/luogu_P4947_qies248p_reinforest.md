我们可以首先把所有的出现过的字符串存到一个 set 中，记 set 的大小为 $|S|$，然后对于所有的字符串都赋予一个离散化后的值。这个用 map 很容易维护。

然后我们分析三个操作：

第一个操作就是询问树上点 $(x,y)$ 之间的距离，这个可以找到它们的 lca 之后非常容易维护。

第二个操作和第三个操作看起来比较难维护。

我们不妨先考虑只有一种文件后缀名的情况。如果单独看一种字符串 $s$，相当于每个点的点权就是 $s$ 的个数，对于这道题就是路径的点权和。同时第三个操作相当于区间置零，这个用线段树+树链剖分很容易维护。（第三个操作要求输出删除了多少个 $s$，实际上就是第二个操作）

现在我们考虑多种字符串，我们仍然可以开 $|S|$ 个线段树，对于每一次操作可以找到字符串 $s$ 对应的线段树进行操作。

但是这样空间复杂度不能接受，容易发现有很多节点都用不到，所以可以使用动态开点线段树。简单来说，就是如果需要访问线段树上的一个节点，才会把这个节点新建出来。

这样空间复杂度就可以接受了。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
constexpr ll maxn=5e5+5;
typedef pair<string,ll> Pii;
ll n,q,tot,siz[maxn],hson[maxn],dep[maxn],fa[maxn],dfn[maxn],top[maxn];
struct node{
    ll ls,rs,val,tag;
};
vector<ll> G[maxn];
vector<Pii> addstr;
set<string> strs;
map<string,ll> mp;
struct SGT{
    ll rt[maxn],cnt;
    node s[maxn*40];
    void pushup(ll rt){
        s[rt].val=s[s[rt].ls].val+s[s[rt].rs].val;
    }
    void pushdown(ll rt){
        if(s[rt].tag){
            s[s[rt].ls].val=s[s[rt].rs].val=0;
            s[s[rt].ls].tag=s[s[rt].rs].tag=1;
            s[rt].tag=0;
        }
    }
    void add(ll l,ll r,ll x,ll c,ll &rt){
        if(!rt)rt=++cnt;
        if(l==r && r==x){
            s[rt].val+=c;
            return;
        }
        pushdown(rt);
        ll m=(l+r)>>1;
        if(x<=m)add(l,m,x,c,s[rt].ls);
        if(m<x)add(m+1,r,x,c,s[rt].rs);
        pushup(rt);
    }
    void update(ll l,ll r,ll L,ll R,ll &rt){
        if(!rt)rt=++cnt;
        if(L<=l && r<=R){
            s[rt].val=0;
            s[rt].tag=1;
            return;
        }
        pushdown(rt);
        ll m=(l+r)>>1;
        if(L<=m)update(l,m,L,R,s[rt].ls);
        if(m<R)update(m+1,r,L,R,s[rt].rs);
        pushup(rt);
    }
    ll query(ll l,ll r,ll L,ll R,ll rt){
        if(!rt)return 0;
        if(L<=l && r<=R)return s[rt].val;
        ll m=(l+r)>>1,ret=0;
        pushdown(rt);
        if(L<=m)ret+=query(l,m,L,R,s[rt].ls);
        if(m<R)ret+=query(m+1,r,L,R,s[rt].rs);
        return ret;
    }
}T;
void getsiz(ll x,ll f){
    siz[x]=1;fa[x]=f;dep[x]=dep[f]+1;
    for(auto v:G[x]){
        if(v==f)continue;
        getsiz(v,x);
        siz[x]+=siz[v];
        if(siz[v]>siz[hson[x]])hson[x]=v;
    }
}
void getdfn(ll x,ll f){
    dfn[x]=++tot;
    if(hson[x]){
        top[hson[x]]=top[x];
        getdfn(hson[x],x);
    }
    for(auto v:G[x]){
        if(v==f || v==hson[x])continue;
        top[v]=v;
        getdfn(v,x);
    }
}
void build(){
    ll id=0;
    for(auto it:strs){
        mp[it]=++id;
    }
    for(auto it:addstr){
        T.add(1,n,dfn[it.second],1,T.rt[mp[it.first]]);
    }
}
ll dis(ll x,ll y){
    ll ret=0;
    while(top[x]!=top[y]){
        if(dep[top[x]]<dep[top[y]]){
            swap(x,y);
        }
        ret+=dfn[x]-dfn[top[x]]+1;
        x=fa[top[x]];
    }
    if(dep[x]<dep[y])swap(x,y);
    return ret+dfn[x]-dfn[y]+1;
}
ll querypath(ll x,ll y,ll root){
    ll ret=0;
    while(top[x]!=top[y]){
        if(dep[top[x]]<dep[top[y]]){
            swap(x,y);
        }
        ret+=T.query(1,n,dfn[top[x]],dfn[x],T.rt[root]);
        x=fa[top[x]];
    }
    if(dep[x]<dep[y])swap(x,y);
    return ret+T.query(1,n,dfn[y],dfn[x],T.rt[root]);
}
void updatepath(ll x,ll y,ll root){
    while(top[x]!=top[y]){
        if(dep[top[x]]<dep[top[y]]){
            swap(x,y);
        }
        T.update(1,n,dfn[top[x]],dfn[x],T.rt[root]);
        x=fa[top[x]];
    }
    if(dep[x]<dep[y])swap(x,y);
    T.update(1,n,dfn[y],dfn[x],T.rt[root]);
}
int main(){
    //freopen("1.in","r",stdin);
    ios::sync_with_stdio(false);
    cin.tie(0);
    cout.tie(0);
    cin>>n>>q;
    for(int i=1;i<n;i++){
        ll x,y;
        cin>>x>>y;
        G[x].push_back(y);
        G[y].push_back(x);
    }
    getsiz(1,0);
    top[1]=1;
    getdfn(1,0);
    for(int i=1;i<=n;i++){
        ll k;string stt;
        cin>>k;
        for(int j=1;j<=k;j++){
            cin>>stt;
            addstr.push_back(make_pair(stt,i));
            strs.insert(stt);
        }
    }
    build();
    while(q--){
        char c;
        string op1,op2,name;
        ll x,y;
        cin>>op1>>op2>>x>>y;
        if(op1[0]=='q' && op2[1]=='p'){
            cout<<dis(x,y)-1<<"\n";
        }else if(op1[0]=='q' && op2[1]=='e'){
            cin>>c>>c>>name;
            cout<<querypath(x,y,mp[name])<<"\n";
        }else{
            cin>>c>>c>>name;
            cout<<querypath(x,y,mp[name])<<"\n";
            updatepath(x,y,mp[name]);            
        }
    }
    return 0;
}
```
