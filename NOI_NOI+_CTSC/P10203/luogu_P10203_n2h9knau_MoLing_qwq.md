## 题意

给定一个点仙人掌 $G=(V,E)$，$|V|=n$，$|E|=m$。构建图 $G'=(V,E')$，对每条 $G$ 中的边 $e\in E$，有 $p(e)$ 的概率出现在 $G'$ 中。（令 $q=n$。）对所有点求出 $G'$ 中它所在的极大连通块的大小的期望。

## 树

显然要树形 DP。先钦定根为 $1$，设 $f_i$ 为 $i$ 子树中 $i$ 所在连通块的大小的期望。转移很简单：

$$
f_i=1+\sum_{j\in son_i}p((i,j))f_j
$$

现在 $f_1$ 就是点 $1$ 的答案。为了计算所有点的答案，考虑换根 DP，设 $g_i$ 为 $i$ 所在连通块中位于 $i$ 子树**外**的点数的期望。那么 $g_1=0$，且对于 $i>1$，

$$
g_i=p((fa_i,i))(g_{fa_i}+f_{fa_i}-p((fa_i,i))f_i)
$$

其中 $g_{fa_i}$ 是位于 $fa_i$ 子树外的点数期望，$f_{fa_i}-p((fa_i,i))f_i$ 是位于 $fa_i$ 子树内 $i$ 子树外的点数期望。

于是对于点 $i$，答案就是 $f_i+g_i$。

```cpp
ll f[N],g[N];
void dfs1(int p,int fa){
    f[p]=1;for(edge e:v[p])if(e.to!=fa)dfs1(e.to,p),f[p]=(f[p]+f[e.to]*e.w)%mod;
}
void dfs2(int p,int fa){
    for(edge e:v[p])if(e.to!=fa)g[e.to]=e.w*(g[p]+f[p]-e.w*f[e.to]%mod+mod)%mod,dfs2(e.to,p);
}
void solve(){
    dfs1(1,0);
    g[1]=0;dfs2(1,0);
    while(q--)scanf("%d",&s),printf("%lld\n",(f[s]+g[s])%mod);
}
```

## 仙人掌

现在不能直接说「子树」了。我们需要改变 $f_i$ 与 $g_i$ 的定义。

考虑将所有的环缩成一个点，得到一棵树（其实就是圆方树）。称缩出来的点是方点，其它点是圆点。于是方点对应一个环上的所有点，圆点对应一个不在环上的点。

我们定义一个点的「子树」，为这个点在圆方树上对应点的子树中的所有点，所对应的所有原图中的点所成集合。现在 $f_i,g_i$ 的定义就确定了，并且不难发现对于点 $i$，答案仍为 $f_i+g_i$。

（注：为避免重名，以下代码中的 `h` 数组指的就是 $g_i$。）

```cpp
int sq;
vector<int> rn[N<<1];
vector<edge> re[N<<1];
vector<ll> pro[N<<1];ll pr[N<<1];
int siz[N<<1];
int stk[N],top;edge se[N];bool instk[N];
int rp[N],rid[N],rpos[N];
void dfs1(int p,int fa){
    stk[++top]=p;instk[p]=true;
    for(edge e:v[p])if(e.to!=fa&&e.to!=rp[p]){
        if(instk[e.to]){
            // Find ring
            rp[e.to]=p;
            ++sq;
            int rc=top;
            while(1){
                rn[sq].push_back(stk[rc]);
                if(stk[rc]==e.to)break;
                --rc;
                re[sq].push_back(se[rc]);
            }
            reverse(rn[sq].begin(),rn[sq].end());
            reverse(re[sq].begin(),re[sq].end());
            re[sq].push_back(e);
            siz[sq]=rn[sq].size();
            pro[sq].push_back(re[sq][0].w);
            for(int i=1;i<siz[sq];++i)pro[sq].push_back(pro[sq][i-1]*re[sq][i].w%mod);
            pr[sq]=pro[sq][siz[sq]-1];
            for(int i=0;i<siz[sq];++i)rid[rn[sq][i]]=sq,rpos[rn[sq][i]]=i;
        }
        else se[top]=e,dfs1(e.to,p);
    }
    stk[top--]=0;instk[p]=false;
}
struct nedge{int u,bu,v,bv;ll w;};
vector<nedge> g[N<<1];
vector<ll> z[N<<1],l[N<<1],r[N<<1];
ll f[N],h[N];
void solve(){
    sq=n;
    // Build Tree
    dfs1(1,0);
    for(int i=1;i<=n;++i)if(!rid[i])rid[i]=i;
    for(int i=1;i<=m;++i)if(!(rid[a[i]]&&rid[a[i]]==rid[b[i]])){
        g[rid[a[i]]].push_back({rid[a[i]],rpos[a[i]],rid[b[i]],rpos[b[i]],p[i]});
        g[rid[b[i]]].push_back({rid[b[i]],rpos[b[i]],rid[a[i]],rpos[a[i]],p[i]});
        assert(rpos[a[i]]==0||rpos[b[i]]==0);
    }
    // Calc f_i
    dfs2(rid[1],0);
    // Calc g_i
    dfs3(rid[1],0);
    while(q--)scanf("%d",&s),printf("%lld\n",(f[s]+h[s])%mod);
}
```

### 计算 $f_i$

在圆方树上 DFS，考虑当前点 $i$ 是圆点还是方点。

设 $i$ 在圆方树上连向其儿子的所有边，在**原图中**对应的边集为 $E_i$。

#### $i$ 是圆点

这个简单。

$$
f_i=1+\sum_{(i,j)\in E_i} p((i,j))f_j
$$

#### $i$ 是方点

这个不好做。需要把 $i$ 对应的原图中环上所有点的 $f_j$ 算出来。对所有 $(j,k)\in E_i$，点 $j$ 期望有 $p((j,k))f_k$ 个在 $j$ 所在连通块且在 $k$「子树」中的点。把这个期望挂在点 $j$ 上，对所有环上的点，设这些期望之和为 $z_j-1$。

（接下来的 $i$ 就是指下标了。）设环上的点按顺时针顺序为 $j_1,j_2,\dots,j_s$（以下下标 $\bmod s$ 理解），$j_i$ 与 $j_{i+1}$ 之间的边有 $c_i=p((j_i,j_{i+1}))$ 的概率在 $G'$ 中。设从 $j_x$ 到 $j_y$ 顺时针方向的所有边均在 $G'$ 中的概率为 $r(x,y)$，逆时针方向的所有边均在 $G'$ 中的概率为 $l(x,y)$。于是

$$
l(x,y)=r(y,x)=\prod_{i=y}^{x-1}c_i \\
r(x,y)=l(y,x)=\prod_{i=x}^{y-1}c_i
$$

容易知 $j_x$ 与 $j_y$ 在 $G'$ 中连通的概率为 $1-(1-l(x,y))(1-r(x,y))=l(x,y)+r(x,y)-l(x,y)r(x,y)$。其中无论 $x,y$ 是多少，都有 $l(x,y)r(x,y)=\prod_{i=1}^s c_i=P$。因此

$$
f_{j_k}=z_k+\sum_{1\le i\le s,i\neq k}(l(k,i)+r(k,i)-P)z_i
$$

如果直接算，总体时间复杂度是 $O(n^2)$ 的，不能通过。考虑需要快速计算的是

$$
X_k=\sum_{1\le i\le s,i\neq k}l(k,i)z_i
$$

不难发现有关系（由题 $c_k\neq 0$）

$$
X_k=\frac{X_{k+1}-z_{k+1}}{c_k}+z_{k+1}\frac{P}{c_k}
$$

于是计算一项 $X_k$ 然后递推即可。

```cpp
void dfs2(int p,int fa){
    if(p<=n){
        f[p]=1;
        for(nedge e:g[p])if(e.v!=fa){
            dfs2(e.v,p);
            if(e.v<=n)f[p]=(f[p]+f[e.v]*e.w)%mod;
            else f[p]=(f[p]+f[rn[e.v][e.bv]]*e.w)%mod;
        }
    }
    else{
        z[p].clear();l[p].clear();r[p].clear();
        for(int i=0;i<siz[p];++i)z[p].push_back(1),l[p].push_back(0),r[p].push_back(0);
        for(nedge e:g[p])if(e.v!=fa){
            dfs2(e.v,p);
            if(e.v<=n)z[p][e.bu]=(z[p][e.bu]+f[e.v]*e.w)%mod;
            else z[p][e.bu]=(z[p][e.bu]+f[rn[e.v][e.bv]]*e.w)%mod;
        }
        ll sum=0;
        for(ll x:z[p])sum=(sum+x)%mod;
        r[p][0]=z[p][0];
        for(int i=1;i<siz[p];++i)r[p][0]=(r[p][0]+z[p][i]*pro[p][i-1])%mod;
        for(int i=1;i<siz[p];++i)r[p][i]=(r[p][i-1]-z[p][i-1]+mod+z[p][i-1]*pr[p])%mod*qpow(re[p][i-1].w,mod-2,mod)%mod;
        l[p][0]=z[p][0];
        for(int i=siz[p]-1;i>=1;--i)l[p][0]=(l[p][0]+z[p][i]*pr[p]%mod*qpow(pro[p][i-1],mod-2,mod))%mod;
        for(int i=siz[p]-1;i>=1;--i)l[p][i]=(l[p][(i+1)%siz[p]]-z[p][(i+1)%siz[p]]+mod+z[p][(i+1)%siz[p]]*pr[p])%mod*qpow(re[p][i].w,mod-2,mod)%mod;
        for(int i=0;i<siz[p];++i)f[rn[p][i]]=((l[p][i]+r[p][i]-z[p][i]-(sum-z[p][i])*pr[p])%mod+mod)%mod;
    }
}
```

### 计算 $g_i$

首先圆方树的根对应的所有原图中的点 $i$，都有 $g_i=0$。

考虑遍历到一个不为根的点 $i$。如果 $fa_i$ 为圆点则 $g_i$ 从 $g_{fa_i}$ 继承，令 $k=fa_i$；如果 $fa_i$ 为方点，设 $i$ 与 $fa_i$ 之间的边在原图上在 $fa_i$ 一侧的点是 $k$，则 $g_i$ 从 $g_k$ 继承。

#### $i$ 是圆点

这个简单。

$$
g_i=p((k,i))(g_{k}+f_{k}-p((k,i))f_i)
$$

#### $i$ 是方点

这个也不难做。设 $i$ 对应的环上的点顺时针顺序为 $j_1,j_2,\dots,j_s$，$i$ 与 $fa_i$ 之间的边在原图上在 $i$ 一侧的点是 $j_1$。那么

$$
g_{j_1}=p((k,j_1))(g_{k}+f_{k}-p((k,j_1))f_{j_1}) \\
g_{j_x}=(l(x,1)+r(x,1)-P)g_{j_1}
$$

其中 $l(x,y),r(x,y),P$ 与前文的定义相同。

于是用前缀积计算即可。

```cpp
void dfs3(int p,int fa){
    if(p<=n){
        for(nedge e:g[p])if(e.v!=fa){
            if(e.v<=n)h[e.v]=e.w*(h[p]+f[p]-e.w*f[e.v]%mod+mod)%mod;
            else{
                ll P;
                for(int i=0;i<siz[e.v];++i){
                    if(i==0)P=1;
                    else P=(pro[e.v][i-1]+pr[e.v]*qpow(pro[e.v][i-1],mod-2,mod)-pr[e.v]+mod)%mod;
                    h[rn[e.v][i]]=P*e.w%mod*(h[p]+f[p]-e.w*f[rn[e.v][e.bv]]%mod+mod)%mod;
                }
            }
            dfs3(e.v,p);
        }
    }
    else{
        for(nedge e:g[p])if(e.v!=fa){
            if(e.v<=n)h[e.v]=e.w*(h[rn[p][e.bu]]+f[rn[p][e.bu]]-e.w*f[e.v]%mod+mod)%mod;
            else{
                ll P;
                for(int i=0;i<siz[e.v];++i){
                    if(i==0)P=1;
                    else P=(pro[e.v][i-1]+pr[e.v]*qpow(pro[e.v][i-1],mod-2,mod)-pr[e.v]+mod)%mod;
                    h[rn[e.v][i]]=P*e.w%mod*(h[rn[p][e.bu]]+f[rn[p][e.bu]]-e.w*f[rn[e.v][e.bv]]%mod+mod)%mod;
                }
            }
            dfs3(e.v,p);
        }
    }
}
```

于是这道题就做完了。

时间复杂度 $O(n\log p)$，其中 $p$ 为模数。使用 $O(1)$ 求逆元应该可以做到 $O(n+\log p)$。
