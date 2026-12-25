很综合的题目。

用 SG 函数刻画公平博弈，以 $rt$ 为根，发现每个棋子的 SG 函数是其到底部的最大深度 $len_{rt,u}$，则整个局面的 SG 函数为

$$f(rt)=\bigoplus_{a_u\bmod 2=1}len_{rt,u}$$

由于对方可以任意对某个位置加入棋子，即可以对总 SG 函数任意异或上 $[0,len_{rt}]$ 内的数，所以己方获胜当且仅当 

$$f(rt)>len_{rt}$$

问题转化为动态维护 $f$，每次询问一个 $1$ 邻域内每个点作为根的合法数量。

先考虑翻转一个位置的 $a_u\bmod 2$，对 $rt$ 和 $u$ 的相对位置关系讨论，可以转化为对 $O(1)$ 个子树异或上某个数，用树状数组维护即可。

对每个节点周围的 $1$ 邻域维护一个集合，则子树异或只会改变根节点附近 $O(1)$ 个集合的元素，子树内集合查询时可以取得一个异或懒标记。

需要维护 $O(n)$ 个集合，支持动态加删点，询问内部所有元素异或上某个值后 $>x$ 的元素个数。用 trie 维护即可。

时间复杂度 $O((n+m)\log n)$，空间复杂度 $O(n\log n)$。

本题卡空间，节点回收可以节省 $\frac{1}{2}$，每个节点 $u$ 维护的邻域不维护 $u,fa_u$，可以节省 $\frac{2}{3}$，最后只需要 $21n$ 个 trie 节点即可，符合空间限制。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;
#define MAXN 1000005
int n,m;
vector<int> e[MAXN];
int fa[MAXN],dfn[MAXN],tot=0,sz[MAXN];
int len[MAXN][2],son[MAXN];
void dfs1(int u,int f){
    fa[u]=f;
    dfn[u]=++tot;
    sz[u]=1;
    for(int v:e[u]){
        if(v==f) continue ;
        dfs1(v,u);
        sz[u]+=sz[v];
        int now=len[v][0]+1;
        if(now>len[u][0]){
            len[u][1]=len[u][0];
            len[u][0]=now;
            son[u]=v;
        }else if(now>len[u][1]){
            len[u][1]=now;
        }
    }
}
int up[MAXN];
void dfs2(int u,int f){
    if(son[u]){
        int v=son[u];
        up[v]=1+max(up[u],len[u][1]);
        dfs2(v,u);
    }
    for(int v:e[u]){
        if(v==f||v==son[u]) continue ;
        up[v]=1+max(up[u],len[u][0]);
        dfs2(v,u);
    }
}
int dis[MAXN];
struct Node{
    int ls,rs,sum;
}tr[MAXN*25];
int cnt=0,st[MAXN*25],top=0;
inline int get(){
    if(top) return st[top--];
    else return ++cnt;
}
inline void update(int c){
    tr[c].sum=tr[tr[c].ls].sum+tr[tr[c].rs].sum;
}
struct Trie{
    int rt;
    void modify(int &c,int k,int x,int y){
        if(!c) c=get();
        tr[c].sum+=y;
        if(k==0) return ;
        if((x>>(k-1))&1){
            modify(tr[c].rs,k-1,x,y);
        }else{
            modify(tr[c].ls,k-1,x,y);
        }
        if(tr[c].sum==0){
            st[++top]=c;
            c=0;
        }
    }
    int query(int c,int k,int x,int tag){
        if(!c) return 0;
        if(k==0) return 0;
        if((tag>>(k-1))&1){
            if((x>>(k-1))&1){
                return query(tr[c].ls,k-1,x,tag);
            }else{
                return query(tr[c].rs,k-1,x,tag)+tr[tr[c].ls].sum;
            }
        }else{
            if((x>>(k-1))&1){
                return query(tr[c].rs,k-1,x,tag);
            }else{
                return query(tr[c].ls,k-1,x,tag)+tr[tr[c].rs].sum;
            }
        }
    }
}t[MAXN][3];
struct Bit{
    int tr[MAXN];
    void add(int x,int k){
        while(x<=n){
            tr[x]^=k;
            x+=x&-x;
        }
    }
    int query(int x){
        int ans=0;
        while(x){
            ans^=tr[x];
            x-=x&-x;
        }
        return ans;
    }
    inline void add(int l,int r,int k){
        add(l,k);
        if(r+1<=n){
            add(r+1,k);
        }
    }
    inline void modify(int u,int k){
        if(!k) return ;
        if(fa[u]){
            int x=query(dfn[u]),y=query(dfn[fa[u]]);
            int d=dis[u]-dis[fa[u]]+1;
            t[fa[u]][d].modify(t[fa[u]][d].rt,20,x^y,-1);
            t[fa[u]][d].modify(t[fa[u]][d].rt,20,x^y^k,1);
        }
        add(dfn[u],dfn[u]+sz[u]-1,k);
    }
}b;
inline void flip(int u){
    b.modify(1,len[u][0]);
    b.modify(u,len[u][0]^max(len[u][0],up[u]));
    if(son[u]){
        b.modify(son[u],max(len[u][0],up[u])^max(len[u][1],up[u]));
    }
}
inline int query(int u){
    int tag=b.query(dfn[u]);
    int ans=0;
    ans+=(b.query(dfn[fa[u]])>dis[fa[u]]);
    ans+=tag>dis[u];
    For(i,0,2){
        ans+=t[u][i].query(t[u][i].rt,20,dis[u]+i-1,tag);
    }
    return ans;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    int c;
    cin>>c;
    cin>>n>>m;
    For(i,1,n-1){
        int u,v;
        cin>>u>>v;
        e[u].push_back(v);
        e[v].push_back(u);
    }
    dfs1(1,0);
    up[1]=0;
    dfs2(1,0);
    For(u,1,n){
        dis[u]=max(len[u][0],up[u]);
    }
    For(u,1,n){
        for(int v:e[u]){
            if(v==fa[u]) continue ;
            int d=dis[v]-dis[u]+1;
            t[u][d].modify(t[u][d].rt,20,0,1);
        }
    }
    For(i,1,n){
        int x;
        cin>>x;
        if(x&1){
            flip(i);
        }
    }
    For(i,1,m){
        int x,y;
        cin>>x>>y;
        flip(x);
        cout<<query(y)<<'\n';
    }
    return 0;
}
```

:::
