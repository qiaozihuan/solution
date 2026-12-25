目前题解区唯一在线做法。

考虑这个题本质上是对连通块有很多限制，考虑用 Kruskal 重构树来刻画。考虑将一条边删除的时间作为它的边权。这样跑最大生成树建出来的重构树上的一个虚点的子数内的点就是一个时间可以到达的连通块。跑出来重构树上面的 dfn 序，每次单点修改一个点的权值，就建一个新的主席树版本，修改它的 dfn 位置上的值。

到现在我们就可以在线回答一个点 $u$ 在 $t$ 时刻所在的连通块的权值和了。具体地，每次向上倍增的跳，直到一个点 $x$ 满足点 $x$ 所代表的重构树的边权 $>t$ 为止，此时 $x$ 的 $u$ 所在子树的根的 dfn 区间就是我们需要的值。每次询问的时候二分最早的时刻，然后直接用上面说的办法检验即可。时间复杂度 $O(s\log d\log n)$。

卡常：
1. 二分检验的时候先判断两个点是否在同一个连通块里，如果在就只需要调用一次主席树查询。
2. 注意倍增数组要把节点编号开在前面，因为跳的时候希望数组尽可能连续。
3. 剩下的都比较平凡，都是一些常规的剪枝或者技巧。
```cpp
#include<bits/stdc++.h>
#ifndef __linux__
#define gc getchar
#define pc putchar
#else
#define gc getchar_unlocked
#define pc putchar_unlocked
#endif
#define ll long long
#define i128 __int128
#define ull unsigned long long
#define ui unsigned int
#define pii pair<int,int>
#define pll pair<ll,ll>
#define pull pair<ull,ull>
#define db double
#define ld long double
#define fi first
#define se second
#define vi vector<int>
#define rep(i,a,b) for(int i=a;i<=b;++i)
#define per(i,a,b) for(int i=a;i>=b;--i)
#define debug(x) cerr<<#x<<'='<<x<<'\n'
using namespace std;
namespace IO{
    template<typename T>
    inline void read(T &x){
        x=0;bool f=1;
        char c=gc();
        while(c<'0'||c>'9'){if(c=='-')f=0;c=gc();}
        while(c>='0'&&c<='9') x=(x<<1)+(x<<3)+(c^48),c=gc();
        x=f?x:-x;
    }
    template<typename T>
    void write(T x){
        if(x<0) pc('-'),x=-x;
        if(x>9) write(x/10);
        pc(x%10+'0');
    }
    inline void read(char &x){while(isspace(x=gc()));}
    inline void read(string &x){
        x.clear();
        char c=gc();
        while(isspace(c)&&c!=EOF) c=gc();
        while(!isspace(c)&&c!=EOF) x.push_back(c),c=gc();
    }
    inline void write(char x){pc(x);}
    inline void write(string x){for(auto c:x) pc(c);}
};using namespace IO;
const int N=2e5+5;
int n,m,d,s;
int a[N<<1];
struct edge{
    int u,v,w;
    friend bool operator<(const edge& a,const edge& b){
        return a.w>b.w;
    }
}e[N];
unordered_map<ull,int>mp;
inline ull pairhash(pii p){return 1ull*p.fi*N+p.se;}
pii op[N];
struct KK_Tree{
    int fa[N<<1],sz[N<<1],val[N<<1],tot,ls[N<<1],rs[N<<1],l[N<<1],r[N<<1],id[N<<1],t,f[N<<1][19]; // change: f 两维互换了
    ll sum[N<<1],s[N<<1];
    inline int find(int x){return fa[x]==x?x:fa[x]=find(fa[x]);}
    inline void merge(int x,int y){if(sz[x]>sz[y])x^=y^=x^=y;fa[x]=y,sz[y]+=sz[x];}
    void dfs(int u){
        l[u]=++t,id[t]=u;
        rep(j,1,18) f[u][j]=f[f[u][j-1]][j-1];
        if(u>n) dfs(ls[u]),dfs(rs[u]);
        r[u]=t;
    }
    inline void build(){
        tot=n;rep(i,1,n) val[i]=d+1;
        rep(i,1,2*n-1) fa[i]=i,sz[i]=1;
        sort(e+1,e+m+1);
        rep(i,1,m){
            auto[u,v,w]=e[i];
            u=find(u),v=find(v);
            if(u==v) continue;
            val[++tot]=w;
            ls[tot]=u,rs[tot]=v,f[u][0]=f[v][0]=tot;
            fa[u]=fa[v]=tot;
            if(tot==2*n-1) break;
        }
        rep(i,1,tot) if(!f[i][0]) dfs(i);
        rep(i,1,tot) sum[i]=sum[i-1]+a[id[i]];
        rep(i,1,tot) s[i]=sum[r[i]]-sum[l[i]-1];
    }
    inline int get(int x,int t){
        per(i,18,0) if(f[x][i]&&val[f[x][i]]>t) x=f[x][i];
        return x;
    }
}kt;
int rt[N];
struct PST{
    int tot;
    struct node{
        int ls,rs;ll s;
    }t[N<<5];
    void upd(int &i,int j,int il,int ir,int x,int k){
        i=++tot,t[i]=t[j],t[i].s+=k;
        if(il==ir) return;
        int mid=(il+ir)>>1;
        if(x<=mid) upd(t[i].ls,t[j].ls,il,mid,x,k);
        else upd(t[i].rs,t[j].rs,mid+1,ir,x,k);
    }
    ll ask(int i,int il,int ir,int x){
        if(!i||x<il) return 0;
        ll ans=0;
        while(i&&il<=x){
            if(ir<=x){ans+=t[i].s;break;}
            int mid=(il+ir)>>1;
            if(x<=mid) i=t[i].ls,ir=mid;
            else{
                if(t[i].ls) ans+=t[t[i].ls].s;
                i=t[i].rs,il=mid+1;
            }
        }
        return ans;
    }
    ll ask(int i,int l,int r){
        return ask(i,1,2*n-1,r)-ask(i,1,2*n-1,l-1);
    }
}tr;
inline bool check(int mid,int x,int y,int z){
    x=kt.get(x,mid),y=kt.get(y,mid);
    if(x==y) return 2*(kt.s[x]-tr.ask(rt[mid],kt.l[x],kt.r[x]))>=z;
    ll cx=kt.s[x]-tr.ask(rt[mid],kt.l[x],kt.r[x]);
    ll cy=kt.s[y]-tr.ask(rt[mid],kt.l[y],kt.r[y]);
    return cx+cy>=z;
}
signed main(){
    read(n),read(m),read(d),read(s);
    rep(i,1,n) read(a[i]);
    rep(i,1,m){
        int u,v;
        read(u),read(v);
        if(u>v) u^=v^=u^=v;
        e[i]={u,v,d+1};
        mp[pairhash({u,v})]=i;
    }
    rep(i,1,d){
        int o,x,y;
        read(o),read(x),read(y);
        if(o==1){
            if(x>y) swap(x,y);
            int id=mp[pairhash({x,y})];
            e[id].w=i;
            op[i]={i,0};
        }else{
            op[i]={x,y};
        }
    }
    kt.build();
    rep(i,1,d){
        auto[x,y]=op[i];
        if(y) tr.upd(rt[i],rt[i-1],1,2*n-1,kt.l[x],y);
        else rt[i]=rt[i-1];
    }
    // cerr<<1.0*clock()/CLOCKS_PER_SEC<<'\n';
    while(s--){
        int x,y,z;
        read(x),read(y),read(z);
        int l=0,r=d,ans=-1;
        while(l<=r){
            int mid=(l+r)>>1;
            if(check(mid,x,y,z)) l=mid+1,ans=mid;
            else r=mid-1;
        }
        write(ans),pc('\n');
    }
    // cerr<<1.0*clock()/CLOCKS_PER_SEC<<'\n';
    return 0;
}
```
请注意，这个做法非常难写，而且写完了有过不了的风险。如果你想通过这道题请参考~~本人的另外一篇题解~~其余几篇整体二分题解。
