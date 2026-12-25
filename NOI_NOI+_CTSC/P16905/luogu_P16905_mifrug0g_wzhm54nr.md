模拟赛考了，然后被诈骗了，写了个 $O(nq)$ 就跑路了。

# 思路

考察第二条限制，即深度单调不降，可以想到按深度分类，只有类内能够自由交换。考虑第一条限制怎么办。先判无解：每一层的最远距离都必须小于等于 $K$，否则一定无解。证明：假设某一层存在 $3$ 个点 $u,v,w$ 满足 $d(u,v),d(v,w)\le K$ 且 $d(u,w)>K$。那么 $u,w$ 的 $\lfloor\frac{K}{2}\rfloor$ 级祖先一定不同，而 $u,v$、$v,w$ 都必须有相同的 $\lfloor\frac{K}{2}\rfloor$ 级祖先，矛盾。

然后本题的 $Q$ 次询问其实是诈骗，设层内最大距离为 $D$，则相邻层最大距离不会超过 $D+1$，也就是说若 $K<D$ 那一定无解，$K>D$ 就可以每层随便排，$K=D$ 才需要考虑跨层带来的限制，真正的询问只有一个！考虑这东西怎么求。设 $f_{i,j}$ 表示考虑了前 $i$ 层，第 $i$ 层的最后一个点是 $j$ 的方案数。值得注意的是状态数实际上是 $O(n)$ 的，因为第 $i$ 层的最后一个点深度只能是 $i$（啊对那不然呢）。考虑主动转移，我们枚举下一层的第一个元素 $v$，如果 $d(u,v)\le K$ 那就可以转移 $(cnt_{i+1}-2)!f_{i,u}\rightarrow f_{i+1,w},w\neq v$，其中 $cnt_i$ 是第 $i$ 层节点数，解释就是下一层已经固定了头尾，中间随便。什么时候 $d(u,v)\le K$？当且仅当 $u,v$ 的 $\lfloor\frac{K-1}{2}\rfloor$ 级祖先相同，也就是说 $v$ 在 $u$ 的 $\lfloor\frac{K-1}{2}\rfloor$ 级祖先的子树内。子树内的点 dfs 序连续，设子树内有 $c$ 个 $i+1$ 层的点，那么转移就是某个区间内的点只会被转移 $c-1$ 次，区间外的会被转移 $c$ 次，差分即可。状态 $O(n)$，转移视实现为 $O(\log n)$ 或 $O(1)$，总复杂度 $O(\log n)$ 或精细实现可做到 $O(n)$。

# 代码

`main` 函数的一小部分是赛后补的，马蜂有点割裂。`solve` 函数赛时没时间了，写的比较快，所以很丑。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int rd(){
    int r=0,w=0;char ch=getchar();
    while(ch<'0'||ch>'9') w=ch=='-'?1:0,ch=getchar();
    while(ch>='0'&&ch<='9') r=r*10+(ch^48),ch=getchar();
    return w?-r:r;
}
const int N=5e5+5,mod=1e9+7;
int n,q,dep[N],fa[N][20],siz[N],dfn[N],idfn[N],tim,fac[N];
vector<int> g[N],cx[N],f[N];
void dfs(int u,int f){
    siz[u]=1; idfn[dfn[u]=++tim]=u;
    cx[dep[u]=dep[fa[u][0]=f]+1].push_back(dfn[u]);
    for(int i=1;i<20;i++) fa[u][i]=fa[fa[u][i-1]][i-1];
    for(auto v:g[u]) if(v!=f) dfs(v,u),siz[u]+=siz[v];
}
int lca(int u,int v){
    if(dep[u]<dep[v]) swap(u,v);
    for(int i=19;~i;i--) if(dep[fa[u][i]]>=dep[v]) u=fa[u][i];
    if(u==v) return u;
    for(int i=19;~i;i--) if(fa[u][i]!=fa[v][i]) u=fa[u][i],v=fa[v][i];
    return fa[u][0];
}
inline int dis(int u,int v){return dep[u]+dep[v]-2*dep[lca(u,v)];}
int kth(int u,int k){
    k=min(k,dep[u]-1);
    for(int i=19;~i;i--) if((k>>i)&1) u=fa[u][i];
    return u;
}
int solve(int k){
    for(int i=1;!cx[i].empty();i++){
        if(cx[i].size()>1){
            int u=idfn[cx[i][0]];
            for(int j=1;j<cx[i].size();j++) u=lca(u,idfn[cx[i][j]]);
            if(i*2-dep[u]*2>k) return 0;
        }
        f[i].resize(cx[i].size()+1);
        fill(f[i].begin(),f[i].end(),0);
    }
    f[1][0]=1;
    int ans=0;
    for(int i=1;;i++){
        if(cx[i+1].empty()){
            for(int j=0;j<cx[i].size();j++) ans=(ans+f[i][j])%mod;
            return ans;
        }
        if(cx[i+1].size()==1){
            int v=idfn[cx[i+1][0]];
            for(int j=0;j<cx[i].size();j++) if(dis(idfn[cx[i][j]],v)<=k)
                f[i+1][0]=(f[i+1][0]+f[i][j])%mod;
        }
        else{
            int tmp1=fac[cx[i+1].size()-2],tmp2=(k-1)/2;
            for(int j=0;j<cx[i].size();j++){
                int xzn=kth(idfn[cx[i][j]],tmp2),
                fir=lower_bound(cx[i+1].begin(),cx[i+1].end(),dfn[xzn])-cx[i+1].begin(),
                lst=lower_bound(cx[i+1].begin(),cx[i+1].end(),dfn[xzn]+siz[xzn])-cx[i+1].begin(),
                wtf=tmp1*f[i][j]%mod;
                (f[i+1][0]+=wtf*(lst-fir))%=mod;
                (f[i+1][fir]-=wtf)%=mod;
                (f[i+1][lst]+=wtf)%=mod;
            }
            for(int j=1;j<cx[i+1].size();j++) (f[i+1][j]+=f[i+1][j-1])%=mod;
        }
    }
    return -1;
}
signed main(){
    for(int i=fac[0]=1;i<N;i++) fac[i]=fac[i-1]*i%mod;
    for(int T=rd();T--;){
        n=rd(),q=rd(),tim=0;
        for(int i=1,u,v;i<n;i++){
            u=rd(),v=rd();
            g[u].push_back(v);
            g[v].push_back(u);
        }
        dfs(1,0);
        int D=0,P=1;
        for(int i=1;!cx[i].empty();i++){
            int cnt=cx[i].size();
            P=P*fac[cnt]%mod;
            if(cnt>1){
                int u=idfn[cx[i][0]];
                for(int j=1;j<cnt;j++) u=lca(u,idfn[cx[i][j]]);
                D=max(D,i*2-dep[u]*2);
            }
        }
        int ansD=-1;
        while(q--){
            int K=rd();
            if(K<D) printf("0 ");
            else if(K>D) printf("%lld ",P);
            else{
                if(ansD==-1) ansD=solve(D);
                printf("%lld ",(mod+ansD)%mod);
            }
        }
        putchar('\n');
        for(int i=1;i<=n;i++) g[i].clear(),cx[i].clear(),f[i].clear();
    }
    return 0;
}
```
