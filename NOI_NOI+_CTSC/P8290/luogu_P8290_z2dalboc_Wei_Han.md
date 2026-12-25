> 一棵无根树，每个点的权值有取值范围 $[l_i,r_i]$，分别求出有多少种链的权值的选择方案使得链上极差不超过 $K$，以及所有合法链的权值和。
> 
> $1 \le n \le 200,1\le K \le 10^9$。

极差肯定不能都放进 dp 里面，考虑钦定最小值，算重的话如果记到 dp 里面太麻烦了，我们直接将 $[i,i+k]$ 的方案容斥掉 $[i+1,i+k]$ 的就行了。

考虑转移，设 $f_i,g_i$ 分别表示方案数和权值和，记 $[l,r]$ 表示当前可用区间，显然有转移：

$$f_u = (r - l + 1)\sum f_v,g_u = (r-l+1)\sum g_v + \frac{(l+r)(r-l+1)}{2}\sum g_v$$

答案统计的话在每个点记个前缀和暴力合并就好了，代码中直接在 dp 的过程里做了，复杂度 $O(nV)$。

:::info[代码]

```cpp
const ll N=1e6+5,M=1e5+5,inv2=500000004;
ll n,K,l[N],r[N],f[N],g[N],L,R,u,v,_1,_2;vector<ll> G[N];
inline void dfs(ll x,ll fa)
{
    ll _l=max(l[x],L),_r=min(r[x],R),len=max(0,_r-_l+1);
    f[x]=len,g[x]=M_(len,A_(_l,_r),inv2),_A(_1,f[x]),_A(_2,g[x]);for(ll y:G[x]) if(y!=fa)
        dfs(y,x),_A(_1,M_(f[x],f[y])),_A(_2,M_(f[x],g[y]),M_(g[x],f[y])),
        _A(f[x],M_(len,f[y])),_A(g[x],M_(len,g[y]),M_(len,A_(_l,_r),inv2,f[y]));
}
inline void solve(ll l,ll r){_1=_2=0;if(l>r) return;L=l,R=r,dfs(1,0);}
bool ED;
signed main(){
    read(n,K);ll mx=0;fo(1,i,n) read(l[i],r[i]),ckmx(mx,r[i]);
    fo(1,i,n-1) read(u,v),G[u].pb(v),G[v].pb(u);ll ans1=0,ans2=0;fo(1,i,mx) 
        solve(i,min(mx,i+K)),_A(ans1,_1),_A(ans2,_2),
        solve(i+1,min(i+K,mx)),_A(ans1,mod-_1),_A(ans2,mod-_2);
    wr(ans1),pr,wr(ans2),pr;
    cerr << "Time: " << (double)clock()/CLOCKS_PER_SEC << "s\n";
    cerr << "Memory: " << abs(&ST - &ED) / 1024.0 / 1024.0 << " MB\n";
    return 0;
}
```

:::

考虑每个点的合法区间 $[l,r]$ 如果不变，那么其贡献系数一定不变，那么，我们可以将一个点的值域分为五段处理 $[1,l_i-k),[l_i-k,l_i),[l_i,r_i-k),[r_i-k,r_i),[r_i,V)$，那么每一段中 $i$ 的转移都是相同的，我们将所有点的值域段拉出来分别处理，在同一值域段内，所有点的转移都是相同的，那么答案与选择的最小值 $x$ 就直接相关了，我们可以使用一个关于 $x$ 的多项式来表示答案的值。

简要分析一下多项式的次数，根据转移，一次转移最多乘上一个二次函数（$\frac{(l+r)(r-l+1)}{2}$ 的那一项），但是此时乘上的是 $f_v$，也就是说，一个子树的多项式次数不超过其 $siz+1$，最终答案不超过 $n+1$ 次。

由于我们最后要的是 $[l,r]$ 中所有答案的和，维护的每个点的点值就需要是前缀和，因此是一个 $n+2$ 次多项式，我们取前 $n+3$ 个点插值即可，这样复杂度就和值域无关了，复杂度 $O(n^3)$。

:::info[代码]

```cpp
const ll N=1e6+5,M=1e5+5,inv2=500000004;
ll n,K,l[N],r[N],f[N],g[N],a[N],b[N],pre[N],suf[N],L,R,u,v,_1,_2;vector<ll> G[N];
inline void dfs(ll x,ll fa)
{
    ll _l=max(l[x],L),_r=min(r[x],R),len=max(0,_r-_l+1);
    f[x]=len,g[x]=M_(len,A_(_l,_r),inv2),_A(_1,f[x]),_A(_2,g[x]);for(ll y:G[x]) if(y!=fa)
        dfs(y,x),_A(_1,M_(f[x],f[y])),_A(_2,M_(f[x],g[y]),M_(g[x],f[y])),
        _A(f[x],M_(len,f[y])),_A(g[x],M_(len,g[y]),M_(len,A_(_l,_r),inv2,f[y]));
}
inline void solve(ll l,ll r){_1=_2=0;if(l>r) return;L=l,R=r,dfs(1,0);}
bool ED;
signed main(){
    read(n,K);ll mx=0;vector<ll> vec;vec.pb(1);InitC(n+5);
    fo(1,i,n) read(l[i],r[i]),ckmx(mx,r[i]),
        vec.pb(l[i]-K),vec.pb(l[i]),vec.pb(r[i]-K),vec.pb(r[i]);vec.pb(mx+1);
    sort(all(vec)),vec.erase(unique(all(vec)),vec.end());
    fo(1,i,n-1) read(u,v),G[u].pb(v),G[v].pb(u);ll ans1=0,ans2=0;
    ll las=0,num=0;pre[0]=suf[n+4]=1;for(ll i:vec)
    {
        if(las<1||las>mx){las=i;continue;}
        if(i-las<=n+3) fo(las,j,i-1) solve(j,j+K),_A(ans1,_1),_A(ans2,_2),solve(j+1,j+K),_A(ans1,mod-_1),_A(ans2,mod-_2);
        else
        {
            fo(las,j,las+n+2)
                solve(j,j+K),a[j-las+1]=A_(a[j-las],_1),b[j-las+1]=A_(b[j-las],_2),
                solve(j+1,j+K),_A(a[j-las+1],mod-_1),_A(b[j-las+1],mod-_2);
            fo(1,j,n+3) pre[j]=M_(pre[j-1],i-las-j);Fo(n+3,j,1) suf[j]=M_(suf[j+1],i-las-j);
            fo(1,j,n+3) num=M_(pre[j-1],suf[j+1],Inv[j-1],Inv[n+3-j],(n+3-j)&1?mod-1:1),_A(ans1,M_(num,a[j])),_A(ans2,M_(num,b[j]));
        }las=i;
    }wr(ans1),pr,wr(ans2),pr;
    cerr << "Time: " << (double)clock()/CLOCKS_PER_SEC << "s\n";
    cerr << "Memory: " << abs(&ST - &ED) / 1024.0 / 1024.0 << " MB\n";
    return 0;
}
```

:::
