## $\texttt{Solution of P7206 [COCI 2019/2020 }$#$\texttt{3] Lampice}$

从校内模拟赛一道类似的题过来的。

首先考虑路的构型，记根为 $r$，则路径形如 $x\to r\to y$，回文条件是正反读着都一样，考虑哈希，然后对于选根的考虑点分治。

直接记录从 $r$ 开始正反读的哈希，记为 $f_x,revf_x$，则是：

$$
revf_x\times base^{|r\to y|}+f_y=revf_y\times base^{|{r\to x}|}+f_x
$$

，交换一下，记 $|x\to y|=L$，则：

$$
revf_x\times base^{L-|r\to x|}-f_x=revf_y\times base^{L-|r\to y|}-f_y
$$

两边是同型的，考虑二分答案 $L$，但是按照奇偶分别做，由回文串的性质是对的。实现细节的话由于是点权，所以分一下根节点给谁就是了。

时间复杂度二分答案一个 log，点分治一个 log，里面用了 set 又是一个 log，但是 set 常数优秀，用一个寻常的点分治剪枝就过了。时间复杂度 $O(n\log^3n)$。

### $\texttt{Ac code}$

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e4+50;
typedef long long ll;
typedef unsigned long long ull;
typedef pair<ll,ll> PII;
const ull bas=31;
int n;
string s;
vector<int> G[N];
int L;
ull xp[N];
int dep[N],vis[N],siz[N];
void upd(int p,int f){
    siz[p]=1;
    for(auto j:G[p]){
        int v=j;
        if(vis[v] || v==f) continue;
        upd(v,p);
        siz[p]+=siz[v];
    }
}
pair<int,int> find(int p,int f,int Siz){
    int ma=Siz-siz[p],id=p;
    for(auto j:G[p]){
        int v=j;
        if(vis[v] || v==f) continue;
        ma=max(ma,siz[v]);
    }
    for(auto j:G[p]){
        int v=j;
        if(vis[v] || v==f) continue;
        auto res=find(v,p,Siz);
        if(res.second<ma){
            ma=res.second;
            id=res.first;
        }
    }
    return {id,ma};
}
set<pair<int,ull>> mp;
ull hash1[N],hash2[N],has[N];
vector<pair<int,ull>> vec;
bool dfs2(int p,int f,int ww){
    dep[p]=dep[f]+1;
    if(dep[p]>L) return false;
    has[p]=xp[L-dep[p]]*hash2[p]-hash1[p];
    if(dep[p]!=L){
        ull tmp1=xp[dep[p]]*ww+hash1[p];
        ull tmp2=hash2[p]*bas+ww;
        ull tmp=xp[L-dep[p]-1]*tmp2-tmp1;
        vec.emplace_back(dep[p]+1,tmp);
    }
    if(mp.count({L-dep[p],has[p]})) return true;
    for(auto j:G[p]){
        int v=j,w=s[j]-'a';
        if(vis[v] || v==f) continue;
        hash1[v]=hash1[p]*bas+w;
        hash2[v]=hash2[p]+xp[dep[p]]*w;
        if(dfs2(v,p,ww)) return true;
    }
    return false;
}
bool dfs(int p){
    upd(p,0);
    int rt=find(p,0,siz[p]).first;
    mp.clear();
    mp.insert({1,s[rt]-'a'});
    dep[rt]=0;
    for(auto j:G[rt]){
        int v=j,w=s[j]-'a';
        if(vis[v]) continue;
        vec.clear();
        hash1[v]=hash2[v]=w;
        if(dfs2(v,rt,s[rt]-'a')) return true;
        for(auto k:vec) mp.insert(k);
    }
    if(mp.count({L,0})) return true;
    vis[rt]=1;
    for(auto j:G[rt]){
        int v=j;
        if(vis[v]) continue;
        if(siz[v]<L) continue;
        if(dfs(v)) return true;
    }
    return false;
}
inline bool check(int x,int id){
    L=x<<1|id;
    memset(dep,0,sizeof dep);
    memset(vis,0,sizeof vis);
    memset(siz,0,sizeof siz);
    return dfs(1);
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin>>n;
    cin>>s;
    s=" "+s;
    for(int i=1;i<n;i++){
        int u,v;
        cin>>u>>v;
        G[u].emplace_back(v);
        G[v].emplace_back(u);
    }
    xp[0]=1;
    for(int i=1;i<=n;i++) xp[i]=xp[i-1]*bas;
    int L=0,R=n/2;
    while(L<R){
        int mid=L+R+1>>1;
        if(check(mid,0)) L=mid;
        else R=mid-1;
    }
    int ans=L*2;
    L=0,R=(n-1)/2;
    while(L<R){
        int mid=L+R+1>>1;
        if(check(mid,1)) L=mid;
        else R=mid-1;
    }
    ans=max(ans,(L<<1)|1);
    cout<<ans;
}
```
