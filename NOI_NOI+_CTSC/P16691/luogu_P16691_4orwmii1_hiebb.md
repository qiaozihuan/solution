先把集合用和哈希表示一下。

然后先考虑如何查询 $F$。把同一深度的点按 dfs 序排序（其实 dfs 时已经自动排好序了）。查询时则查询 dfs 序在某段区间里的权值和，前缀和一下就好了。

然后考虑如何统计某个 $F$ 出现了多少次。还是对于同一深度的点，建出虚树，则虚树上一个点 $u$ 到他父亲 $f$ 的儿子所有节点的 $F$ 应该是一样的。因此查询出 $u$ 的 $F$，那么这个数的出现次数就要增加 $dep_u-dep_f$。特判 $0$ 的情况。

时间复杂度是 $O(n\log n)$ 的。
:::success[code]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
mt19937 rd(time(NULL));
const int N=1e5+5,LG=17;
int n,q,D,dep[N],anc[N][LG],dfn[N],siz[N],tot,a[N];
unordered_map<int,int>cnt,val;
vector<int>g[N],d[N],s[N],dd[N];
int Val(int x){return val.count(x)?val[x]:val[x]=rd();}
int F(int i,int j){
    int l=lower_bound(dd[j].begin(),dd[j].end(),dfn[i])-dd[j].begin(),r=upper_bound(dd[j].begin(),dd[j].end(),dfn[i]+siz[i]-1)-dd[j].begin()-1;
    return l>r?0:s[j][r]-(l?s[j][l-1]:0);
}
int query(int i,int j){return cnt[F(i,j)]-1;}
int LCA(int x,int y){
    if(dep[x]<dep[y]) swap(x,y);
    int p=dep[x]-dep[y];
    for(int i=0;i<LG;i++) if((p>>i)&1) x=anc[x][i];
    if(x==y) return x;
    for(int i=LG-1;~i;i--) if(anc[x][i]!=anc[y][i]) x=anc[x][i],y=anc[y][i];
    return anc[x][0];
}
bool cmp(int a,int b){return dfn[a]<dfn[b];}
void solve(int dp){
    vector<int>&S=d[dp],T=S;
    dd[dp].reserve(S.size()),s[dp].reserve(S.size());
    int lst=0;
    for(int i:S) dd[dp].push_back(dfn[i]),s[dp].push_back(lst+=Val(a[i]));
    for(int i=1;i<S.size();i++) T.push_back(LCA(S[i-1],S[i]));
    T.push_back(1);
    sort(T.begin(),T.end(),cmp),T.erase(unique(T.begin(),T.end()),T.end());
    for(int i=0;i<T.size();i++){
        int fa=i?LCA(T[i-1],T[i]):0,x=T[i];
        cnt[F(x,dp)]+=dep[x]-dep[fa];
    }
}
void dfs(int x,int fa){
    dep[x]=dep[fa]+1,anc[x][0]=fa,siz[x]=1,dfn[x]=++tot;
    for(int i=1;i<LG;i++) anc[x][i]=anc[anc[x][i-1]][i-1];
    d[dep[x]].push_back(x);
    for(int y:g[x]) if(y!=fa) dfs(y,x),siz[x]+=siz[y];
}
void init(){
    dfs(1,0);
    for(int i=1;i<=n;i++)
        if(!d[i].empty()) solve(i);
        else {D=i-1;break ;}
    int s=0;
    for(auto i:cnt) s+=i.second;
    cnt[0]=n*D-s;
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>q;
    for(int i=1;i<=n;i++) cin>>a[i];
    for(int i=1;i<n;i++){
        int u,v;cin>>u>>v;
        g[u].push_back(v),g[v].push_back(u);
    }
    init();
    while(q--){
        int i,j;cin>>i>>j;
        cout<<cnt[F(i,j)]-1<<'\n';
    }
    return 0;
}/*
*/
```
:::
