比较套路的题，关键是在知道这个转化。

首先把 $dis$ 拆成深度，即 $dis(i,j)=dep_i+dep_j-2 \times dep_{lca(i,j)}$，其中 $dep_x$ 表示 $x$ 到根的距离。

故我们可以这样拆：
$\sum_{x=1}^i\sum_{y=1}^i dis(x,y)=\sum_{x=1}^i\sum_{y=1}^i dep_x+dep_y-2 \times dep_{lca(x,y)}=\sum_{x=1}^i dep_x \times (i-1)\ - \ 2 \times \sum_{x=1}^i \sum_{y=1}^i dep_{lca(x,y)}$。

上面的可以看成两部分，分别统计：

> **part1：** $ans1=\sum_{x=1}^i dep_x$
>
> **part2：** $ans2=2 \times \sum_{x=1}^i \sum_{y=1}^i dep_{lca(x,y)}$
>
> 答案即为 $ans1 \times (i-1) - ans2$。


接着因为是对每个前缀求答案，所以考虑从 **前缀 $i$** 扩展到 **前缀 $i+1$** 的变化，即考虑 $i+1$ 点和前面点配对的贡献。

首先，$ans1$ 直接加上 $dep_{i+1}$ 即可。

接着是 $ans2$。可以把 $dep_{lca(x,i+1)}$ 看成 **$i+1$ 到根的路径** 和 **$x$ 到根的路径** 的 **交的长度**。那么我们把前面的所有 $x \leq i$ 把起到根的路径上所有边加 1，然后查询 $i+1$ 到根上的路径求和即可。

我们如何对路径做加法呢？在他的下面的点上加上即可。

于是用树链剖分维护。

做完这个题推荐可以：

[P4211](https://www.luogu.com.cn/problem/P4211)

[P6778](https://www.luogu.com.cn/problem/P6778)

学一下第一篇题解的通解。

```cpp
#include<iostream>
#include<cstdio>
#include<cmath>
#include<cstring>
#include<algorithm>
#include<cassert>
#include<utility>
#include<queue>
#include<stack>
#include<vector>
#include<map>
#include<set>
#include<bitset>
#include<random>
using namespace std;
#define int long long
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define per(i,r,l) for(int i=(r);i>=(l);i--)
#define debug(x) cout<<#x<<'='<<x<<'\n'
#define pb push_back
#define ll long long
#define x0 __x00
#define y0 __y00
#define ull unsigned long long
#define db double
#define ldb long double
#define int128 __int128
#define pii pair<int,int>
#define pll pair<long long,long long>
#define all(x) (x).begin(),(x).end()
#define fi first
#define se second
#define SZ(x) ((int)(x).size())
#define Base 10
template<typename tp> inline void tomax(tp &a,tp b){a=(b>a?b:a);}
template<typename tp> inline void tomin(tp &a,tp b){a=(b<a?b:a);}
template<typename tp> inline void read(tp& n){tp x=0,f=1;char ch=getchar();while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}while(ch>='0'&&ch<='9'){x=(x<<1)+(x<<3)+(ch^48);ch=getchar();}n=x*f;}
template<typename tp> inline void print(tp x){if (x<0)putchar('-'),x=-x;if (x>9)print(x/10);putchar(x%10+'0');}
template<typename tp> inline tp qmi(tp a,tp b,tp p){tp res=1;while(b){if(b&1)res=1ll*res*a%p;b>>=1;a=1ll*a*a%p;}return res;}
pll exgcd(ll a,ll b){if(!b)return {1,0};pll tmp=exgcd(b,a%b);return {tmp.se,tmp.fi-(a/b)*tmp.se};}
template<typename tp> inline tp gcd(tp a,tp b){return !b?a:gcd(b,a%b);}
typedef class BigInteger:public vector<ll>{
    public: 
        using vector<ll>:: vector;
        void shrink(){while(size()>1u&&!back())pop_back();}
        friend BigInteger operator+(BigInteger a,BigInteger b){int n=max(a.size(),b.size())+1;a.resize(n,0);b.resize(n,0);rep(j,0,n-1)if((a[j]+=b[j])>=Base){a[j]-=Base;a[j+1]+=1;}a.shrink();return a;}
        friend BigInteger operator/(BigInteger a,int b){int n=a.size(),p=0;per(j,n-1,0){p=p*Base+a[j];a[j]=p/b;p%=b;}a.shrink();return a;}
        friend BigInteger operator*(BigInteger a,BigInteger b){int n=a.size(),m=b.size();BigInteger c(n+m,0);rep(i,0,n-1)for(int j=0,s=i;j<m;j++,s++){c[s]+=a[i]*b[j];c[s+1]+=c[s]/Base;c[s]%=Base;}for(int i=1;i<n+m;i++){c[i]+=c[i-1]/Base;c[i-1]%=Base;}while(c.size()>1u&&!c.back())c.pop_back();return c;}
        friend istream& operator>>(istream& is,BigInteger& a){string s;cin>>s;int n=s.size();per(j,n-1,0)a.pb(s[j]-'0');return is;}
        friend ostream& operator<<(ostream& os,BigInteger& a){int n=a.size();per(j,n-1,0)print(a[j]);return os;}
}BigInteger;

const int N=1e5+5;
int n,m,k,tot,fatw[N],now[N],ww[N];
int dep[N],top[N],dfn[N],fa[N],siz[N],son[N];
vector<pii>g[N];
struct Node{
    int sum,add,val;
}tr[N<<2];
void pushup(int id){
    tr[id].sum=tr[id<<1].sum+tr[id<<1|1].sum;
    tr[id].val=tr[id<<1].val+tr[id<<1|1].val;
}
void settag(int id,int tag){
    tr[id].sum+=tag*tr[id].val;
    tr[id].add+=tag;
}
void pushdown(int id){
    if(tr[id].add){
        settag(id<<1,tr[id].add);
        settag(id<<1|1,tr[id].add);
        tr[id].add=0;
    }
}
void dfs1(int x,int F){
    siz[x]=1;
    fa[x]=F;
    int maxid=-1;
    for(auto to:g[x]){
        if(to.fi==F)continue;
        ww[to.fi]=to.se;
        dep[to.fi]=dep[x]+to.se;
        dfs1(to.fi,x);
        siz[x]+=siz[to.fi];
        if(maxid==-1||siz[to.fi]>siz[maxid])maxid=to.fi;
    }
    son[x]=maxid;
}
void dfs2(int x,int tp){
    top[x]=tp;
    dfn[x]=++tot;
    fatw[tot]=ww[x];
    if(son[x]<1)return;
    dfs2(son[x],tp);
    for(auto to:g[x]){
        if(to.fi==fa[x]||to.fi==son[x])continue;
        dfs2(to.fi,to.fi);
    }
}
void build(int id,int l,int r){
    if(l==r){
        tr[id].sum=tr[id].add=0;
        tr[id].val=fatw[l];
        return;
    }
    int mid=(l+r>>1ll);
    build(id<<1,l,mid);
    build(id<<1|1,mid+1,r);
    pushup(id);
}
void modify(int id,int l,int r,int ql,int qr,int v){
    if(l==ql&&r==qr){
        settag(id,v);
        return;
    }
    int mid=(l+r>>1ll);pushdown(id);
    if(qr<=mid)modify(id<<1,l,mid,ql,qr,v);
    else if(ql>mid)modify(id<<1|1,mid+1,r,ql,qr,v);
    else{
        modify(id<<1,l,mid,ql,mid,v);
        modify(id<<1|1,mid+1,r,mid+1,qr,v);
    }
    pushup(id);
}
int query(int id,int l,int r,int ql,int qr){
    if(l==ql&&r==qr)return tr[id].sum;
    int mid=(l+r>>1ll);pushdown(id);
    if(qr<=mid)return query(id<<1,l,mid,ql,qr);
    else if(ql>mid)return query(id<<1|1,mid+1,r,ql,qr);
    else return query(id<<1,l,mid,ql,mid)+query(id<<1|1,mid+1,r,mid+1,qr);
}


signed main(){

    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);

    cin>>n>>k;
    rep(i,2,n){
        int a,b,c;cin>>a>>b>>c;
        g[a].pb({b,c});
        g[b].pb({a,c});
    }
    dfs1(1,-1); dfs2(1,1);build(1,1,n);
    now[1]=1;rep(i,2,k+1)cin>>now[i];
    int v1,v2;v1=v2=0;
    rep(i,1,k+1){
        int x=now[i];
        v1+=dep[x];
        while(x>0){
            v2+=query(1,1,n,dfn[top[x]],dfn[x]);
            modify(1,1,n,dfn[top[x]],dfn[x],1);
            x=fa[top[x]];
        }
        if(i>1)cout<<2*(i-1)*v1-4*v2<<'\n';
    }




    return 0;
}
```
