考虑设计状态 $dp_{u,i}$ 表示考虑以 $u$ 为根的子树，满足子树内连通块做完括号匹配后形如 $i$ 个右括号的最大连通块大小，注意到转移形如先将所有儿子的 dp 数组按位做一些处理，再对 dp 数组做整体平移与整体加，观察到 dp 数组第二维小于等于子树高度，容易在长剖优化 dp 的过程中利用整体标记与动态分配 dp 数组下标做到 $O(n)$。注意到平移的过程中可能出现超出原定的下标范围的情况，这个时候由于所有儿子的 dp 已经贡献并且分配下标的顺序是自己，长儿子子树，轻儿子子树，所以直接把超出的范围也变成自己的就行，被挤占的位置一定已经用完了。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 5e5+114;
int beg[maxn];
int now;
int n;
vector<int> E[maxn];
int dp[maxn<<1];
int tag[maxn];
int maxdep[maxn],son[maxn];
char ty[maxn];
int endpos[maxn];
void dfs1(int u,int fa){
    maxdep[u]=1;
    for(int v:E[u]){
        if(v!=fa){
            dfs1(v,u);
            maxdep[u]=max(maxdep[u],maxdep[v]+1);
            if(maxdep[v]+1==maxdep[u]) son[u]=v;
        }
    }
}
void dfs2(int u,int fa){
    if(u!=son[fa]){
        beg[u]=now;
        now+=(maxdep[u]+1);
        endpos[u]=now-1;
    }else{
        beg[u]=beg[fa]+1;
        endpos[u]=endpos[fa];
    }
    if(son[u]!=0) dfs2(son[u],u);
    for(int v:E[u]){
        if(v!=fa&&v!=son[u]) dfs2(v,u);
    }
}
int ans;
void DP(int u,int fa){
    if(son[u]!=0){
        DP(son[u],u);
        beg[u]=beg[son[u]];
        endpos[u]=endpos[son[u]];
        tag[u]=tag[son[u]];
    }else{
        dp[beg[u]]=0;
        if(ty[u]==')') dp[beg[u]+1]=1;
        return ; 
    }
    for(int v:E[u]){
        if(v!=fa&&v!=son[u]){
            DP(v,u);
            for(int i=beg[v];i<=endpos[v];i++){
                if(beg[u]+i-beg[v]>endpos[u]){
                    endpos[u]++;
                    dp[endpos[u]]=-1e9;
                }
                dp[beg[u]+i-beg[v]]+=max(dp[i]+tag[v],0),dp[beg[u]+i-beg[v]]=max(dp[beg[u]+i-beg[v]],dp[i]+tag[v]-tag[u]);
            }
        }
    }
    if(ty[u]=='('){
        if(beg[u]==endpos[u]){
            tag[u]=0;
            dp[beg[u]]=0;
        }else{
            dp[beg[u]]=-1e9;
            beg[u]++;
            tag[u]++;
        }
    }else{
        tag[u]++;
        beg[u]--;
        dp[beg[u]+1]=max(dp[beg[u]+1],1-tag[u]);
    }
    dp[beg[u]]=max(dp[beg[u]],-tag[u]);
    ans=max(ans,dp[beg[u]]+tag[u]);
    return ;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++) cin>>ty[i];
    for(int i=1;i<n;i++){
        int u,v;
        cin>>u>>v;
        E[u].push_back(v);
        E[v].push_back(u);
    }
    dfs1(1,0);
    dfs2(1,0);
    for(int i=0;i<=now;i++) dp[i]=-1e9;
    DP(1,0);
    cout<<ans<<'\n';
    return 0;
}
```
