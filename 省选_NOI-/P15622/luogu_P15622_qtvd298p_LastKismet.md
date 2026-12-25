考虑跑四遍，分别求每个权值的答案。考虑描述一个序列取这个权值为绝对众数，要求他的出现次数比剩下三个都多，我们前缀和一下做差分求点数，考虑 $f_c(r)-f_c(l)>f_d(r)-f_d(l)\iff f_c(r)-f_d(r)>f_c(l)-f_d(l)$，那么我们对每个点维护三种差分，合法左端点就是一个三维偏序，但事实上还有下标一维的偏序，然而你发现实际上你反正求的是最小左端点，下标更大更劣无需在意。

然后一个细节是这里是严格小于号，CDQ 过程中只保证了第一维度右侧大于等于左侧，取等的情况需要特殊处理，我们开两棵线段树（树状数组）把等于的元素隔离出来即可。

```cpp
const int N=1e5+5,M=N<<1;

int n;
int a[N],ans[4],s[4][N];
struct node{int v[3];int id;}ns[N];

struct BIT{
    int dat[M];
    il void modify(int x,int v){for(;x<M;x+=x&-x)chmin(dat[x],v);}
    il void clear(int x){for(;x<M;x+=x&-x)dat[x]=inf;}
    il int query(int x){int v=inf;for(;x;x-=x&-x)chmin(v,dat[x]);return v;}
}b0,b1;

int V;
void solve(int l,int r){
    if(l==r)return;
    int m=l+r>>1;
    sort(ns+l,ns+r+1,[&](node a,node b){rep(i,0,2)if(a.v[i]!=b.v[i])return a.v[i]<b.v[i];return a.id<b.id;});
    int tv=ns[m+1].v[0];
    solve(l,m),solve(m+1,r);
    sort(ns+l,ns+m+1,[&](node a,node b){return a.v[1]<b.v[1];});
    sort(ns+m+1,ns+r+1,[&](node a,node b){return a.v[1]<b.v[1];});
    int it,jt;for(it=l,jt=m+1;jt<=r;++jt){
        while(it<=m&&ns[it].v[1]<ns[jt].v[1]){
            if(ns[it].v[0]<tv)b0.modify(ns[it].v[2]+N+1,ns[it].id);
            else b1.modify(ns[it].v[2]+N+1,ns[it].id);
            ++it;
        }
        chmax(ans[V],ns[jt].id-b0.query(ns[jt].v[2]+N));
        if(ns[jt].v[0]>tv)chmax(ans[V],ns[jt].id-b1.query(ns[jt].v[2]+N));
    }
    while(--it>=l)
        if(ns[it].v[0]<tv)b0.clear(ns[it].v[2]+N+1);
        else b1.clear(ns[it].v[2]+N+1);
}

void work(int v){
    V=v;
    rep(i,0,n){int j=0;rep(k,0,3)if(k!=v)ns[i].v[j++]=s[v][i]-s[k][i];ns[i].id=i;}
    solve(0,n);
}

void INIT(){}
void MAIN(){
	read(n);
    MSET(b0.dat,0x3f),MSET(b1.dat,0x3f);
    rep(i,1,n)read(a[i]);
    rep(v,0,3)rep(i,1,n)s[v][i]=s[v][i-1]+(a[i]==v);
    rep(v,0,3)work(v);
    rep(v,0,3)put(ans[v],0);
}
```
