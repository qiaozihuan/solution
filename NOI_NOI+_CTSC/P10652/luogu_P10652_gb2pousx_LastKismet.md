# Sol
最短路部分就省略了。

考虑第二个怎么求，首先我们先建出最短路图，判断每条边是否在最短路内即可，若 $dis_v=dis_u+edgeval$ 则在最短路图中。

对于每条铁路线，他必然被分成了几段连续的在最短路图之中的段，这很显然。那么就可以考虑对每一段内分别动态规划，易得 $f_j=\max_{i<j}f_i+(\sum_{k=i}^{j-1}t_k)^2$，后面那一坨显然可以前缀和优化。

不难想到斜率优化，对新的每一段分别斜优即可。可以按 $dis$ 升序处理每个点。

这里采用李超树实现。

# Code
```cpp
const int N=1e6+5,S=2e6+5;

int n,m,sm,mm;
int l[N],r[N];
ll dis[N];
int hd[N],to[N],ne[N];ll ed[N];
int ecnt;
inline void adde(int a,int b,ll c){
    ++ecnt;
    to[ecnt]=b;
    ne[ecnt]=hd[a];
    ed[ecnt]=c;
    hd[a]=ecnt;
}
int k[N];
int v[S];ll t[S];
int lm[S],rm[S];
ll sum[S];

lrheap<pli> pq;
inline void dij(){
    rep(i,1,n)dis[i]=INF;
    dis[1]=0;pq.push({dis[1],1});
    while(pq.size()){
        auto tp=pq.top();pq.pop();
        if(tp.fir>dis[tp.sec])continue;
        int x=tp.sec;
        for(int e=hd[x];e;e=ne[e])if(dis[to[e]]>dis[x]+ed[e]){
            dis[to[e]]=dis[x]+ed[e];
            pq.push({dis[to[e]],to[e]});
        }
    }
}

int lcnt;
struct line{
    ll k,b;
    ll y(ll x){return k*sum[x]+b;}
}ls[S];
struct lsegment{
    int dat[S<<2];
    #define cmp(a,b,x) (ls[a].y(x)>ls[b].y(x))
    void insert(int lq,int rq,int id,int x=1,int l=1,int r=sm){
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
    int query(int k,int x=1,int l=1,int r=sm){
        if(l==r)return dat[x];
        int m=l+r>>1,res=0;
        if(k<=m)res=query(k,x<<1,l,m);
        else res=query(k,x<<1|1,m+1,r);
        if(!res||dat[x]&&cmp(dat[x],res,k))res=dat[x];
        return res;
    }
}lseg;

vec<pii> vc[N];
int rk[N];
ll dat[N];

int kkk;

inline void Main(){
    cin>>n>>m;
    rep(i,1,m){
        cin>>k[i];
        l[i]=sm+1;r[i]=(sm+=k[i]+1);
        repl(j,l[i],r[i])cin>>v[j]>>t[j];
        cin>>v[r[i]];
        repl(j,l[i],r[i])adde(v[j],v[j+1],t[j]),++kkk;
    }
    dij();
    cout<<dis[n]<<" ";
    rep(i,1,m){
        int lst=l[i];
        repl(j,l[i],r[i]){
            if(dis[v[j+1]]!=dis[v[j]]+t[j]){
                if(lst!=j){
                    ++mm;
                    lm[mm]=lst,rm[mm]=j;
                    rep(i,lm[mm],rm[mm])vc[v[i]].pub({mm,i});
                }
                lst=j+1;
            }
        }
        if(lst!=r[i]){
            ++mm;
            lm[mm]=lst,rm[mm]=r[i];
            rep(i,lm[mm],rm[mm])vc[v[i]].pub({mm,i});
        }
    }
    rep(i,1,sm)sum[i]=sum[i-1]+t[i-1];
    rep(i,1,n)rk[i]=i;
    sort(rk+1,rk+1+n,[&](int a,int b){return dis[a]<dis[b];});
    rep(i,1,n){
        int x=rk[i];
        for(auto i:vc[x]){
            int q=i.fir,j=i.sec;
            if(lm[q]<j)chmax(dat[x],ls[lseg.query(j)].y(j)+sum[j]*sum[j]);
        }
        for(auto i:vc[x]){
            int q=i.fir,j=i.sec;
            if(j<rm[q])ls[++lcnt]={-2*sum[j],dat[x]+sum[j]*sum[j]},lseg.insert(j+1,rm[q],lcnt);
        }
    }
    put(dat[n]);
}
```
