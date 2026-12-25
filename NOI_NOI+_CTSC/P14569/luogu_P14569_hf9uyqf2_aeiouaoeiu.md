考虑 $f_B(N)$ 怎么求，需要在位数最小的同时让字典序尽可能小，不难发现从右往左贪心合并可以满足这样的条件。

从性质 B 入手，设 $f_{i,j,k}$ 表示考虑到从右往左第 $i$ 位，最左端合并出来是 $j$，位于合并后的从右往左第 $k$ 位。转移枚举下一位填什么可以做到 $\mathcal{O}(nB^3)$，大力前缀和可以做到 $\mathcal{O}(nB^2)$。

继续优化，可以发现转移时对于相同的 $(i,j)$，只有系数 $B^k$ 是不同的，考虑把这个东西提取出来单独求和。设 $g_{i,j}$ 表示上文状态下所有可能的 $B^k$ 的和。这样状态就压缩到了 $\mathcal{O}(nB)$。

放开性质 B，是一个传统的数位 dp，再设 $0/1$ 维表示压不压上界即可。转移时注意填的数。

:::info[$\mathcal{O}(nB^2)$]
```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define pob pop_back
#define mp make_pair
using namespace std;
typedef long long ll;
const ll maxn=1000007,ee=1e18,p=998244353;
ll B,n,m,a[maxn],b[maxn],ans;
ll f[2][maxn][2],g[2][maxn][2];
void ups(ll &a,ll b){a=(a+b>=p?(a+b-p):(a+b));}
ll solve(ll n,ll *R){
    ans=0;
    for(ll j=0;j<B;j++){
        f[0][j][0]=f[0][j][1]=0;
        g[0][j][0]=g[0][j][1]=0;
    }
    g[0][0][0]=g[0][0][1]=1;
    for(ll t=1,i0,i1;t<=n;t++){
        i1=(t&1),i0=(i1^1);
        for(ll j=0;j<B;j++){
            f[i1][j][0]=f[i1][j][1]=0;
            g[i1][j][0]=g[i1][j][1]=0;
            for(ll c=0;c<=j;c++){ //add c
                if(c<R[t]){
                    ups(f[i1][j][1],(f[i0][j-c][0]+c*g[i0][j-c][0])%p);
                    ups(g[i1][j][1],g[i0][j-c][0]);
                }else if(c==R[t]){
                    ups(f[i1][j][1],(f[i0][j-c][1]+c*g[i0][j-c][1])%p);
                    ups(g[i1][j][1],g[i0][j-c][1]);
                }
                ups(f[i1][j][0],(f[i0][j-c][0]+c*g[i0][j-c][0])%p);
                ups(g[i1][j][0],g[i0][j-c][0]);
            }
            for(ll c=B-j;c<B;c++){ //add j
                if(j<R[t]){
                    ups(f[i1][j][1],(f[i0][c][0]+B*j%p*g[i0][c][0])%p);
                    ups(g[i1][j][1],g[i0][c][0]*B%p);
                }else if(j==R[t]){
                    ups(f[i1][j][1],(f[i0][c][1]+B*j%p*g[i0][c][1])%p);
                    ups(g[i1][j][1],g[i0][c][1]*B%p);
                }
                ups(f[i1][j][0],(f[i0][c][0]+B*j%p*g[i0][c][0])%p);
                ups(g[i1][j][0],g[i0][c][0]*B%p);
            }
        }
    }
    /*for(ll i=1;i<=n;i++){
        for(ll i=0;i<B;i++) cout<<f[n][i][1]<<" ";
        cout<<"\n";
    }*/
    for(ll i=0;i<B;i++) ups(ans,f[n&1][i][1]);
    return ans;
}
ll calc(void){
    ll s=0,pw=1,res=0;
    for(ll i=1;i<=n;i++){
        if(s+a[i]>=B) res=(res+pw*s)%p,pw=pw*B%p,s=0;
        s+=a[i];
    }
    return (res+s*pw)%p;
}
int main(void){
    //freopen("data.in","r",stdin);
    //freopen("data.out","w",stdout);
    ios::sync_with_stdio(0),cin.tie(0);
    ll T=1; cin>>T;
    for(;T--;){
        cin>>B>>n;
        for(ll i=1;i<=n;i++) cin>>a[i];
        cin>>m;
        for(ll i=1;i<=m;i++) cin>>b[i];
        cout<<(solve(m,b)-solve(n,a)+p+calc())%p<<"\n";
    }
    return 0;
}
```
:::

最后大力前缀和可以做到转移 $\mathcal{O}(1)$。

:::info[code]
```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define pob pop_back
#define mp make_pair
using namespace std;
typedef long long ll;
const ll maxn=1000007,ee=1e18,p=998244353;
ll B,n,m,a[maxn],b[maxn],ans;
ll f[2][maxn][2],g[2][maxn][2];
ll sg[2][maxn][2];
void ups(ll &a,ll b){a=(a+b>=p?(a+b-p):(a+b));}
ll mo(ll a,ll b){return (a>b)?(a-b):(a+p-b);}
ll vf(ll x,ll l,ll r,ll d){
    if(l>r) return 0;
    return mo(f[x][r][d],((l>0)?f[x][l-1][d]:0));
}
ll vg(ll x,ll l,ll r,ll d){
    if(l>r) return 0;
    return mo(g[x][r][d],((l>0)?g[x][l-1][d]:0));
}
ll vsg(ll x,ll l,ll r,ll d){
    if(l>r) return 0;
    ll r1=mo(sg[x][r][d],((l>0)?sg[x][l-1][d]:0));
    ll r2=r*vg(x,l,r,d)%p;
    return mo(r2,r1);
}
ll solve(ll n,ll *R){
    ans=0;
    for(ll j=0;j<B;j++){
        f[0][j][0]=f[0][j][1]=sg[0][j][0]=sg[0][j][1]=0;
        g[0][j][0]=g[0][j][1]=1;
    }
    for(ll t=1,i0,i1,c;t<=n;t++){
        i1=(t&1),i0=(i1^1);
        for(ll j=0;j<B;j++){
            f[i1][j][0]=f[i1][j][1]=0;
            g[i1][j][0]=g[i1][j][1]=0;
            ups(f[i1][j][0],(f[i0][j][0]+vsg(i0,0,j,0))%p);
            ups(g[i1][j][0],g[i0][j][0]);
            ups(f[i1][j][1],(vf(i0,j-R[t]+1,j,0)+vsg(i0,j-R[t]+1,j,0))%p);
            ups(g[i1][j][1],vg(i0,j-R[t]+1,j,0));
            if(j>=R[t]){
                c=R[t];
                ups(f[i1][j][1],(vf(i0,j-c,j-c,1)+c*vg(i0,j-c,j-c,1))%p);
                ups(g[i1][j][1],vg(i0,j-c,j-c,1));
            }
            ups(f[i1][j][0],(vf(i0,B-j,B-1,0)+B*j%p*vg(i0,B-j,B-1,0))%p);
            ups(g[i1][j][0],B*vg(i0,B-j,B-1,0)%p);
            if(j<R[t]){
                ups(f[i1][j][1],(vf(i0,B-j,B-1,0)+B*j%p*vg(i0,B-j,B-1,0))%p);
                ups(g[i1][j][1],B*vg(i0,B-j,B-1,0)%p);
            }else if(j==R[t]){
                ups(f[i1][j][1],(vf(i0,B-j,B-1,1)+B*j%p*vg(i0,B-j,B-1,1))%p);
                ups(g[i1][j][1],B*vg(i0,B-j,B-1,1)%p);
            }
            sg[i1][j][0]=g[i1][j][0]*j%p;
            sg[i1][j][1]=g[i1][j][1]*j%p;
            if(j){
                ups(sg[i1][j][0],sg[i1][j-1][0]);
                ups(sg[i1][j][1],sg[i1][j-1][1]);
                ups(f[i1][j][0],f[i1][j-1][0]);
                ups(f[i1][j][1],f[i1][j-1][1]);
                ups(g[i1][j][0],g[i1][j-1][0]);
                ups(g[i1][j][1],g[i1][j-1][1]);
            }
        }
    }
    return f[n&1][B-1][1];
}
ll calc(void){
    ll s=0,pw=1,res=0;
    for(ll i=1;i<=n;i++){
        if(s+a[i]>=B) res=(res+pw*s)%p,pw=pw*B%p,s=0;
        s+=a[i];
    }
    return (res+s*pw)%p;
}
int main(void){
    //freopen("data.in","r",stdin);
    //freopen("data.out","w",stdout);
    ios::sync_with_stdio(0),cin.tie(0);
    ll T=1; cin>>T;
    for(;T--;){
        cin>>B>>n;
        for(ll i=1;i<=n;i++) cin>>a[i];
        cin>>m;
        for(ll i=1;i<=m;i++) cin>>b[i];
        cout<<(solve(m,b)-solve(n,a)+p+calc())%p<<"\n";
    }
    return 0;
}
```
:::
