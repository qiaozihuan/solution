首先注意到深度可以刻画成 $1 \sim x$ 这一条链的数加上 $1$，直接做容易做到 $O(nq)$，考虑差分，把 $l \sim r$ 拆成 $1 \sim r$ 和 $1 \sim l-1$，差分一下即可，维护方式就是链加链求和，时间复杂度 $O(n \log^2 n)$。

:::info[参考代码]
```cpp
/*
OI 2025 RP++!!!

author: wmrqwq[alsu]

time: 2025/7/12

contest:

Tips:

RE, MLE?
greedy, dp?
natural time?
map, umap?
giveup rating, get score.
brute force, right solution?
%mod? std/run/maker/checker?
add bruteforce?
clear?
double, long double?
O(n)? O(n^2)!
make data!

last but not least.

bruteforce -> SegTree?
Think more.
*/
//#pragma GCC optimize("Ofast")
//#pragma GCC optimize("unroll-loops")
//#pragma GCC target("sse,sse2,sse3,ssse3,sse4,popcnt,abm,mmx,avx,avx2,tune=native")
#include<bits/stdc++.h>
using namespace std;
//#define map unordered_map
#define re register
#define ll long long
#define cll const ll
#define forl(i,a,b) for(re ll (i)=(a);i<=(b);(i)++)
#define forr(i,a,b) for(re ll (i)=(a);i>=(b);(i)--)
#define forll(i,a,b,c) for(re ll (i)=(a);i<=(b);(i)+=(c))
#define forrr(i,a,b,c) for(re ll (i)=(a);i>=(b);(i)-=(c))
#define forL(i,a,b,c) for(re ll (i)=(a);((i)<=(b)) && (c);(i)++)
#define forR(i,a,b,c) for(re ll (i)=(a);((i)>=(b)) && (c);(i)--)
#define forLL(i,a,b,c,d) for(re ll (i)=(a);((i)<=(b)) && (d);(i)+=(c))
#define forRR(i,a,b,c,d) for(re ll (i)=(a);((i)>=(b)) && (d);(i)-=(c))
#define pii pair<ll,ll>
#define mid ((l+r)>>1)
#define lowbit(x) (x&-x)
#define pb push_back
#define IOS ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
#define endl '\n'
#define QwQ return 0;
#define db long double
#define ull unsigned long long
#define lcm(x,y) (1ll*(x)/__gcd(x,y)*(y))
#define Sum(x,y) (1ll*((x)+(y))*((y)-(x)+1)/2)
#define x first
#define y second
#define aty cout<<"Yes\n";
#define atn cout<<"No\n";
#define cfy cout<<"YES\n";
#define cfn cout<<"NO\n";
#define xxy cout<<"yes\n";
#define xxn cout<<"no\n";
#define printcf(x) x?cout<<"YES\n":cout<<"NO\n";
#define printat(x) x?cout<<"Yes\n":cout<<"No\n";
#define printxx(x) x?cout<<"yes\n":cout<<"no\n";
#define maxqueue priority_queue<ll>
#define minqueue priority_queue<ll,vector<ll>,greater<ll>>
#define bug1 cout<<"bug1,AWaDa?\n";
#define bug2 cout<<"bug2,AWaDa!\n";
#define bug3 cout<<"bug3,AKTang?\n";
#define bug4 cout<<"bug4,AKTang!\n";
#define IM (ll)1e9
#define LM (ll)1e18
#define MIM (ll)-1e9
#define MLM (ll)-1e18
#define sort stable_sort
ll rd(ll&x){cin>>x;return x;}ll rd(){ll x;cin>>x;return x;}
ll pw(ll x,ll y,ll mod){if(mod==1)return 0;if(y==0)return 1;if(x==0)return 0;ll an=1,tmp=x;while(y){if(y&1)an=(an*tmp)%mod;tmp=(tmp*tmp)%mod;y>>=1;}return an;}
ll pw(ll x){return 1ll<<x;}
template<typename T1,typename T2>bool Max(T1&x,T2 y){if(y>x)return x=y,1;return 0;}template<typename T1,typename T2>bool Min(T1&x,T2 y){if(y<x)return x=y,1;return 0;}ll Ss=chrono::steady_clock::now().time_since_epoch().count();mt19937_64 Apple(Ss);ll rand_lr(ll l,ll r){return Apple()%(r-l+1)+l;}
cll mod=201314,N=300010;ll fac[N],inv[N];void init(){fac[0]=1;forl(i,1,N-5)fac[i]=i*fac[i-1],fac[i]%=mod;inv[N-5]=pw(fac[N-5],mod-2,mod);forr(i,N-5,1)inv[i-1]=inv[i]*i%mod;}ll C(ll n,ll m){if(n<m || m<0)return 0;return (fac[n]%mod)*(inv[n-m]*inv[m]%mod)%mod;}
void add(ll&x,ll y){x=((x+y)%mod+mod)%mod;}void del(ll&x,ll y){x=(x%mod-y%mod+mod)%mod;}
ll _t_;
struct BIT{
    ll maxn;
    ll tree[1000010];
    void clear(ll l){
        forl(i,0,l)
            tree[i]=0;
    }
    void add(ll x,ll y){
        for(;x<=maxn;x+=lowbit(x))
            tree[x]+=y;
    }
    ll query(ll x){
        ll S=0;
        for(;x;x-=lowbit(x))
            S+=tree[x];
        return S;
    }
    ll query(ll l,ll r){
        return query(r)-query(l-1);
    }
};
ll lg[1000010];
void Init(){
    forl(i,2,1e6+5)
        lg[i]=lg[i>>1]+1;
}
//xw
ll n,m,k;
ll l,r,x,y;
ll ans[100010];
vector<ll>G[100010];
ll f[100010],top[100010],dep[100010],son[100010];
ll dfn[100010],id[100010];
ll sz[100010];
void Dfs1(ll x,ll fa)
{
    f[x]=fa,dep[x]=dep[fa]+1;
    sz[x]=1,son[x]=0;
    for(auto i:G[x])
        if(i!=fa)
        {
            Dfs1(i,x);
            if(sz[son[x]]<sz[i])
                son[x]=i;
            sz[x]+=sz[i];
        }
}
void Dfs2(ll x,ll hd)
{
    dfn[x]=++k,id[k]=x;
    top[x]=hd;
    if(son[x])
        Dfs2(son[x],hd);
    for(auto i:G[x])
        if(i!=f[x] && i!=son[x])
            Dfs2(i,i);
}
struct node{
    ll x,y,id;
    friend bool operator < (node x,node y){
        return x.x<y.x;
    }
};
struct SegTree{
    struct node{
        ll l,r,sum,tag;
    }tree[400010];
    void pushup(ll x){
        tree[x].sum=(tree[x*2].sum+tree[x*2+1].sum)%mod;
    }
    void pushdown(ll x)
    {
        if(tree[x].tag)
        {
            add(tree[x*2].sum,(tree[x*2].r-tree[x*2].l+1)*tree[x].tag);
            add(tree[x*2+1].sum,(tree[x*2+1].r-tree[x*2+1].l+1)*tree[x].tag);
            add(tree[x*2].tag,tree[x].tag);
            add(tree[x*2+1].tag,tree[x].tag);
            tree[x].tag=0;
        }
    }
    void build(ll x,ll l,ll r)
    {
        tree[x].l=l,tree[x].r=r;
        if(l==r)
            return ;
        build(x*2,l,mid);
        build(x*2+1,mid+1,r);
        pushup(x);
    }
    void upd(ll x,ll l,ll r,ll y)
    {
        // cout<<l<<' '<<r<<'\n';
        if(l<=tree[x].l && tree[x].r<=r)
        {
            add(tree[x].tag,y);
            add(tree[x].sum,(tree[x].r-tree[x].l+1)*y);
            return ;
        }
        pushdown(x);
        ll Mid=(tree[x].l+tree[x].r)/2;
        if(l<=Mid)
            upd(x*2,l,r,y);
        if(Mid<r)
            upd(x*2+1,l,r,y);
        pushup(x);
    }
    ll query(ll x,ll l,ll r)
    {
        if(l<=tree[x].l && tree[x].r<=r)
            return tree[x].sum;
        pushdown(x);
        ll Mid=(tree[x].l+tree[x].r)/2,S=0;
        if(l<=Mid)
            add(S,query(x*2,l,r));
        if(Mid<r)
            add(S,query(x*2+1,l,r));
        return S;
    }
}T;
void upd(ll x,ll y,ll z)//x~y +z
{
    // cerr<<x<<' '<<y<<endl;
    while(top[x]!=top[y])
    {
        // cerr<<x<<' '<<y<<endl;
        if(dep[top[x]]<dep[top[y]])
            swap(x,y);
        T.upd(1,dfn[top[x]],dfn[x],z);
        x=f[top[x]];
    }
    if(dep[x]>dep[y])
        swap(x,y);
    T.upd(1,dfn[x],dfn[y],z);
    // cerr<<"np\n";
}
ll query(ll x,ll y)
{
    // return 0;
    ll S=0;
    while(top[x]!=top[y])
    {
        if(dep[top[x]]<dep[top[y]])
            swap(x,y);
        add(S,T.query(1,dfn[top[x]],dfn[x]));
        x=f[top[x]];
    }
    if(dep[x]>dep[y])
        swap(x,y);
    add(S,T.query(1,dfn[x],dfn[y]));
    return S;
}
vector<node>qry;
//st
void _clear(){}
void solve()
{
    _clear();
    cin>>n>>m;
    forl(i,2,n)
        cin>>x,x++,
        G[i].pb(x),
        G[x].pb(i);
    Dfs1(1,0);
    Dfs2(1,1);
    forl(i,1,m)
    {
        cin>>l>>r>>x,l++,r++,x++;
        if(l-1!=0)
            qry.pb({l-1,x,-i});
        qry.pb({r,x,i});
    }
    T.build(1,1,n);
    sort(qry.begin(),qry.end());
    ll R=0;
    for(auto i:qry)
    {
        while(R<i.x)
            upd(1,++R,1);
        if(i.id>0)
            ans[i.id]+=query(1,i.y);
        else
            ans[-i.id]-=query(1,i.y);
    }
    forl(i,1,m)
        cout<<(ans[i]%mod+mod)%mod<<endl;
}
int main()
{
    Init();
//    freopen("tst.txt","r",stdin);
//    freopen("sans.txt","w",stdout);
    IOS;
    _t_=1;
    // cin>>_t_;
    while(_t_--)
        solve();
    QwQ;
}
```
:::
