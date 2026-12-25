没有子任务 7 就是好题。

先贪心试试。将拿着 $x$ 个球跑视作让 $x+1$ 个点分别跑，求路径长总和，这样看每个点必然存在 $X_i\to T$ 的路径。考虑最外围的点，显然要让尽可能少的点有走到最外围的路径，这样可以得出先取最外围点的结论。

那这里就有一个很明显的状态，设 $f_{l,r,0/1}$ 表示最左边 $l-1$ 个和最右边 $r-1$ 个已经取走，现在在第 $l/r$ 个点上的最小代价和。将拿起球的时间统一计算为 $N$，有转移 $f_{l,r,0}+(X_{l+1}-X_{l})(l-r+1+N)\to f_{l+1,r,0}$，剩下三种同理。

现在考虑处理询问。对于起点，有先取左端点和先取右端点两种情况。将 dp 拆分为 $f,g$，分别表示先取左、右端点，其只有初始状态上的区别。对于终点，必然从距离终点最近的左右两个点中的一个过来，枚举一下就可以了。

这样就能做到 $\mathcal{O}(N^2)$，能拿到 $81$ 分。

接下来做法是，发现 $T$ 与 $N$ 同阶，设 $X$ 去重后剩下 $n$ 个点，考虑 $1,2,\ldots,n$ 的点排列，可以发现最短用时与 $n^2$ 同阶，在 $n>10^3$ 时最短用时一定大于 $5\times 10^5$，只需要全输出 `No`。于是只需要处理 $n\le 10^3$ 的情况，套用上述做法即可。

:::success[code]
```cpp
#include<bits/stdc++.h>
#define mp make_pair
#define pb emplace_back
using namespace std;
typedef long long ll;
typedef pair<ll,ll> PIR;
const ll maxN=500007,maxn=2007,ee=3e18;
ll n,L,N,buc[maxN],X[maxn],C[maxn],sC[maxn],q;
ll id[maxN],lm[maxN],rm[maxN];
ll f[maxn][maxn][2],g[maxn][maxn][2];
void ups(ll &a,ll b){a=min(a,b);}
int main(void){
    //freopen("data.in","r",stdin);
    //freopen("data.out","w",stdout);
    ios::sync_with_stdio(0),cin.tie(0);
    cin>>N>>L;
    for(ll i=1,x;i<=N;i++) cin>>x,buc[x]++;
    for(ll i=0;i<=L;i++)if(buc[i]){
        X[++n]=i,C[n]=buc[i],id[i]=n;
        if(n>1000) break;
    }
    if(n>1000){
        cin>>q;
        for(ll i=1;i<=q;i++) cout<<"No\n";
        exit(0);
    }

    for(ll i=1;i<=n;i++) sC[i]=sC[i-1]+C[i];
    for(ll l=1;l<=n;l++)for(ll r=l;r<=n;r++){
        f[l][r][0]=f[l][r][1]=ee;
        g[l][r][0]=g[l][r][1]=ee;
    }
    f[1][n][0]=g[1][n][1]=N;
    for(ll l=1,c;l<=n;l++)for(ll r=n;r>l;r--){
        c=sC[l-1]+N-sC[r]+1;
        ups(f[l+1][r][0],f[l][r][0]+(X[l+1]-X[l])*(c+C[l]));
        ups(f[l+1][r][1],f[l][r][0]+(X[r]-X[l])*(c+C[l]));
        ups(g[l+1][r][0],g[l][r][0]+(X[l+1]-X[l])*(c+C[l]));
        ups(g[l+1][r][1],g[l][r][0]+(X[r]-X[l])*(c+C[l]));

        ups(f[l][r-1][0],f[l][r][1]+(X[r]-X[l])*(c+C[r]));
        ups(f[l][r-1][1],f[l][r][1]+(X[r]-X[r-1])*(c+C[r]));
        ups(g[l][r-1][0],g[l][r][1]+(X[r]-X[l])*(c+C[r]));
        ups(g[l][r-1][1],g[l][r][1]+(X[r]-X[r-1])*(c+C[r]));
    }

    if(buc[0]) lm[0]=1;
    else lm[0]=-1;
    for(ll i=1;i<=L;i++){
        if(buc[i]) lm[i]=id[i];
        else lm[i]=lm[i-1];
    }
    if(buc[L]) rm[L]=n;
    else rm[L]=-1;
    for(ll i=L-1;i>=0;i--){
        if(buc[i]) rm[i]=id[i];
        else rm[i]=rm[i+1];
    }

    cin>>q;
    for(ll i=1,S,G,T,res,E;i<=q;i++){
        cin>>S>>G>>T;
        E=lm[G],res=ee;
        if(E!=-1) res=min(abs(S-X[1])+f[E][E][0],abs(S-X[n])+g[E][E][0])+(G-X[E])*(N+1);
        E=rm[G];
        if(E!=-1) ups(res,min(abs(S-X[1])+f[E][E][0],abs(S-X[n])+g[E][E][0])+(X[E]-G)*(N+1));
        cout<<(res<=T?"Yes":"No")<<"\n";
    }
    return 0;
}
```
:::
