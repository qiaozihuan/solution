套路题。令 $f_i$ 代表考虑前 $i$ 个最少花多少钱，则能立刻买价值为 $v$ 的剑当且仅当 $x+pre_i-f_i\geq v$，其中 $pre$ 是 $r$ 的前缀和。记 $w(v)$ 是攻击力 $\geq v$ 的剑中的最小价值，则：

$$f_i=\min\limits_{i-k\leq j<i,x+pre_j-f_j\geq w(\max\limits_{j<k\leq i}h_j)}(f_j+w(\max\limits_{j<k\leq i}h_j))$$

说人话就是只需要关心当前新加的这一段中生命值最大的怪兽。容易想到在 $h$ 的笛卡尔树上分治转移。枚举右子树的所有点，线段树维护 dp 值已经确定的位置上的 $pre_j-f_j$，需要找出一段区间中 $pre_j-f_j\geq v$ 且 $f$ 最小的位置。由于 $f$ 不降，线段树二分找到第一个 $pre_j-f_j\geq v$ 的位置即可。

不过这样最坏复杂度还是 $O(n^2)$。考虑左子树大小更小的时候枚举左子树主动转移，这样根据启发式合并分析复杂度得到枚举量是 $O(n\log n)$。现在需要对一段区间的 dp 值 chkmin，同样线段树维护即可。总时间复杂度 $O(n\log^2 n)$。注意转移一个子树的时候要先把根转移好。

```cpp
#include<bits/stdc++.h>
#define int long long
#define fi first
#define se second
#define pii std::pair<int,int>
#define vint std::vector<int>
#define vpair std::vector<pii>
#define eb emplace_back
#define all(x) (x).begin(),(x).end()
#define SZ(x) (x).size()
#define debug(...) fprintf(stderr,##__VA_ARGS__)

template<typename T>
void read(T &x){
    x=0;
    int f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-') f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9') x=x*10+(int)(c-'0'),c=getchar();
    x*=f;
}

std::stack<char>st;
template<typename T>
void print(T x){
    if(x==0) putchar('0');
    if(x<0) putchar('-'),x=-x;
    while(st.size()) st.pop();
    while(x) st.push((char)('0'+x%10)),x/=10;
    while(st.size()) putchar(st.top()),st.pop();
}

template<typename T>
void printsp(T x){
    print(x),putchar(' ');
}

template<typename T>
void println(T x){
    print(x),putchar('\n');
}

template<typename T,typename I>
bool chkmin(T &a,I b){
    if(a>b) return a=b,1;
    return 0;
}

template<typename T,typename I>
bool chkmax(T &a,I b){
    if(a<b) return a=b,1;
    return 0;
}

template<typename T,typename I>
void addedge(std::vector<I>*vec,T u,T v){
    vec[u].push_back(v);
}

template<typename T,typename I,typename K>
void addedge(std::vector<K>*vec,T u,T v,I w){
    vec[u].push_back({v,w});
}

template<typename T,typename I>
void addd(std::vector<I>*vec,T u,T v){
    addedge(vec,u,v),addedge(vec,v,u);
}

template<typename T,typename I,typename K>
void addd(std::vector<K>*vec,T u,T v,I w){
    addedge(vec,u,v,w),addedge(vec,v,u,w);
}

bool Mbe;

const int inf=1e18,MOD1=998244353,MOD2=1e9+7;

const int maxn=5e5+10;

int n,m,k,x,h[maxn],r[maxn],ls[maxn],rs[maxn],stk[maxn],tp,sz[maxn],L[maxn],R[maxn],dp[maxn],
Mi[maxn],pre[maxn];

pii a[maxn];

int query(int lim){
    int l=1,r=m;
    while(l<=r){
        int mid=(l+r)>>1;
        if(a[mid].fi>=lim)l=mid+1;
        else r=mid-1;
    }
    return Mi[l-1];
}

struct SegmentTree{
    int l[maxn*2],r[maxn*2],ls[maxn*2],rs[maxn*2],tot,tag[maxn*2];
    void clear(){tot=0;}
    int build(int L,int R){
        int p=++tot;
        l[p]=L,r[p]=R;
        tag[p]=inf;
        if(L==R)return p;
        int mid=(L+R)>>1;
        ls[p]=build(L,mid),rs[p]=build(mid+1,R);
        return p;
    }
    void upd(int p,int L,int R,int x){
        if(L>R)return ;
        if(l[p]>=L&&r[p]<=R)return chkmin(tag[p],x),void();
        int mid=(l[p]+r[p])>>1;
        if(mid>=L)upd(ls[p],L,R,x);
        if(R>mid)upd(rs[p],L,R,x);
    }
    int query(int p,int pos){
        if(l[p]==r[p])return tag[p];
        int mid=(l[p]+r[p])>>1;
        if(mid>=pos)return std::min(tag[p],query(ls[p],pos));
        else return std::min(tag[p],query(rs[p],pos));
    }
}ds1;

struct SegmentTree_{
    int l[maxn*2],r[maxn*2],ls[maxn*2],rs[maxn*2],tot,mx[maxn*2];
    void clear(){tot=0;}
    void push_up(int p){
        mx[p]=std::max(mx[ls[p]],mx[rs[p]]);
    }
    int build(int L,int R){
        int p=++tot;
        l[p]=L,r[p]=R;
        if(L==R)return mx[p]=-inf,p;
        int mid=(l[p]+r[p])>>1;
        ls[p]=build(L,mid),rs[p]=build(mid+1,R);
        push_up(p);
        return p;
    }
    void upd(int p,int pos,int x){
        if(l[p]==r[p])return mx[p]=x,void();
        int mid=(l[p]+r[p])>>1;
        if(mid>=pos)upd(ls[p],pos,x);
        else upd(rs[p],pos,x);
        push_up(p);
    }
    int query(int p,int L,int R){
        if(L>R)return -inf;
        if(l[p]>=L&&r[p]<=R)return mx[p];
        int mid=(l[p]+r[p])>>1;
        int res=-inf;
        if(mid>=L)chkmax(res,query(ls[p],L,R));
        if(R>mid)chkmax(res,query(rs[p],L,R));
        return res;
    }
    int etp(int p,int L,int R,int x){
        if(mx[p]<x)return -1;
        if(l[p]==r[p])return l[p];
        if(l[p]>=L&&r[p]<=R){
            if(mx[ls[p]]>=x)return etp(ls[p],L,R,x);
            return etp(rs[p],L,R,x);
        }
        int mid=(l[p]+r[p])>>1,res;
        if(mid>=L){
            res=etp(ls[p],L,R,x);
            if(res!=-1)return res;
        }
        if(R>mid){
            res=etp(rs[p],L,R,x);
            return res;
        }
        return res;
    }
}ds2;

void pdfs(int p){
    if(!p)return ;
    pdfs(ls[p]),pdfs(rs[p]);
    sz[p]=sz[ls[p]]+sz[rs[p]]+1;
    L[p]=R[p]=p;
    if(ls[p])L[p]=L[ls[p]];
    if(rs[p])R[p]=R[rs[p]];
}

int getv(int l,int r,int x){
    int pos=ds2.etp(1,l,r,x);
    if(pos==-1)return inf;
    return dp[pos];
}

void dfs(int p){
    if(!p)return L[0]=inf,R[0]=-inf,void();
    dfs(ls[p]);
    chkmin(dp[p],ds1.query(1,p));
    int ql=std::max(p-k,L[p]-1),qr=p-1;
    if(ql<=qr)chkmin(dp[p],query(h[p])+getv(ql,qr,query(h[p])-x));
    ds2.upd(1,p,pre[p]-dp[p]);
    if(sz[ls[p]]<sz[rs[p]]){
        int u=query(h[p]);
        for(int i=L[p]-1;i<=p;i++){
            int ql=std::max(i+1,p+1),qr=std::min(i+k,R[p]);
            if(x+pre[i]-dp[i]>=u&&ql<=qr)ds1.upd(1,ql,qr,dp[i]+u);
        }
    }else{
        int u=query(h[p]);
        for(int i=p+1;i<=R[p];i++){
            int ql=std::max(i-k,L[p]-1),qr=std::min(i-1,p);
            if(ql<=qr)chkmin(dp[i],u+getv(ql,qr,u-x));
        }
    }
    dfs(rs[p]);
}

bool Men;

signed main(){
    debug("%.6lfMB\n",(&Mbe-&Men)/1048576.0);
    read(n),read(m),read(k),read(x);pre[0]=0;
    for(int i=1;i<=n;i++)read(h[i]),read(r[i]),pre[i]=pre[i-1]+r[i],dp[i]=inf;
    for(int i=1;i<=m;i++)read(a[i].fi),read(a[i].se);
    std::sort(a+1,a+m+1,[](pii a,pii b)->bool{
        if(a.fi==b.fi)return a.se<b.se;
        return a.fi>b.fi;
    });
    Mi[0]=inf;for(int i=1;i<=m;i++)Mi[i]=std::min(Mi[i-1],a[i].se);//,printf("%lld %lld\n",a[i].fi,a[i].se);
    h[0]=inf;
    for(int i=1;i<=n;i++){
        int las=0;
        while(h[stk[tp]]<h[i])las=stk[tp],tp--;
        rs[stk[tp]]=i,ls[i]=las;
        stk[++tp]=i;
    }
    int mx=-inf;
    for(int i=1;i<=std::min(n,k);i++){
        chkmax(mx,h[i]);int w=query(mx);
        if(x>=w)dp[i]=w;
    }
    ds1.clear(),ds1.build(1,n),ds2.clear(),ds2.build(1,n);
    pdfs(stk[1]);
    dfs(stk[1]);
    if(dp[n]<=(int)1e14)printf("Yes\n");
    else printf("No\n");
    debug("%.6lfms\n",1e3*clock()/CLOCKS_PER_SEC);
}
```
