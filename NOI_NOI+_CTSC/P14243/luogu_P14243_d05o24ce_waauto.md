趁这个题降难度之前，先写好题解。

对于一个数询问 $k\min x\oplus a_i$ 显然可以使用 $01$ trie 解决，我们先建好 $01$ trie。

先差分拆成 $ans[0,r]-ans[0,l-1]$ 接下来问题就变成了询问一个 $r$ 和 $k$，求出 $0$ 到 $r$ 中所有数异或上这个数列的 $k\min$。

先想一个比较暴力的策略，我们在 $01$ trie 上 dp，从高到低，如果这一位的权大于 $[0,r]$ 的所有数，那么就可以用普通询问 $k\min$ 的方式解决，不多赘述，不会可以看代码。

否则会在这一位上发生分歧，不妨拆成这一位是 $1$ 和这一位是 $0$ 两种情况，先分别计算应该去往哪里和这一位的贡献，再拆开成两个不同的 $r$ 到下一位。

事实上，这一位是 $1$ 的数就是 $r-val$ 的所有数加上 $val$，这一位是 $0$ 的数就是 $val－1$，其中 $val$ 表示这一位的权值。

这看上去无从下手，但容易发现 $val-1$ 的值是固定的！与原先的 $r$ 没有关系，再加上 $k$ 一定不超过这颗子树的大小，这样的询问种类数在每一层的数目和都是 $n$，总和就是 $n\log V$ 种状态，我们要是预处理出每一种这样的状态的权值就解决了这个问题！

这是可行的，因为 $r=val-1$ 时，恰好会被拆成 $r_1=val－1$，$r_2=val-1$ 两个子问题，我们从下到上 dp 预处理这个过程，就可以 $n\log V$ 预处理出来。

至此，时间复杂度 $(n+q)\log V$，空间复杂度 $n\log V$，我们解决了这个问题。

较为经典的部分未在题解中体现，但可以在代码中容易看懂。

```cpp
#include <bits/stdc++.h>
using namespace std;
int n,q;
using ll=long long;
const int mod=998244353;
const int N=1e5+5;
struct trie{
    int ls,rs,siz;
    ll val;
    vector<ll>f;
}t[N*70];
int cnt=1;
inline void ins(ll x){
    int nw=1;
    t[1].val=(1ll<<61);
    for(ll i=60;i>=0;i--){
        if(x&(1ll<<i)){
            if(!t[nw].rs)t[nw].rs=++cnt,t[cnt].val=1ll<<i;
            nw=t[nw].rs;
        }
        else {
            if(!t[nw].ls)t[nw].ls=++cnt,t[cnt].val=1ll<<i;
            nw=t[nw].ls;
        }
        ++t[nw].siz;
    }
}
inline void dp(int u){
    // cerr<<t[u].val<<endl;
    t[u].f.assign(t[u].siz+1,0);
    if(t[u].ls)dp(t[u].ls);
    if(t[u].rs)dp(t[u].rs);
    if(t[u].val==1){
        for(int i=0;i<=t[u].siz;i++){
            t[u].val=0;
        }
        return;
    }
    if(u==1)return;
    ll k=t[u].val>>1;
    for(int i=1;i<=t[u].siz;i++){
        if(t[t[u].rs].siz>=i){
            t[u].f[i]=t[t[u].rs].f[i];
        }
        else {
            t[u].f[i]=(k%mod*((k)%mod)%mod+t[t[u].ls].f[i-t[t[u].rs].siz])%mod;
        }
        if(t[t[u].ls].siz>=i){
            t[u].f[i]=(t[u].f[i]+t[t[u].ls].f[i])%mod;
        }
        else {
            t[u].f[i]=(t[u].f[i]+(k%mod)*(k%mod)%mod+t[t[u].rs].f[i-t[t[u].ls].siz])%mod;
        }
    }
}
inline ll qry(ll r,int k){
    int nw=1;
    ll ans=0;
    for(int i=60;i>=0;i--){
        if((1ll<<i)>r){
            if(t[t[nw].ls].siz<k){
                ans+=(1ll<<i)%mod*((r+1)%mod)%mod;
                ans%=mod;
                k-=t[t[nw].ls].siz;
                nw=t[nw].rs;
            }
            else {
                nw=t[nw].ls;
            }
        }
        else {
            if(t[t[nw].ls].siz>=k)ans=(ans+t[t[nw].ls].f[k])%mod;
            else ans=(ans+t[t[nw].rs].f[k-t[t[nw].ls].siz]+((1ll<<(i))%mod)*((1ll<<i)%mod)%mod)%mod;
            if(t[t[nw].rs].siz>=k){
                nw=t[nw].rs;
            }
            else {
                ans=(ans+(1ll<<i)%mod*((r-(1ll<<i)+1)%mod))%mod;
                k-=t[t[nw].rs].siz;
                nw=t[nw].ls;
            }
            r-=(1ll<<i);
        }
    }
    return ans;
}
inline void mian(){
    cin>>n>>q;
    for(int i=1;i<=n;i++){
        ll x;
        cin>>x;
        ins(x);
    }
    dp(1);//return;
    while(q--){
        ll l,r,k;
        cin>>l>>r>>k;
        ll ans=qry(r,k);
        if(l)ans=(ans-qry(l-1,k)+mod)%mod;
        cout<<ans<<'\n';
    }
}
int main(){
    cin.tie(nullptr)->sync_with_stdio(false);
    int T=1;
    // cin>>T;
    while(T--)mian();
    return 0;
}
```
