[P8202 [传智杯 #4 决赛] [yLOI2021] 染色](https://www.luogu.com.cn/problem/P8202)

CSP-S rp++！

---

首先套用 [P5664 [CSP-S2019] Emiya 家今天的饭](https://www.luogu.com.cn/problem/P5664) 的套路，考虑容斥，答案为“不考虑约束 3 的方案数”减去“存在至少一种颜色被使用的次数超过 $\lfloor \frac{n}{3} \rfloor + 1$ 的方案数”加上“存在两种颜色被使用的次数超过 $\lfloor \frac{n}{3} \rfloor + 1$ 的方案数”。最后要加上这个是因为它在之前被减去了两次。

先考虑不考虑约束 3 的方案数：不妨钦定根节点的颜色，共 $m$ 种选择。对于每个其他节点，其只要不与父节点颜色相同即可，即有 $(m-1)$ 种选择。于是总方案数即为 $m(m-1)^{n-1}$。

再考虑存在至少一种颜色被使用的次数超过 $\lfloor \frac{n}{3} \rfloor + 1$ 的方案数。考虑 dp。不难发现钦定哪种颜色为超限的颜色其方案数都是一样的，因此最终答案乘上 $m$ 即可。设 $f_{i,j,k}$ 表示考虑以 $i$ 为根的子树，共选了 $j$ 个超限的颜色，点 $i$ 选 / 不选超限的颜色。这是一个树上背包，设现在考虑点 $u$，我们枚举 $v,i,j$，分别表示现在转移 $v$，$v$ 之前的子树共选了 $i$ 个超限的颜色，以 $v$ 为根的子树选了 $j$ 个，则状态转移为：

$$

f_{u,i+j,0}\leftarrow f_{u,i+j,0}+f_{u,i,0} \times (f_{v,j,0}\times \frac{m-2}{m-1} +f_{v,j,1}) \\

f_{u,i+j,1} \leftarrow f_{u,i+j,1} + f_{u,i,1} \times f_{v,j,0}

$$

前者 $f_{v,j,0}$ 要乘 $\frac{m-2}{m-1}$ 是因为相邻节点颜色不能相同的限制，$f_{v,j,0}$ 下的 $v$ 有 $m-1$（不能是超限的颜色） 种取值，其中有一种与 $f_{u,i+j,0}$ 下的 $u$ 的颜色相同。

初始化 $f_{u,0,0}=1,f_{u,1,1}=m-1$。 

最后考虑存在两种颜色被使用的次数超过 $\lfloor \frac{n}{3} \rfloor + 1$ 的方案数。依旧 dp。类似地，不关注具体超限的颜色，最终答案乘上 $\binom{m}{2}$ 即可。设 $g_{i,j,k,l}$ 表示以 $i$ 为根的子树，共选了 $j$ 个第一种超限的颜色，$k$ 个第二种超限的颜色，点 $i$ 不选超限的颜色 / 选第一种超限的颜色 / 选第二种超限的颜色。设现在考虑点 $u$，我们枚举 $v,i,j,x,y$ 分别表示现在转移 $v$，$v$ 之前的子树共选了 $i$ 个第一种超限的颜色，$x$ 个第二种超限的颜色，以 $v$ 为根的子树选了 $j$ 个第一种超限的颜色，$y$ 个第二种超限的颜色，则状态转移为：

$$

g_{u,i+j,x+y,0} \leftarrow g_{u,i+j,x+y,0} + g_{u,i,x,0} \times (g_{v,j,y,0} \times \frac{m-3}{m-2}+g_{v,j,y,1}+g_{v,j,y,2})\\

g_{u,i+j,x+y,1} \leftarrow g_{u,i+j,x+y,1} + g_{u,i,x,1} \times (g_{v,j,y,0}+g_{v,j,y,2})\\

g_{u,i+j,x+y,2} \leftarrow g_{u,i+j,x+y,2} + g_{u,i,x,2} \times (g_{v,j,y,0}+g_{v,j,y,1})\\

$$

对照 $f$ 的转移应该是好理解的。

最后统计答案就直接枚举超限的颜色选几个然后直接加即可，别忘了要乘上 $m$ 或 $\binom{m}{2}$。

时间复杂度为 $O(n^4)$，这部分证明可以看洛谷上的文章。

---

::::success[代码]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
#define FOR(i,a,b) for(int i=(a),E##i=(b);i<=E##i;i++)
#define REV(i,a,b) for(int i=(a),E##i=(b);i>=E##i;i--)
#define CLOSE_TIE ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
#define psbk push_back
#define mkp make_pair
#define endl '\n'
template <typename T>
void _outval(string s,int p,const T &t) {cout<<s.substr(p,s.length()-p)<<'='<<t<<endl; }
template <typename T, typename... Args>
void _outval(string s,int p,const T &t,const Args &...rest){
    string n="";
    while(s[p]!=',') n+=s[p++];
    cout<<n<<'='<<t<<", ";
    _outval(s,p+1,rest...);
}
#define outval(...) _outval(#__VA_ARGS__,0,__VA_ARGS__)
#define outarr(a,be,ed)\
{cout<<(#a)<<": ";\
FOR(iiii,be,ed)cout<<'['<<iiii<<"]="<<a[iiii]<<(iiii<ed?", ":"\n");}
const int N=105;
const ll mod=998244353;
int n,sz[N];
vector<int> e[N];
ll m,lim,invM1,invM2,f[N][N][2],g[N][N][N][3],tf[N][2],tg[N][N][3];
ll qpow(ll a,ll b){
    ll res=1;
    while(b){
        if(b&1ll) res=res*a%mod;
        a=a*a%mod;
        b>>=1ll;
    }
    return res;
}
ll inv(ll x){return qpow(x,mod-2);}
void dfs(int u,int fa){
    f[u][1][1]=1ll;
    f[u][0][0]=m-1ll;
    g[u][1][0][1]=g[u][0][1][2]=1ll;
    g[u][0][0][0]=m-2ll;
    sz[u]=1;
    for(int v:e[u]){
        if(v==fa) continue;
        dfs(v,u);
        FOR(i,0,sz[u]){
            memcpy(tf[i],f[u][i],sizeof tf[i]);
            memset(f[u][i],0,sizeof f[u][i]);
            FOR(j,0,sz[u]){
                memcpy(tg[i][j],g[u][i][j],sizeof tg[i][j]);
                memset(g[u][i][j],0,sizeof g[u][i][j]);
            }
        }
        REV(i,sz[u],0){
            REV(j,sz[v],0){
                f[u][i+j][0]=(f[u][i+j][0]+(tf[i][0]*(f[v][j][0]*invM1%mod*(m-2)%mod+
                                                       f[v][j][1])%mod)%mod)%mod;
                f[u][i+j][1]=(f[u][i+j][1]+tf[i][1]*f[v][j][0]%mod)%mod;
                REV(x,sz[u]-i,0)
                    REV(y,sz[v]-j,0){
                        g[u][i+j][x+y][0]=(g[u][i+j][x+y][0]+(tg[i][x][0]*(g[v][j][y][0]*invM2%mod*(m-3)%mod+
                                                                            g[v][j][y][1]+
                                                                            g[v][j][y][2])%mod)%mod)%mod;
                        g[u][i+j][x+y][1]=(g[u][i+j][x+y][1]+(tg[i][x][1]*(g[v][j][y][0]+g[v][j][y][2])%mod)%mod)%mod;
                        g[u][i+j][x+y][2]=(g[u][i+j][x+y][2]+(tg[i][x][2]*(g[v][j][y][0]+g[v][j][y][1])%mod)%mod)%mod;
                    }
            }
        }
        sz[u]+=sz[v];
    }
}
signed main(){
    CLOSE_TIE
    cin>>n>>m;
    FOR(i,1,n-1){
        int u,v;
        cin>>u>>v;
        e[u].psbk(v),e[v].psbk(u);
    }
    invM1=inv(m-1),invM2=inv(m-2);
    dfs(1,0);
    lim=n/3+1;
    ll tot=qpow(m-1,n-1)*m%mod,cnt1=0,cnt2=0;
    FOR(i,lim+1,n){
        cnt1=(cnt1+f[1][i][0]+f[1][i][1])%mod;
        FOR(j,lim+1,n){
            cnt2=(cnt2+g[1][i][j][0]+g[1][i][j][1]+g[1][i][j][2])%mod;
        }
    }
    cnt1=cnt1*m%mod; cnt2=cnt2*m%mod*(m-1)%mod*inv(2ll)%mod;
    ll ans=(tot-cnt1+cnt2+mod)%mod;
    cout<<ans;
    return 0;
}
```
::::
