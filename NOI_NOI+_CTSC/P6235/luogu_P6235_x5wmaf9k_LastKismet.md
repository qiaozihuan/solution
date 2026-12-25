黑白染色后黑白是独立的。只考虑一种颜色。

你发现可以描述为，如果一个第一类对角线不选，其对应的所有第二类对角线都要选。一个关键性质是，其对应的是一个连续区间。

故而我们可以直接转化成序列线段问题，选一些点，一个区间产生贡献仅当其内所有点都被选，最大化区间贡献和减点权和。容易写一个平凡的 DP 然后扫描线优化即可。

```cpp
const int N=4e5+5;

int n,m;
ll a[N],b[N];
int l[N],r[N];
int pd[2];
struct node{int l,r;ll v;};

ll val[N],cnt;
ll dat[N<<2],laz[N<<2];
void build(int x=1,int l=1,int r=cnt){
    laz[x]=dat[x]=0;
    if(l==r)return dat[x]=val[l-1],void();
    int m=l+r>>1;build(x<<1,l,m),build(x<<1|1,m+1,r);
    dat[x]=max(dat[x<<1],dat[x<<1|1]);
}
il void push(int x){
    dat[x<<1]+=laz[x],laz[x<<1]+=laz[x];
    dat[x<<1|1]+=laz[x],laz[x<<1|1]+=laz[x];
    laz[x]=0;
}
void modify(int lq,int rq,ll v,int x=1,int l=1,int r=cnt){
    if(lq<=l&&r<=rq)return dat[x]+=v,laz[x]+=v,void();
    int m=l+r>>1;push(x);
    if(lq<=m)modify(lq,rq,v,x<<1,l,m);
    if(m<rq)modify(lq,rq,v,x<<1|1,m+1,r);
    dat[x]=max(dat[x<<1],dat[x<<1|1]);
}
ll query(int lq,int rq,int x=1,int l=1,int r=cnt){
    if(lq<=l&&r<=rq)return dat[x];
    int m=l+r>>1;push(x);ll res=-INF;
    if(lq<=m)chmax(res,query(lq,rq,x<<1,l,m));
    if(m<rq)chmax(res,query(lq,rq,x<<1|1,m+1,r));
    return res;
}

ll f[N];
ll solve(int red){
    vec<node> v;ll res=0;
    rep(i,1,n+m-1)if(i&1^red^1)v.pub(node{l[i],r[i],a[i]}),res+=a[i];
    cnt=0;rep(i,1,n+m-1)if(i&1^pd[red]^1)val[++cnt]=b[i];
    if(!cnt)return res;
    rep(i,2,cnt)val[i]+=val[i-1];
    build();
    sort(v.begin(),v.end(),[&](node a,node b){return a.r<b.r;});int it=0;
    rep(i,1,cnt){
        f[i]=f[i-1];
        while(it<v.size()&&v[it].r==i)modify(1,v[it].l,v[it].v),++it;
        chmax(f[i],query(1,i)-val[i]);
        if(i<cnt)modify(i+1,i+1,f[i]);
    }
    return res-f[cnt];
}

void INIT(){}
void MAIN(){
	read(n,m);
    rep(i,1,n+m-1)read(a[i]);
    rep(i,1,n+m-1)read(b[i]);
    int lx=1,ly=m,rx=1,ry=m;
    rep(i,1,n+m-1){
        l[i]=lx+ly-1;
        r[i]=rx+ry-1;
        ly>1?--ly:++lx;
        rx<n?++rx:--ry;
    }
    pd[1]=l[1]&1,pd[0]=pd[1]^1;
    rep(i,1,n+m-1)l[i]=l[i]+1>>1,r[i]=r[i]+1>>1;
    put(solve(0)+solve(1));
}
```
