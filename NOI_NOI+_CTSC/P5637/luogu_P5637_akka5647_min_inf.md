让我们说中文。

首先距离为 $2$ 看起来就很错，设 $f_u$ 为答案，$g_u=\sum\limits_{(u,v)\in T}f_v$，可以列出线性方程组 $f_u=1+\frac{\sum\limits_{(u,v)\in T}(f_v+g_v)-(\operatorname{deg}_u-1)f_u}{1+\sum\limits_{(u,v)\in T}\operatorname{deg}_v}$，这样就只和相邻的点有关。

直接消元显然会倒闭，考虑按照一定顺序确定答案，比如从下往上递推。这样我们没法知道 $f_{fa}$ 和 $g_{fa}$，不过很明显 $f_u$ 和 $g_u$ 可以表示为 $af_{fa}+bg_{fa}+c$，将这个作为 DP 状态，把子树的答案表示为只和 $u$ 有关然后带入 $u$ 的柿子，得到两个形如 $af_u+bg_u+cf_{fa}+dg_{fa}+e$ 的柿子，高斯消元解一下即可得到 $u$ 的 DP 值。

DP 到根的时候显然常数项就是答案，再根据每个点的 DP 值逆推回去就行了。

能跳的距离更大的时候可以设 $f_{u,i}$ 为距离 $u$ 为 $i$ 的点答案之和，可以做到 $O(nk^3)$。

```cpp
void dfs1(int u,int fa){
    Z M[2][5]{};
    // fu = (sum gv + sum fv - degu*fu + fu) / cnt
    // gu = sum fv
    M[0][0]+=deg(u),--M[0][2],--M[0][3],--M[1][2];
    for(auto v:G[u])if(v!=fa){
        dfs1(v,u);
        rep(x,0,1)rep(y,0,2)rep(z,0,x^1)M[x][y<2?y:4]-=dp[v][z][y];
    }
    int cnt=0;
    for(auto v:G[u])cnt+=deg(v);
    Z inv=Z(1)/cnt;
    rep(i,0,4)M[0][i]*=inv;
    ++M[0][0],++M[1][1],--M[0][4];
    if(mk[u])rep(k,0,4)M[0][k]=!k;
    rep(i,0,1){
        int row=-1;
        rep(j,i,1)if(M[j][i].val())row=j;
        assert(~row);
        rep(j,0,4)swap(M[i][j],M[row][j]);
        Z inv=1/M[i][i];
        rep(j,0,4)M[i][j]*=inv;
        row=i^1;
        Z k=M[row][i];
        rep(j,0,4)M[row][j]-=M[i][j]*k;
    }
    rep(x,0,1)rep(y,0,2)dp[u][x][y]=-M[x][y+2];
}
Z f[N],g[N];
void dfs2(int u,int fa){
    for(auto v:G[u])if(v!=fa){
        f[v]=dp[v][0][0]*f[u]+dp[v][0][1]*g[u]+dp[v][0][2];
        g[v]=dp[v][1][0]*f[u]+dp[v][1][1]*g[u]+dp[v][1][2];
        dfs2(v,u);
    }
}

signed main(){
    // freopen(".in","r",stdin);
    // freopen(".out","w",stdout);
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin>>n>>m;
    rep(i,2,n){
        int u,v;cin>>u>>v;
        G[u].push_back(v);
        G[v].push_back(u);
    }
    while(m--){
        int x;cin>>x;
        mk[x]=1;
    }
    dfs1(1,0);
    f[1]=dp[1][0][2],g[1]=dp[1][1][2];
    dfs2(1,0);
    rep(i,1,n)cout<<f[i].val()<<'\n';
}
```
