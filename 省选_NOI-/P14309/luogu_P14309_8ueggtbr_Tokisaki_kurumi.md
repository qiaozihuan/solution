# [P14309](https://www.luogu.com.cn/problem/P14309)

思路：树形 dp 好题。先考虑无交换权值并且 $\sum c$ 为偶数的情况，首先一个子树内最多只有一条边伸出子树，考虑反证法，若有两条边伸出子树，说明有两个点未匹配，将这两个点匹配上一定更优。当 $\sum_{v\in \operatorname{subtree(u)}} c_{v}+c_{u}$ 为奇数时把 $u$ 到 $v$ 这条边的边权加上，接下来加上这两个东西怎么做，其实这两个操作的本质就是将 $c_{x}$ 取反。所以我们设 $f_{i,j,k}$ 表示以 $i$ 为根的子树，取反 $j$ 个黑点，$k$ 个白点的最小代价，转移式子是显然的。时间复杂度 $\mathcal{O}(n)$。

### code

```cpp
int n;
int c[N],cnt[N];
ll f[N][3][2];
ll g[3][2];
vector<pii> son[N];
void dfs(int x,int fa){
    cnt[x]=c[x];
    for(auto [to,w]:son[x]){
        if(to==fa) continue;
        dfs(to,x);
        cnt[x]^=cnt[to];
    }
}
void dp(int x,int fa){
    f[x][0][0]=0;
    if(c[x]) f[x][1][0]=0;
    else f[x][0][1]=0;
    for(auto [to,w]:son[x]){
        if(to==fa) continue;
        
        dp(to,x);
        fillbig(g);
        for(int i=0;i<=2;++i){
            for(int j=0;j<=1;++j){
                for(int k=0;k+i<=2;++k){
                    for(int l=0;l+j<=1;++l){
                         //cout<<"g"<<' '<<g[0][0]<<' '<<cnt[to]<<' '<<k<<' '<<l<<endl;
                        g[i+k][j+l]=min(g[i+k][j+l],f[x][i][j]+f[to][k][l]+((cnt[to]+k+l)&1)*w);
                        //cout<<"g"<<' '<<g[0][0]<<' '<<cnt[to]<<' '<<k<<' '<<l<<endl;
                    }
                }
            }
        }
        memcpy(f[x], g, sizeof g);
        //cout<<x<<' '<<w<<' '<<to<<' '<<f[x][0][0]<<endl;
    }
}
inline void solve(){
    read(n);
    for(int i=1;i<=n;++i) read(c[i]);
    for(int i=1;i<n;++i){
        int u,v,w;
        read(u,v,w);
        son[u].pb(mp(v,w));
        son[v].pb(mp(u,w));
    }
    dfs(1,0);
    fillbig(f);
    dp(1,0);
    if(cnt[1]) write(min(f[1][1][0],f[1][2][1]));
    else write(min(f[1][0][0],f[1][1][1]));
}

```
