# Sol
数据范围很小，考虑暴力。

首先暴力枚举起始点破环成链，于是就转化为了序列上问题。

相当于在序列上选 $k$ 个点作为特殊点，求每个点与与之距离最近的在其左边的特殊点的距离之和最小值。这个显然可以 $O(n^2k)$ DP 求。显然左端点必须是特殊点。

考虑如何快速求出一段全走到左端点的值，不难发现为这一段内 $\sum r_i(i-l)$，$l$ 为左端点编号。

但这样是 $O(n^3k)$ 的，过不了。考虑斜率优化，没了。处理出 $r_ii$ 和 $r_i$ 的前缀和即可，上面的式子可以写作 $\sum r_ii-\sum r_il$。再转化为斜优式子的部分是简单的，就省略了。

这里采用李超树实现。

# Code
```cpp
const int N=2005,K=8;

int n,kk;
ll r[N];
ll s1[N],s2[N];
ll f[N][K];
ll ans=INF;
ll x[N],X;

struct line{
    ll k,b;
    ll y(ll z){return k*x[z]+b;}
}ls[N*2*K];
struct lsegment{
    int dat[N<<3];
    #define cmp(a,b,x) (ls[a].y(x)<ls[b].y(x))
    void insert(int lq,int rq,int id,int x=1,int l=1,int r=X){
        if(lq<=l&&r<=rq){
            if(!dat[x]){
                dat[x]=id;
                return;
            }
            int m=l+r>>1;
            if(cmp(id,dat[x],m))swap(dat[x],id);
            if(cmp(id,dat[x],l))insert(lq,rq,id,x<<1,l,m);
            if(cmp(id,dat[x],r))insert(lq,rq,id,x<<1|1,m+1,r);
            return;
        }
        int m=l+r>>1;
        if(lq<=m)insert(lq,rq,id,x<<1,l,m);
        if(m<rq)insert(lq,rq,id,x<<1|1,m+1,r);
    }
    int query(int k,int x=1,int l=1,int r=X){
        if(l==r)return dat[x];
        int m=l+r>>1,res=0;
        if(k<=m)res=query(k,x<<1,l,m);
        else res=query(k,x<<1|1,m+1,r);
        if(!res||dat[x]&&cmp(dat[x],res,k))res=dat[x];
        return res;
    }
    void clear(int x=1,int l=1,int r=X){
        dat[x]=0;
        if(l==r)return;
        int m=l+r>>1;
        clear(x<<1,l,m);clear(x<<1|1,m+1,r);
    }
}lseg[K];
int lcnt;

inline void Main(){
    cin>>n>>kk;
    rep(i,1,n)cin>>r[i],r[i+n]=r[i];
    rep(i,1,n<<1)s1[i]=s1[i-1]+r[i],s2[i]=s2[i-1]+r[i]*i,x[i]=s1[i];
    sort(x+1,x+1+n*2);X=unique(x+1,x+1+n*2)-x-1;
    rep(i,1,n<<1)s1[i]=lower_bound(x+1,x+1+X,s1[i])-x;
    rep(i,1,n){
        rep(j,i,i+n-1)rep(k,1,kk)f[j][k]=INF;
        lcnt=0;
        rep(i,1,kk)lseg[i].clear();
        f[i][1]=0;
        ls[++lcnt]={-(i+1),f[i][1]-s2[i]+x[s1[i]]*(i+1)};
        lseg[1].insert(1,X,lcnt);
        repl(j,i+1,i+n){
            per(k,min(j-i+1,kk),2){
                f[j][k]=ls[lseg[k-1].query(s1[j])].y(s1[j])+s2[j];
                ls[++lcnt]={-(j+1),f[j][k]-s2[j]+x[s1[j]]*(j+1)};
                lseg[k].insert(1,X,lcnt);
            }
            f[j][1]=s2[j]-s2[i-1]-(x[s1[j]]-x[s1[i-1]])*i;
            ls[++lcnt]={-(j+1),f[j][1]-s2[j]+x[s1[j]]*(j+1)};
            lseg[1].insert(1,X,lcnt);
        }
        chmin(ans,f[i+n-1][kk]);
    }
    put(ans);
}
```
