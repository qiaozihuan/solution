优秀的 dp 转换，将题意转换为括号匹配 $x_i=1\to \texttt(,\ x_i=0\to\texttt)$，将括号的值转换为 $\texttt(\to a_i,\ \texttt)\to-a_i$，之后我们所有的括号匹配问题都用转化后的 $a_i$ 值来考虑条件。那么答案就跟尚未匹配的括号的位置有关，最后存活的位置就是所有未匹配的括号位置。

再想一步存活的条件是什么，比如说对于 $x_i=0$ 的右括号位置、只有当它的 $a_i$ 超过了前面尚未匹配的左括号个数它才能存活。设 $sum_i$ 表示 $a_i$ 的前缀和，同时也能表示前缀 “未匹配的左括号和右括号的数量差”。转换成形式化的表示就是 $sum_i\leq \min_{j<i} sum_{j}$ 也就是当前位置的前缀和是前缀最小值，这样就说明没有剩余的前缀 “未匹配的左括号” 则当前位置存活。 

⬆这一步就是将括号匹配问题转换成 $1/-1$ 的序列问题的 trick 应用。

思考 dp 状态，$dp_{i,j,k}$ 分别表示当前 $\sum a_i=j,sum_i-\min \{sum_{pre}\}=k$，我们并不需要知道 $sum_i,\min\{sum_{pre}\}$ 的具体的值，只需要知道两者的差值就可以作为状态了。

转移可以拆成三类：

1. 当前 $x_i=1$，$f_{i,j,k}\gets f_{i-1,j-a_i,k-a_i}$
2. 当前 $x_i=0$，且未存活，$f_{i,j,k}\gets f_{i-1,j-a_i,k+a_i}$
3. 当前 $x_i=0$，存活，$f_{i,j,0}\gets \sum_{k<a_i} f_{i-1,j-a_i,k}$

这样直接写就是 $O(n^4)$ 的，发现可以对角线前缀和优化，优化后就是 $O(n^3)$。

::::info[50pts] 

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define i128 __int128
#define ull unsigned long long
#define rep(i,X,Y) for ( int i=(X);i<=(int)(Y);++i)
#define per(i,X,Y) for ( int i=(X);i>=(int)(Y);--i)
#define pii pair<int,int>
#define pll pair<long long,long long>
#define fi first
#define se second
#define ALL(X) X.begin(),X.end()
#define SZ(X) (int)X.size()
#define pb push_back
#define eb emplace_back
const bool MUL=false;
const int N=510;
const ll P=998244353;

int n,m,a[N],p[N];
ll f[2][N][N],g[2][N][N],fa[N][N],ga[N][N];
void add(ll &x,ll y) {x+=y; if(x>=P) x-=P; if(x<0) x+=P;}
int Solve() {
    cin>>n>>m;
    rep(i,1,n) cin>>a[i];
    rep(i,1,n) cin>>p[i];
    f[0][0][0]=fa[0][0]=1;
    rep(i,1,n) {
        int cur=(i&1),lst=(cur^1);
        memset(f[cur],0,sizeof(f[cur]));
        rep(j,a[i],m) {
            rep(x,a[i]==0?1:a[i],a[i]==0?j:a[i]) {
                rep(k,0,m) {
                    if(k>=x) add(f[cur][j][k],f[lst][j-x][k-x]);
                    if(k+x<=m) add(f[cur][j][k],f[lst][j-x][k+x]);
                }
                ll tot=0;
                rep(l,0,x-1) add(tot,f[lst][j-x][l]);
                add(f[cur][j][0],tot*p[i]%P);
            }
            fa[i][j]=f[cur][j][0];
        }
    }
    g[n+1&1][0][0]=ga[n+1][0]=1;
    per(i,n,1) {
        int cur=(i&1),lst=(cur^1);
        memset(g[cur],0,sizeof(g[cur]));
        rep(j,a[i],m) {
            rep(x,a[i]==0?1:a[i],a[i]==0?j:a[i]) {
                rep(k,0,m) {
                    if(k>=x) add(g[cur][j][k],g[lst][j-x][k-x]);
                    if(k+x<=m) add(g[cur][j][k],g[lst][j-x][k+x]);
                }
                ll tot=0;
                rep(l,0,x-1) add(tot,g[lst][j-x][l]);
                add(g[cur][j][0],tot*p[i]%P);
                add(ga[i][j],tot*p[i]%P);
            }
        }
    }
    ll ans=0;
    rep(i,0,n) rep(j,0,m) {
        add(ans,fa[i][j]*ga[i+1][m-j]%P);
    }
    cout<<ans;
    return 0;
}
signed main() {
    ios::sync_with_stdio(false); cin.tie(nullptr); cout.tie(nullptr);
    // freopen("test.in", "r", stdin); freopen("test.out", "w", stdout);
    int T=1; if(MUL) cin>>T; while (T--) { Solve(); }
    return 0;
}
```
::::

::::success[100pts]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
#define i128 __int128
#define ull unsigned long long
#define rep(i,X,Y) for ( int i=(X);i<=(int)(Y);++i)
#define per(i,X,Y) for ( int i=(X);i>=(int)(Y);--i)
#define pii pair<int,int>
#define pll pair<long long,long long>
#define fi first
#define se second
#define ALL(X) X.begin(),X.end()
#define SZ(X) (int)X.size()
#define pb push_back
#define eb emplace_back
const bool MUL=false;
const int N=510;
const ll P=998244353;

int n,m; 
ll a[N],p[N];
ll f[2][N][N],g[2][N][N],fa[N][N],ga[N][N];
ll sa[N][N],sb[N][N],sc[N],sd[N][N];
void add(ll &x,ll y) {x+=y; if(x>=P) x-=P; if(x<0) x+=P;}
int Solve() {
    cin>>n>>m;
    rep(i,1,n) cin>>a[i];
    rep(i,1,n) cin>>p[i];
    f[0][0][0]=fa[0][0]=1;
    rep(i,1,n) {
        int cur=(i&1),pre=(cur^1);
        memset(f[cur],0,sizeof(f[cur]));
        if(a[i]) {
            rep(j,0,m) {
                rep(k,0,m) {
                    sd[j][k]=f[pre][j][k];
                    if(k) add(sd[j][k],sd[j][k-1]);
                }
            }
            rep(j,a[i],m) {
                rep(k,0,m) {
                    if(k>=a[i]) add(f[cur][j][k],f[pre][j-a[i]][k-a[i]]);
                    if(k+a[i]<=m) add(f[cur][j][k],f[pre][j-a[i]][k+a[i]]);
                }
                // ll tot=0;
                // rep(l,0,a[i]-1) add(tot,f[pre][j-a[i]][l]);
                // add(f[cur][j][0],tot*p[i]%P);
                add(f[cur][j][0],sd[j-a[i]][a[i]-1]*p[i]%P);
                fa[i][j]=f[cur][j][0];
            }
        } else {
            rep(j,0,m) {
                rep(k,0,m) {
                    sa[j][k]=sb[j][k]=f[pre][j][k];
                    if(j&&k) add(sa[j][k],sa[j-1][k-1]);
                    if(j&&k<m) add(sb[j][k],sb[j-1][k+1]);
                }
                sc[j]=sb[j][0];
                if(j) add(sc[j],sc[j-1]);
            }
            rep(j,1,m) {
                rep(k,0,m) {
                    if(j&&k) add(f[cur][j][k],sa[j-1][k-1]);
                    if(j&&k<m) add(f[cur][j][k],sb[j-1][k+1]);
                }
                add(f[cur][j][0],sc[j-1]*p[i]%P);
                fa[i][j]=f[cur][j][0];
            }
        }
    }
    g[n+1&1][0][0]=ga[n+1][0]=1;
    per(i,n,1) {
        int cur=(i&1),pre=(cur^1);
        memset(g[cur],0,sizeof(g[cur]));
        if(a[i]) {
            rep(j,0,m) {
                rep(k,0,m) {
                    sd[j][k]=g[pre][j][k];
                    if(k) add(sd[j][k],sd[j][k-1]);
                }
            }
            rep(j,a[i],m) {
                rep(k,0,m) {
                    if(k>=a[i]) add(g[cur][j][k],g[pre][j-a[i]][k-a[i]]);
                    if(k+a[i]<=m) add(g[cur][j][k],g[pre][j-a[i]][k+a[i]]);
                }
                add(g[cur][j][0],sd[j-a[i]][a[i]-1]*p[i]%P);
                add(ga[i][j],sd[j-a[i]][a[i]-1]*p[i]%P);
            }
        } else {
            rep(j,0,m) {
                rep(k,0,m) {
                    sa[j][k]=sb[j][k]=g[pre][j][k];
                    if(j&&k) add(sa[j][k],sa[j-1][k-1]);
                    if(j&&k<m) add(sb[j][k],sb[j-1][k+1]);
                }
                sc[j]=sb[j][0];
                if(j) add(sc[j],sc[j-1]);
            }
            rep(j,1,m) {
                rep(k,0,m) {
                    if(k) add(g[cur][j][k],sa[j-1][k-1]);
                    if(k<m) add(g[cur][j][k],sb[j-1][k+1]);
                }
                add(g[cur][j][0],sc[j-1]*p[i]%P);
                add(ga[i][j],sc[j-1]*p[i]%P);
            }
        }
        // rep(j,a[i],m) {
        //     rep(x,a[i]==0?1:a[i],a[i]==0?j:a[i]) {
        //         rep(k,0,m) {
        //             if(k>=x) add(g[cur][j][k],g[pre][j-x][k-x]);
        //             if(k+x<=m) add(g[cur][j][k],g[pre][j-x][k+x]);
        //         }
        //         ll tot=0;
        //         rep(l,0,x-1) add(tot,g[pre][j-x][l]);
        //         add(g[cur][j][0],tot*p[i]%P);
        //         add(ga[i][j],tot*p[i]%P);
        //     }
        // }
    }
    ll ans=0;
    rep(i,0,n) rep(j,0,m) {
        add(ans,fa[i][j]*ga[i+1][m-j]%P);
    }
    cout<<ans;
    return 0;
}
signed main() {
    ios::sync_with_stdio(false); cin.tie(nullptr); cout.tie(nullptr);
    // freopen("test.in", "r", stdin); freopen("test.out", "w", stdout);
    int T=1; if(MUL) cin>>T; while (T--) { Solve(); }
    return 0;
}
```
::::
