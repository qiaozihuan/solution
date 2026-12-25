直接想法是把 $1\sim x$ 这条链拿出来 DP。设 $f_{x,i}$ 表示递归到 $x$ 的时候 $x$ 的拓扑序是 $i$ 的方案数（暂且未考虑 $x$ 的子树）。那么有转移：
$$
f_{y\in son_{x},i+k-1}=\sum f_{x,i} \times {n-siz_{x}-i+1+siz_{x}-siz_{y}-1\choose siz_{x}-siz_{y}-1}\times C
$$
其中中间的组合数代表合并拓扑序在 $x$ 点之后的方案数，有两部分：

- 一个是 $x$ 的祖先的其他子树构成的拓扑序，一共有 $n-siz_{x}-i+1$ 个。
- 另一部分是当前 $x$ 除去儿子 $y$ 的其他儿子构成的拓扑序，一共 $siz_{x}-siz_{y}-1$ 个。

最后乘上 $C$（ $x$ 除去 $y$ 子树的其他子树的拓扑序数）就能够转移了。

显然注意到一个 $f_{x,i}$ 对于转移的 $y$ 是一段后缀，所以前缀和优化一下就是 $O(n^2)$ 的了。

注意最后求解答案的时候还要考虑 $x$ 本身的儿子带来的贡献。

```cpp
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;
const ll maxn=5005, mo=1e9+7;

ll n;
ll siz[maxn], cnt[maxn], f[maxn][maxn], c[maxn][maxn], b[maxn];
vector<ll> g[maxn];

ll qpow(ll a,ll p) {
    ll res=1;
    while(p) {
        if(p&1) res=res*a%mo;
        p>>=1, a=a*a%mo;
    }
    return res;
}

void dfs(ll x) {
    cnt[x]=siz[x]=1;
    for(ll y:g[x]) {
        dfs(y);
        cnt[x]=cnt[x]*cnt[y]%mo*c[siz[x]+siz[y]-1][siz[y]]%mo;
        siz[x]+= siz[y];
    }
    return ;
}

void dfs2(ll x) {
    for(ll y:g[x]) {
        ll C=cnt[x]*qpow(cnt[y],mo-2)%mo*qpow(c[siz[x]-1][siz[y]],mo-2)%mo;
        for(ll i=1;i<=n-siz[x]+1;i++) {
            ll C2=c[n-siz[x]-i+1+siz[x]-siz[y]-1][siz[x]-siz[y]-1]*f[x][i]%mo*C%mo;
            f[y][i+1]=(f[y][i+1]+C2)%mo;
        }
        for(ll i=2;i<=n-siz[y]+1;i++) f[y][i]=(f[y][i]+f[y][i-1])%mo;
        dfs2(y);
    }
    return ;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    cin>>n;
    for(ll i=0;i<=n;i++) {
        for(ll j=0;j<=i;j++) {
            if(!j||i==j) c[i][j]=1;
            else c[i][j]=(c[i-1][j-1]+c[i-1][j])%mo;
        }
    }
    for(ll i=2;i<=n;i++) {
        ll p; cin>>p;
        g[p].push_back(i);
    }
    for(ll i=1;i<=n;i++) cin>>b[i];
    f[1][1]=1;
    dfs(1), dfs2(1);
    for(ll i=1;i<=n;i++) {
        ll ans=0;
        for(ll j=1;j<=n;j++) ans=(ans+b[j]*f[i][j]%mo*cnt[i]%mo*c[n-siz[i]-j+1+siz[i]-1][siz[i]-1]%mo)%mo;
        cout<<ans<<' ';
    }
    cout<<'\n';
    return 0;
}
```
