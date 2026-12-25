路径计数类问题，考虑点分治。

若当前合并的两条路径长分别为 $x,y$，最大值为 $w$（不妨假设最大值出自于路径 $x$），则 $w-x-y\ge k\to y\le w-x-k$。

于是对一条到根的路径，映射到二维平面上的点 $(w,l)$，则原问题转化为了二维数点问题（权值 $\le w$，长度 $\le w-l-k$ 的点数），树状数组解决即可。

注意要减去两条路径都出自同一棵子树的情况。

时间复杂度 $O(n\log^2n)$。

:::success[code]
实现中为了方便将路径长度集体加一，并将 $k$ 减二。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5+5;
int n,k,ans,siz[N],tr[N];
vector<pair<int,int>>g[N];
bool del[N];
#define lb(k) k&-k
void update(int k,int x){while(k<=n)tr[k]+=x,k+=lb(k);}
int query(int k){int s=0;while(k)s+=tr[k],k-=lb(k);return s;}
int solve(vector<pair<int,int>>x){
    int ans=0;
    sort(x.begin(),x.end(),[](auto a,auto b){return a.second<b.second;});
    for(auto [dep,val]:x) ans+=query(min(n,max(0ll,val-dep-k))),update(dep,1);
    for(auto [dep,val]:x) update(dep,-1);
    return ans;
}
#define check() (!del[y]&&y!=fa)
void dfs(int x,int fa){
    siz[x]=1;
    for(auto [y,w]:g[x]) if(check()) dfs(y,x),siz[x]+=siz[y];
}
int cent(int x,int fa,int tot){
    for(auto [y,w]:g[x]) if(check()&&siz[y]>tot/2) return cent(y,x,tot);
    return x;
}
void Get(int x,int fa,int dep,int val,vector<pair<int,int>>&vec){
    vec.push_back(make_pair(dep,val));
    for(auto [y,w]:g[x]) if(check()) Get(y,x,dep+1,max(val,w),vec);
}
void Solve(int x){
    dfs(x,0),x=cent(x,0,siz[x]);
    vector<pair<int,int>>vec;
    vec.push_back(make_pair(1,0));
    for(auto [y,w]:g[x]){
        if(del[y]) continue ;
        vector<pair<int,int>>v;Get(y,x,2,w,v);
        ans-=solve(v);
        vec.insert(vec.end(),v.begin(),v.end());
    }
    ans+=solve(vec);
    del[x]=1;
    for(auto [y,w]:g[x]) if(!del[y]) Solve(y);
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>k,k-=2;
    for(int i=1;i<n;i++){
        int u,v,w;cin>>u>>v>>w;
        g[u].push_back(make_pair(v,w));
        g[v].push_back(make_pair(u,w));
    }
    Solve(1);
    cout<<ans*2<<'\n';
    return 0;
}/*
w-(x+y)>=k
w-x-y>=k
w-x-k>=y
*/
```
:::
