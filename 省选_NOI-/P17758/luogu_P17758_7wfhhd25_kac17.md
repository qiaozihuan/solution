不是很困难的题。

首先 $\forall x,y\in S,A_x\oplus A_y\ge X$ 显然不好处理，考虑通过异或的性质转化一下。设 $X$ 的二进制表示中最高位为 $B$，那么如果 $A_x,A_y$ 从 $B+1$ 开始往上的位不完全相同，那么 $A_x\oplus A_y\ge X$ 一定成立。

下面称“高为”表示从 $B+1$ 开始往上的位。对于同一种高为的取值，显然最多能取两个数，一个在第 $B$ 位取值为 $1$，另一个在第 $B$ 位取值位 $0$。这个东西可以用 Trie 树维护。

但是一个 $u$ 的子树内的所有元素构成的 Trie 树怎么快速求呢？可以考虑树上启发式合并。往 Trie 树中插入元素的时候，先走到第 $B+1$ 位，假设停留在点 $x$，如果 $x$ 子树内没有节点，那么这次插入一定会导致答案 $+1$。如果 $x$ 子树内已经有两个元素的异或和 $\ge X$ 了，那么这次插入不会改变答案。否则就查询一下 $x$ 的子树内每个元素与当前插入元素异或的最大值，如果这个值 $\ge X$，那么答案 $+1$，并且从此 $x$ 的子树内就存在两个元素的异或和 $\ge X$ 了。

这样就做完了。时间复杂度 $O(n\log n\log V)$，启发式合并常数小，不卡常就可以通过，最慢点 2.5s，代码实现也不困难。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+6,M=3e7+7;
int n,X,B,a[N],sz[N],hson[N],fa[N],ans[N],dfn[N],rev[N],tms;
long long Ans;
vector<int>adj[N];
struct Trie{
    int son[M][2],cnt[M],has[M],nodecnt=1;
    inline void clear(){
        for(int i=1;i<=nodecnt;i++)
            son[i][0]=son[i][1]=cnt[i]=0,has[i]=0;
        nodecnt=1;
    }
    inline void insert(int x){
        int now=1;cnt[1]++;
        for(int i=29;i>=0;i--){
            int bit=(x>>i)&1;
            if(!son[now][bit])son[now][bit]=++nodecnt;
            now=son[now][bit],cnt[now]++;
        }
    }
    inline int query(int x){
        int now=1,mx=0,qwq;
        for(int i=29;i>=B;i--){
            int bit=(x>>i)&1;
            now=son[now][bit];
        }qwq=now;
        if(has[now])return 0;
        if(cnt[now]==1)return 1;
        for(int i=B-1;i>=0;i--){
            int bit=(x>>i)&1;
            if(!son[now][bit^1])now=son[now][bit];
            else now=son[now][bit^1],mx+=(1<<i);
        }
        if(mx>=X){has[qwq]=1;return 1;}
        else return 0;
    }
}trie;
inline void dfs1(int u,int father){
    fa[u]=father,sz[u]=1,dfn[u]=++tms,rev[tms]=u;
    for(auto v:adj[u]){
        if(v==father)continue;
        dfs1(v,u),sz[u]+=sz[v];
        if(sz[v]>sz[hson[u]])hson[u]=v;
    }
}
inline vector<int> calc(int u){
    vector<int>res;
    for(int i=dfn[u];i<=dfn[u]+sz[u]-1;i++)res.push_back(a[rev[i]]);
    return res;
}
inline void dfs2(int u,bool keep){
    for(auto v:adj[u])if(v!=fa[u]&&v!=hson[u])dfs2(v,0);
    if(hson[u])dfs2(hson[u],1);ans[u]=ans[hson[u]];
    trie.insert(a[u]),ans[u]+=trie.query(a[u]);
    for(auto v:adj[u]){
        if(v==hson[u]||v==fa[u])continue;
        vector<int>res=calc(v);
        for(auto item:res){
            trie.insert(item);
            ans[u]+=trie.query(item);
        }
    }
    if(!keep)trie.clear();
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n>>X;
    B=0;while((1<<B)<=X)B++;
    for(int i=1;i<=n;i++)cin>>a[i];
    for(int i=1;i<n;i++){
        int u,v;cin>>u>>v;
        adj[u].push_back(v),adj[v].push_back(u);
    }dfs1(1,0),dfs2(1,0);
    for(int i=1;i<=n;i++)Ans+=ans[i];
    cout<<Ans<<'\n';
    return 0;
}
```
