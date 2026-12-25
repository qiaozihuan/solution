看到这个式子非常复杂，直接枚举显然不太好做，我们考虑换一个角度思考。我们考虑计算每条边贡献几次。于是我们就把问题转化成了求有多少个区间分布在一条边两端的两个子树中。但这依然不够好做。正难则反，所以我们考虑计算一个区间中的点都在一个子树中的情况。我们不难想到暴力的使用 `set<pair<int,int>>` 来维护每个节点编号的连续段。但此时复杂度是 $O(n^2\log n)$ 的，过不了。

我们考虑使用树上启发式合并来优化。这个算法的流程很简洁：先递归计算轻儿子并清空容器，再计算重儿子的贡献，最后再将轻儿子加入当前容器。因为重儿子没有被清空，所以可以将复杂度分析到 $O(n\log n)$。因此算上`set`的复杂度就是 $O(n\log^2 n)$。代码比较复杂，因为加入点维护连续段时需要分类讨论。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define pii pair<int,int>
#define fi first
#define se second
#define rep(i,a,b) for(int i=a;i<=b;++i)
#define debug(x) cerr<<#x<<'='<<x<<'\n'
using namespace std;
const int N=3e5+5,mod=1e9+7;
ll n,ans,cnt;
int sz[N],hson[N],val[N];
struct edge{
    int v,w;
};
vector<edge>g[N];
set<pii>s;
inline void clear(){
    s.clear(),s.insert({1,n});
    cnt=0;
}
inline ll f(int len){
    return 1ll*len*(len+1)/2%mod;
}
inline void insert(int x){
    auto it=s.upper_bound({x,n+1});--it;
    int l=it->fi,r=it->se;
    if(x!=l&&x!=r){
        cnt+=f(r-l+1)-f(x-l)-f(r-x)-1+3ll*mod,cnt%=mod;
        s.erase(it),s.insert({l,x-1}),s.insert({x,x}),s.insert({x+1,r});
    }else if(x!=l&&x==r){
        if(x==n){
            cnt+=f(r-l+1)-f(r-l)-1+2ll*mod,cnt%=mod;
            s.erase(it),s.insert({l,r-1}),s.insert({x,x});
        }else{
            ++it;
            int L=it->fi,R=it->se;
            cnt+=f(r-l+1)+f(R-L+1)-f(r-l)-f(R-L+2)+2ll*mod,cnt%=mod;
            s.erase({l,r}),s.erase({L,R}),s.insert({l,r-1}),s.insert({L-1,R});
        }
    }else if(x==l&&x!=r){
        if(x==1){
            cnt+=f(r-l+1)-f(r-l)-1+2ll*mod,cnt%=mod;
            s.erase(it),s.insert({x,x}),s.insert({l+1,r});
        }else{
            --it;
            int L=it->fi,R=it->se;
            cnt+=f(r-l+1)+f(R-L+1)-f(r-l)-f(R-L+2)+2ll*mod,cnt%=mod;
            s.erase({L,R}),s.erase({l,r}),s.insert({L,R+1}),s.insert({l+1,r});
        }
    }else{
        int L=x,R=x;
        if(it!=s.begin()){
            --it,L=it->fi,++it;
        }
        ++it;
        if(it!=s.end()){
            R=it->second;
        }
        cnt+=f(r-l+1),cnt%=mod;
        s.erase({l,r});
        if(L!=x) s.erase({L,x-1}),cnt+=f(x-L),cnt%=mod;
        if(R!=x) s.erase({x+1,R}),cnt+=f(R-x),cnt%=mod;
        s.insert({L,R});
        cnt-=f(R-L+1),cnt=(cnt+mod)%mod;
    }
}
void dfs0(int u,int fa){
    sz[u]=1;
    for(edge i:g[u]){
        int v=i.v;
        if(v==fa) continue;
        dfs0(v,u),val[v]=i.w;
        sz[u]+=sz[v];
        if(sz[v]>sz[hson[u]]) hson[u]=v;
    }
}
void dfs2(int u,int fa){
    insert(u);
    for(edge i:g[u]){
        int v=i.v;
        if(v==fa) continue;
        dfs2(v,u);
    }
}
void dfs1(int u,int fa){
    for(edge i:g[u]){
        int v=i.v;
        if(v==fa||v==hson[u]) continue;
        dfs1(v,u);
        clear();
    }
    if(hson[u]) dfs1(hson[u],u);
    for(edge i:g[u]){
        int v=i.v;
        if(v==fa||v==hson[u]) continue;
        dfs2(v,u);
    }
    insert(u);
    ans+=1ll*val[u]*cnt%mod,ans%=mod;
}
int maintenance_costs_sum(vector<int>u,vector<int>v,vector<int>w){
    n=u.size()+1;
    rep(i,0,n-2){
        g[u[i]+1].push_back({v[i]+1,w[i]});
        g[v[i]+1].push_back({u[i]+1,w[i]});
    }
    dfs0(1,0),clear(),dfs1(1,0);
    return ans;
}
// signed main(){
//     freopen("tree.in","r",stdin);
//     freopen("tree.out","w",stdout);
//     ios::sync_with_stdio(0);
//     cin.tie(0);cout.tie(0);
//     cin>>n;
//     vector<int>u(n-1),v(n-1),w(n-1);
//     rep(i,0,n-2) cin>>u[i]>>v[i]>>w[i];
//     cout<<maintenance_costs_sum(u,v,w);
//     return 0;
// }
```
~~为什么我被打回了说加入了防抄袭内容啊？题目说了不加主函数，我注释了是方便读者了解格式，方便调试！~~
