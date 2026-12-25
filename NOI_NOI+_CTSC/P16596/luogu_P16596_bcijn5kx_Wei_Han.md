卡成什么了。

考虑求路径异或 $\min$ 的问题在于，我们不好决策每个环选长段还是短段。换一种想法，考虑一种方案全选长或者全选短，然后异或上环的权值就可以表示是否切换，发现将问题转化成了路径选若干环求最小值，前缀线性基即可，复杂度 $O(n\log V + k\log^2 V)$。

然后一些卡常技巧，不知道为什么 $\text{dfn}$ 序 $\operatorname{LCA}$ 在这题跑的比树剖快，链表会被 ```vector``` 快不少，只对方点存线性基，再细化一下空间实现就行了。

[$\text{Submission}$](https://www.luogu.com.cn/record/279460500)

:::info[代码]

```cpp
#include <bits/stdc++.h>
#define INF 0x3f3f3f3f3f3f3f3f
#define inf 0x3f3f3f3f
#define pr putchar(10)
#define fi first
#define se second
#define pp putchar(' ')
#define pii pair<ll,i64>
#define tri tuple<ll,ll,ll>
#define gt(k,x) (get<k>(x))
#define pdi pair<double,ll>
#define mem(aa,bb) memset(aa,bb,sizeof(aa))
#define fo(a,i,b) for(ll i = (a) ; i <= (b) ; ++ i )
#define Fo(a,i,b) for(ll i = (a) ; i >= (b) ; -- i )
#define pb push_back
#define reg register
#define eb emplace_back
#define bct __builtin_popcount 
#define mk make_pair
#define IT iterator
#define all(x) x.begin(),x.end()
#define lbd lower_bound
#define ubd upper_bound
#define lowbit(x) ((x)&(-(x)))
#define gb(x,i) (((x)>>i)&1)
#define IOS ios::sync_with_stdio(false),cin.tie(0),cout.tie(0)
#define deb(a...) [&](auto...b){char s[]=" , ,"#a;strtok(s,",");((cerr<<strtok(0,",")<<"="<<b<<"; "),...)<<endl;}(__LINE__,a)
//#pragma GCC optimize(2)
using namespace std;
bool ST;

typedef long long i64;
typedef unsigned int u32;
typedef unsigned long long u64;
typedef unsigned long long ull;
typedef __int128 i128;
typedef __uint128_t u128;
typedef double db;

typedef int ll;
// typedef long long ll;
// typedef __int128 ll;

#define getchar getchar_unlocked
#define putchar putchar_unlocked

char buf[(1<<20)+5],*p1,*p2;
int getc() {
	if(p1==p2) p1=buf, p2=buf+fread(buf,1,1<<20,stdin);
	return *p1++;
}

const ll mod=1e9+7;
template <class T> inline bool ckmn(T &a,T b){return a>b?a=b,1:0;}
template <class T> inline bool ckmx(T &a,T b){return a<b?a=b,1:0;}
template <class T> inline void _A(T &x,T y){x=(x+y>=mod?x+y-mod:x+y);}
template <class T> inline void _M(T &x,T y){x=1ll*x*y%mod;}
template <class T> inline T A_(T x,T y){return (x+y>=mod?x+y-mod:x+y);}
template <class T> inline T M_(T x,T y){return 1ll*x*y%mod;}
template <class T> inline void read(T &s)
{
   s=0;reg int f=1;reg char c=getc();while(!isdigit(c)){if(c=='-')f=-1;c=getc();}
   while(isdigit(c))s=(s<<3)+(s<<1)+(c^48),c=getc();s*=f;return;
}
template <class T> inline void wr(T x)
{
   if(x<0)putchar('-'),x=-x;int buf[21],top=0;while(x)buf[++top]=x%10,x/=10;
   if(!top)buf[++top]=0;while(top)putchar(buf[top--]^'0');return;
}
template <class T, class ...A> inline void read(T &x,A &...a){read(x);read(a...);}
template <class T, class ...A> inline bool ckmn(T &x,T y,A ...a){return ckmn(x,y)|ckmn(x,a...);}
template <class T, class ...A> inline bool ckmx(T &x,T y,A ...a){return ckmx(x,y)|ckmx(x,a...);}
template <class T, class ...A> inline void _A(T &x,T y,A ...a){_A(x,y),_A(x,a...);}
template <class T, class ...A> inline void _M(T &x,T y,A ...a){_M(x,y),_M(x,a...);}
template <class T, class ...A> inline T A_(T x,T y,A ...a){return A_(A_(x,y),a...);}
template <class T, class ...A> inline T M_(T x,T y,A ...a){return M_(M_(x,y),a...);}

const ll N=1e6+5,M=1e6+5;
ll n,m,k,l,r,v,st[20][N],pre[N],id[N],fa[N],_fa[N],dep[N],len[N],dfn[N],low[N],a[N],vis[N],cnt,vdcc;

struct Graph
{
    ll head[N],tot=1;struct edge{ll v,w,nxt;}e[N<<2];
    inline void add(ll u,ll v,ll w){e[++tot]={v,w,head[u]},head[u]=tot;e[++tot]={u,w,head[v]},head[v]=tot;}
}g,G;

struct LB
{
    vector<ll> bas,tim;
    inline void init(){bas.resize(30,0),tim.resize(30,0);}
    inline void ins(ll k,ll pos,ll _i=29){Fo(_i,i,0) if(gb(k,i)){if(!bas[i]){bas[i]=k,tim[i]=pos;return;}else if(pos>tim[i]) swap(pos,tim[i]),swap(bas[i],k);k^=bas[i];}}
    inline void mrg(LB _){Fo(29,i,0) if(_.bas[i]) ins(_.bas[i],_.tim[i],i);}
}bas[M];
inline void buildG(ll x,ll y,ll w)
{
    ++vdcc;ll sum=w;while(y!=x) G.add(vdcc,y,sum),sum^=a[y],y=fa[y];
    len[vdcc]=sum,G.add(x,vdcc,0);
}
inline void tarjan(ll x,ll f)
{
    low[x]=dfn[x]=++cnt;ll ff=f;
    for(ll i=g.head[x],y=g.e[i].v,w=g.e[i].w;i;i=g.e[i].nxt,y=g.e[i].v,w=g.e[i].w) if(y!=f)
    {
        if(y==ff) vis[x]=1;if(!dfn[y]) fa[y]=x,a[y]=w,tarjan(y,x),ckmn(low[x],low[y]);
        else ckmn(low[x],dfn[y]);if(low[y]>dfn[x]) G.add(x,y,w);
    }else f=0;for(ll i=g.head[x],y=g.e[i].v,w=g.e[i].w;i;i=g.e[i].nxt,y=g.e[i].v,w=g.e[i].w) if((fa[y]!=x||vis[y])&&dfn[y]>dfn[x]) 
        (vis[y]==2||vis[y]==0)?buildG(x,y,w),1:vis[y]=2;
}
inline void dfs(ll x,ll f,ll _f,ll d)
{
    if(x>n) bas[x]=bas[_f],bas[x].ins(len[x],d),_f=x;
    dep[x]=d,_fa[x]=_f,st[0][id[x]=++cnt]=f;for(ll i=G.head[x],y=G.e[i].v,w=G.e[i].w;i;i=G.e[i].nxt,y=G.e[i].v,w=G.e[i].w) if(y!=f) 
        pre[y]=pre[x]^w,dfs(y,x,_f,d+1);
}
inline ll chk(ll x,ll y){return id[x]<id[y]?x:y;}
inline ll LCA(ll x,ll y){if(x==y) return x;if((x=id[x])>(y=id[y])) swap(x,y);ll lg=__lg(y-x);return chk(st[lg][x+1],st[lg][y-(1<<lg)+1]);}
bool ED;
signed main(){
    read(n,m,k);fo(1,i,m) read(l,r,v),(l!=r?g.add(l,r,v),1:1);
    vdcc=n,bas[n].init(),tarjan(1,0),cnt=0,fa[1]=0,dfs(1,0,n,0);
    fo(1,i,__lg(vdcc)) fo(1,j,vdcc-(1<<i)+1) st[i][j]=chk(st[i-1][j],st[i-1][j+(1<<i-1)]);
    fo(1,i,k)
    {
        read(l,r);ll lca=LCA(l,r),ans=pre[l]^pre[r],lim=dep[lca];
        ll _l=_fa[l],_r=_fa[r];LB _=bas[_l];_.mrg(bas[_r]);
        Fo(29,i,0) if(gb(ans,i)&&_.tim[i]>=lim) ans^=_.bas[i];wr(ans),pr;
    }

    cerr << "Time: " << (double)clock()/CLOCKS_PER_SEC << "s\n";
    cerr << "Memory: " << abs(&ST - &ED) / 1024.0 / 1024.0 << " MB\n";
    return 0;
}
```

:::
