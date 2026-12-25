# Sol
可以视作二分图匹配，二者连边当且仅当后者值大于前者，然后边权为 $[A_i\ne C_j]$。

先同时排序，这样每个点连边的对象就是一整个前缀。同时前缀长度是单增的。应该是保证了有解。

我们只关心同色匹配的数量。考虑贪心呢，每个点去尝试匹配尽可能靠后的同色点，假如匹配完仍存在完美匹配，就直接匹配。找最后的是因为这样更容易存在完美匹配，如果此时不能那么匹配之前的显然也不能。

不同点需求之间会互相影响么？如果当前点本不能同色匹配，那么要想使得当前点同色匹配，假如可能就得牺牲一对同色匹配，也不存在一换多的情况。因此这么贪心没有问题。

那么只需要快速判断连完是否仍存在完美匹配即可，由于每个点能连的都是一个前缀，那么只需要保证每个点前缀里空余点不少于自己的编号即可，非空余点为被编号大于自己的点匹配上的点数。充要性显然。

所以直接线段树乱搞一下即可。
# Code
```cpp
const int N=2e5+5;

int n;
pii a[N],b[N];
int ra[N],lb[N];
vec<int> pl[N];

int dat[N<<2],laz[N<<2];
void build(int x=1,int l=1,int r=n){
    if(l==r)return dat[x]=ra[l]-l,void();
    int m=l+r>>1;
    build(x<<1,l,m),build(x<<1|1,m+1,r);
    dat[x]=min(dat[x<<1],dat[x<<1|1]);
}
inline void push(int x){
    dat[x<<1]+=laz[x],dat[x<<1|1]+=laz[x];
    laz[x<<1]+=laz[x],laz[x<<1|1]+=laz[x];
    laz[x]=0;
}
void modify(int lq,int rq,int v,int x=1,int l=1,int r=n){
    if(lq<=l&&r<=rq)return dat[x]+=v,laz[x]+=v,void();
    int m=l+r>>1;push(x);
    if(lq<=m)modify(lq,rq,v,x<<1,l,m);
    if(m<rq)modify(lq,rq,v,x<<1|1,m+1,r);
    dat[x]=min(dat[x<<1],dat[x<<1|1]);
}
int query(int lq,int rq,int x=1,int l=1,int r=n){
    if(lq<=l&&r<=rq)return dat[x];
    int m=l+r>>1,res=inf;push(x);
    if(lq<=m)chmin(res,query(lq,rq,x<<1,l,m));
    if(m<rq)chmin(res,query(lq,rq,x<<1|1,m+1,r));
    return res;
}

inline void Main(){
	cin>>n;
    rep(i,1,n)cin>>a[i].sec>>a[i].fir;
    rep(i,1,n)cin>>b[i].sec>>b[i].fir;
    sort(a+1,a+1+n),sort(b+1,b+1+n);
    for(int i=1,j=1;i<=n;++i){
        while(j<=n&&a[j].fir<=b[i].fir)++j;
        ra[i]=j-1;
    }
    for(int i=1,j=1;i<=n;++i){
        while(i<=n&&a[i].fir>b[j].fir)++j;
        lb[i]=j;
    }
    build();
    int c=0;
    for(int i=1,j=0;i<=n;++i){
        while(j<ra[i])++j,pl[a[j].sec].pub(j);
        if(pl[b[i].sec].size()){
            int t=pl[b[i].sec].back();
            if(lb[t]==i)++c,pl[b[i].sec].pob();
            else if(query(lb[t],i-1))++c,modify(lb[t],i-1,-1),pl[b[i].sec].pob();
        }
    }
    put(n-c);
}
```
