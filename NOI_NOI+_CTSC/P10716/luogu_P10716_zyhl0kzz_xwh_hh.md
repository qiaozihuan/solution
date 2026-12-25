本蒟蒻比较菜，讲一个比较暴力的 2log 做法。  
首先要特判 $k=1$，这种情况直接输出 $1$。  
然后，注意到符合条件的 $A$ 一定是 $S[1\dots i]$ 的 border。  
同时，注意到若 $S[1\dots r-l+1]=S[l\dots r]$，则说明 $r-l+1$ 为 $S[1\dots r]$ 的 border。  
这启发我们建出失配树。可以发现，$S[1\dots m]$ 在 $S$ 中的所有出现位置（按最后一个字符算）就是失配树中 $m$ 子树中的所有结点。  
那么我们可以考虑 dsu on tree + set 维护出失配树中的每个子树，记录 $p_{i,j}$ 表示 $S[1\dots i]$ 在 $S$ 中第 $j$ 次出现位置（按结束位置算，不允许重叠），容易发现 $ij\le n$，所以这样的 $(i,j)$ 共 $O(n\log n)$ 个，由于在 set 上查询，这部分总复杂度 $O(n\log^2n)$。  
对于每次查询，特判 $k=1$，对于其余情况，可以发现符合条件的长度均为失配树上一段从根开始的链，倍增即可，这部分 $O(q\log n)$。  
总复杂度 $O(n\log^2n+q\log n)$。由于失配树上 dsu 不太好卡，实际常数较小，可过。
::::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
int n;
char s[200005];
int pre[200005];
int dep[200005];
vector<int>g[200005];//失配树
int sz[200005],gs[200005];//子树大小、重儿子
set<int>h[35];//dsu用的set
int memory[6000005];
int *p[200005],len[200005];//使用内存池维护p数组，常数可能较小
int fa[200005][20];//倍增
void dfs1(int u){
    sz[u]=1;
    for(int i=1;i<=18;i++) fa[u][i]=fa[fa[u][i-1]][i-1];
    dep[u]=dep[fa[u][0]]+1;
    for(int i=0;i<g[u].size();i++){
        dfs1(g[u][i]); sz[u]+=sz[g[u][i]];
        if(sz[g[u][i]]>sz[gs[u]]) gs[u]=g[u][i];
    }
}
void dfs2(int u,int v=1){//dsu on tree
    h[v].clear();
    if(!gs[u]){
        h[v].insert(u);
        p[u][1]=u; len[u]=1;
        return;
    }
    dfs2(gs[u],v);
    h[v].insert(u);
    for(int i=0;i<g[u].size();i++){
        if(g[u][i]==gs[u]) continue;
        dfs2(g[u][i],v+1); 
        for(auto u:h[v+1]) h[v].insert(u);
    }
    int pos=0,cnt=0;
    while(1){
        auto r=h[v].lower_bound(pos+u);
        if(r==h[v].end()) break;
        cnt++; pos=*r;
        p[u][cnt]=pos;
    }
    len[u]=cnt;
}
int getans(int u,int k){//倍增
    int v=u;
    if(k==1) return 1;
    for(int i=18;i>=0;i--){
        if(fa[u][i]&&(len[fa[u][i]]<k||(len[fa[u][i]]>=k&&p[fa[u][i]][k]>v))){
            u=fa[u][i];
        }
    }
    return dep[u]-1;
}
int main(){
    ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
    cin>>n;
    p[1]=memory;
    for(int i=2;i<=n;i++) p[i]=p[i-1]+n/(i-1)+5;
    for(int i=1;i<=n;i++) cin>>s[i];
    for(int i=2;i<=n;i++){
        pre[i]=pre[i-1];
        while(pre[i]&&s[pre[i]+1]!=s[i]) pre[i]=pre[pre[i]];
        if(s[pre[i]+1]==s[i]) pre[i]++;
    }
    for(int i=1;i<=n;i++){
        g[pre[i]].push_back(i),fa[i][0]=pre[i];
    }
    for(int i=1;i<=n;i++) if(!pre[i]){
        dfs1(i),dfs2(i);
    }
    len[0]=0x3f3f3f3f;
    int q; cin>>q;
    while(q--){
        int i,k; cin>>i>>k;
        cout<<getans(i,k)<<'\n';
    }
    return 0;
}
```
::::
