一条道路合法当且仅当所有长为 $D$ 的路径都包含它且存在一条长为 $D+1$ 的路径不包含它。

怎么求长为 $D$ 路径的必经边？建出最短路图，一条边为必经边当且仅当删去它后 $1$ 和 $n$ 不连通，边删去后两点的连通性问题自然想到使用线段树分治解决。

那怎么求长为 $D+1$ 路径的必经边呢？考虑 $D$ 和 $D+1$ 具有什么性质：奇偶性不同。这启发我们根据奇偶性拆点建图，维护到每个点路径长为奇数和偶数的最短路。

具体地：如果 $w$ 为奇数拆成 $(u_1,v_2,w)$ 和 $(u_2,v_1,w)$，否则拆成 $(u_1,v_1,w)$ 和 $(u_2,v_2,w)$。

然后如果发现 $|d_{1,n_1}-d_{1,n_2}|\neq 1$，说明没有长为 $D+1$ 的路径，直接输出 $0$。

否则可以通过 $d_{1,n_1}$ 和 $d_{1,n_2}$ 的大小判断哪个是真正的终点。

接着我们在奇偶两个最短路图上分别找出长度 $D$ 和 $D+1$ 的必经边，如果一条边 $D$ 必经而 $D+1$ 不必经就合法，注意找必经边的时候要使用原图的点标号并对边集去重。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define all(v) v.begin(),v.end()
#define add(x,y,w) v[x].emplace_back(y,w),v[y].emplace_back(x,w)
const int N=600005,INF=0x3f3f3f3f3f3f3f3f;
vector<tuple<int,int,int>> vo,vl;
vector<pair<int,int>> v[N],vt[N<<2];
int n,m,x[N],y[N],w[N],vis[N],ds[N],dt1[N],dt2[N],mus[N],mut[N];
priority_queue<pair<int,int>,vector<pair<int,int>>,greater<>> q;
struct DSU{
    int d[N],sz[N];
    stack<pair<int,int>> st;
    int size(){return st.size();}
    int find(int x){return d[x]==x?x:find(d[x]);}
    void merge(int x,int y){
        x=find(x),y=find(y);
        if(x==y)  return;
        if(sz[x]<sz[y])  swap(x,y);
        d[y]=x,sz[x]+=sz[y],st.push({x,y});
    }
    void clear(int n){
        while(st.size()>n){
            auto [x,y]=st.top();st.pop();
            d[y]=y,sz[x]-=sz[y];
        }
    }
    void init(int n){iota(d,d+n+1,0),fill(sz,sz+n+1,1);}
    bool check(int x,int y){return find(x)==find(y);}
}dsu;
void dijkstra(int s,int d[N]){
    fill(vis,vis+(n<<1)+1,0);
    fill(d,d+(n<<1)+1,INF),q.emplace(d[s]=0,s);
    while(!q.empty()){
        auto [sum,num]=q.top();q.pop();
        if(vis[num])  continue;vis[num]=1;
        for(auto [x,w]:v[num])
            if(d[x]>sum+w)
                q.emplace(d[x]=sum+w,x);
    }
}
void work(int x,int y,int w,int i){
    if(ds[x]+dt1[y]+w==ds[n])  vo.emplace_back(x,y,i);
    if(ds[y]+dt1[x]+w==ds[n])  vo.emplace_back(x,y,i);
    if(ds[x]+dt2[y]+w==ds[n+n])  vl.emplace_back(x,y,i);
    if(ds[y]+dt2[x]+w==ds[n+n])  vl.emplace_back(x,y,i);
}
void update(int sl,int sr,int x,int y,int l,int r,int p){
    if(sl<=l&&r<=sr)  return vt[p].emplace_back(x,y),void();
    int mid=(l+r)>>1,ls=p<<1,rs=p<<1|1;
    if(sl<=mid)  update(sl,sr,x,y,l,mid,ls);
    if(sr>mid)  update(sl,sr,x,y,mid+1,r,rs);
}
void solve(int l,int r,int p,vector<tuple<int,int,int>> &v){
    int tmp=dsu.size(),mid=(l+r)>>1,ls=p<<1,rs=p<<1|1;
    for(auto [x,y]:vt[p])  dsu.merge(x,y);
    if(l==r)  mut[get<2>(v[l])]=(!dsu.check(1,n));
    else  solve(l,mid,ls,v),solve(mid+1,r,rs,v);
    vt[p].clear(),dsu.clear(tmp);
}
void work(vector<tuple<int,int,int>> &v){
    int len=v.size();
    for(auto &[x,y,i]:v)  x-=(x>n)*n,y-=(y>n)*n;
    sort(all(v)),v.resize(unique(all(v))-v.begin());
    for(int i=1;i<len;i++)
        update(0,i-1,get<0>(v[i]),get<1>(v[i]),0,len-1,1);
    for(int i=0;i<len-1;i++)
        update(i+1,len-1,get<0>(v[i]),get<1>(v[i]),0,len-1,1);
    solve(0,len-1,1,v);
}
void solve(){
    cin>>n>>m,dsu.init(n<<1);vector<int> ans(0,0);
    for(int i=1;i<=n*2;i++)  v[i].clear();
    for(int i=1;i<=m;i++){
        cin>>x[i]>>y[i]>>w[i];
        if(w[i]&1)  add(x[i],y[i]+n,w[i]),add(x[i]+n,y[i],w[i]);
        else  add(x[i],y[i],w[i]),add(x[i]+n,y[i]+n,w[i]);
    }
    dijkstra(1,ds);
    for(int i=1;i<=n*2;i++)  v[i].clear();
    for(int i=1;i<=m;i++){
        if(w[i]&1)  add(y[i],x[i]+n,w[i]),add(y[i]+n,x[i],w[i]);
        else  add(y[i],x[i],w[i]),add(y[i]+n,x[i]+n,w[i]);
    }
    dijkstra(n,dt1),dijkstra(n+n,dt2),vo.clear(),vl.clear();
    if(abs(ds[n]-ds[n+n])!=1)  return cout<<"0\n\n",void();
    for(int i=1;i<=m;i++){
        if(w[i]&1)  work(x[i],y[i]+n,w[i],i),work(x[i]+n,y[i],w[i],i);
        else  work(x[i],y[i],w[i],i),work(x[i]+n,y[i]+n,w[i],i);
    }
    
    fill(mut,mut+m+1,0),work(vo),copy(mut,mut+m+1,mus);
    fill(mut,mut+m+1,0),work(vl);
    for(int i=1;i<=m;i++){
        if(ds[n]<ds[n+n]&&mus[i]==1&&mut[i]==0)  ans.push_back(i);
        if(ds[n]>ds[n+n]&&mus[i]==0&&mut[i]==1)  ans.push_back(i);
    }
    cout<<ans.size()<<"\n";for(auto x:ans)  cout<<x<<" ";cout<<"\n";
}
signed main(){
    ios::sync_with_stdio(false),cin.tie(nullptr),cout.tie(nullptr);
    int t;cin>>t;while(t--)  solve();
}
```
