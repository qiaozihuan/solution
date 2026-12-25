线段树分治套启发式合并后面忘了。洛谷评测机已无敌。

---

首先容易发现每个点不会变大，然后不存在的数字一定不会出现，可以先判一轮。假设每个点要从 $a$ 变成 $b$。

按照 $b$ 从大到小的去考虑，如果一个点的 $a$ 大于等于当前枚举的值，然后对应的目标值小于等于当前枚举的值，那么这个点就可以作为跳板来传输当前枚举的值。

于是可以考虑线段树分治，用值当插入和删除的时间刻，一个 $b$ 恰好是枚举值的点能够被解决当且仅当可以通过保留的点和一个 $a$ 是枚举值的点连通。

用线段树分治维护连通性，剩下一个问题是怎么维护连通块里是否存在预期询问和预期回答。显然启发式合并是错的。

其实因为每个点只会作为预期询问和预期回答各一次，开个东西对每个值存一下这里有哪些点是预期询问和预期回答，然后线段树分治的过程中在叶子节点处大力遍历把标记打在连通块上就可以了。

复杂度是均摊 $O(n\log^2 n)$ 的，瓶颈应该是线段树分治。

```cpp
// 14:27
// 15:07
#include<bits/stdc++.h>
#define int long long
#define N 150005
#define oth 150001
using namespace std;
struct udsu{
    int fa[N+5];
    int siz[N+5];
    struct fish{
        int x,fa;
    };
    stack<fish>st;
    void init(){
        for(int i=1;i<=N;i++)
        fa[i]=i,siz[i]=1;
        st=stack<fish>();
    }
    udsu(){init();}
    int find(int x){
        while(x!=fa[x])x=fa[x];
        return x;
    }
    void merge(int x,int y){
        x=find(x),y=find(y);
        if(x==y){
            st.push({-1,-1});
            return;
        }
        if(siz[x]<siz[y])swap(x,y);
        st.push({y,x});
        siz[x]+=siz[y];
        fa[y]=x;
    }
    bool undo(){
        if(st.empty())return 0;
        if(st.top().x==-1){
            st.pop();
            return 1;
        }
        fish flc=st.top();
        siz[flc.fa]-=siz[flc.x];
        fa[flc.x]=flc.x;
        st.pop();
        return 1;
    }
    bool undo(int t){
        while(t--)
        if(!undo()){
            return 0;
        }
        return 1;
    }
    bool is(int x,int y){
        return find(x)==find(y);
    }
    void clear(){
        if(st.size()<N)while(undo());
        else init();
    }
    int sum(int x){
        return siz[find(x)];
    }
}dsu;
struct fish1{
    int a,b;
}a[N];
struct fish{
    int u,v;
};
vector<fish>vv;
vector<fish>tr[N<<2];
void init(int u,int l,int r){
    if(l==r)tr[u].clear();
    else{
        int mid=(l+r)>>1;
        init(u<<1,l,mid);
        init(u<<1|1,mid+1,r);
        tr[u].clear();
    }
}
void add(int u,int l,int r,int L,int R,fish x){
    if(L<=l&&r<=R){
        tr[u].push_back(x);
        return;
    }
    int mid=(l+r)>>1;
    if(L<=mid)add(u<<1,l,mid,L,R,x);
    if(R>mid)add(u<<1|1,mid+1,r,L,R,x);
}
vector<int>ve[N][2];
bool dfs(int x,int l,int r){
    for(auto i:tr[x])
    dsu.merge(i.u,i.v);
    int mid=(l+r)>>1;
    bool flg=1;
    if(l==r){
        for(auto i:ve[l][0])
        dsu.merge(i,oth);
        for(auto i:ve[l][1])
        flg&=dsu.is(i,oth);
        dsu.undo(ve[l][0].size());
    }else flg=dfs(x<<1,l,mid)&dfs(x<<1|1,mid+1,r);
    dsu.undo(tr[x].size());
    return flg;
}
void solve(){
    int n,m;
    cin>>n>>m;
    for(int i=1;i<=n;i++)
    ve[i][0].clear(),ve[i][1].clear();
    vv.clear(),dsu.clear(),init(1,1,n);
    for(int i=1;i<=n;i++)
    cin>>a[i].a;
    for(int i=1;i<=n;i++)
    cin>>a[i].b;
    while(m--){
        int u,v;
        cin>>u>>v;
        vv.push_back({u,v});
    }
    vector<int>lsh;
    for(int i=1;i<=n;i++)
    if(a[i].a<a[i].b){
        cout<<"0\n";
        return;
    }else lsh.push_back(a[i].a);
    sort(lsh.begin(),lsh.end());
    lsh.erase(unique(lsh.begin(),lsh.end()),lsh.end());
    for(int i=1;i<=n;i++)
    a[i].a=lower_bound(lsh.begin(),lsh.end(),a[i].a)-lsh.begin()+1;
    for(int i=1;i<=n;i++)
    if(lsh[lower_bound(lsh.begin(),lsh.end(),a[i].b)-lsh.begin()]!=a[i].b){
        cout<<"0\n";
        return;
    }else a[i].b=lower_bound(lsh.begin(),lsh.end(),a[i].b)-lsh.begin()+1;
    int T=lsh.size();
    for(int i=1;i<=n;i++)
    ve[1+T-a[i].a][0].push_back(i),ve[1+T-a[i].b][1].push_back(i);
    for(auto&i:vv){
        int l=1+T-min(a[i.u].a,a[i.v].a);
        int r=1+T-max(a[i.u].b,a[i.v].b);
        if(l>r)continue;
        add(1,1,T,l,r,i);
    }
    cout<<dfs(1,1,T)<<'\n';
}
signed main(){
    int t;
    cin>>t;
    while(t--)solve();
    return 0;
}
// お揃いの思い出って
// 不透明で難しいよね
// 今どこで何してるのかな？って 
// ふと声聴きたくなったりして
// 何話していいか分からなくなって 
// やめにしたんだ
```
