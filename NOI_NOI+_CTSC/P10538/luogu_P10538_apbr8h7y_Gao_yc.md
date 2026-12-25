经过省选后两个月没碰 OI，成功在 APIO 场上没看出 T2 决策单调性，爆肝 T3 怒砍 5 分，最终压线 Cu，警钟长鸣！

# Solution：

首先不难想到一种 dp：$f_i$ 表示上一次乘坐的列车是 $i$ 时的最小费用，根据时间排序后对每个星球分别转移。（其实就是在裸的 DAG 上的 dp）

考虑转移方程为：
$$ f_i=f_j+T_x\times s_{B_j+1,A_i-1}+C_i(Y_j=X_i=x)$$

其中 $s_{l,r}$ 表示用餐时间区间在 $[l,r]$ 之间的吃饭数，可以离散化后通过主席树单次 $\mathcal{O}(\log n)$ 查询。

发现这个式子是有决策单调性的，只要对于每个星球 $x$，维护一个队列，并记录队列中每个位置被下一个位置淘汰的时间即可，具体详见代码。
```cpp
#include<bits/stdc++.h>
#define ll long long
#define rep(i,a,b) for(int i=(a);i<=(b);++i)
#define mid ((l+r)>>1)
#define sz(x) (int)x.size()
using namespace std;
const int N=4e5+10;
const ll inf=0x3f3f3f3f3f3f3f3f;
int n,m,w,pr[N];
ll f[N];
vector<pair<int,int> > G[N];
struct nodee{int x,y,a,b,w;}e[N];
pair<int,int> ml[N];
struct node{
    int x,t;
}p[N];
int id[N];
bool cmp(int A,int B){return p[A].t<p[B].t||(p[A].t==p[B].t&&A>B);}
int nn,nt,tb[N];
vector<int> ps[N];
void findid(int &x){x=lower_bound(tb+1,tb+nt+1,x)-tb;}
int rt[N],cnt,t[N<<5],L[N<<5],R[N<<5];
int update(int pre,int l,int r,int k){
    int x=++cnt;t[x]=t[pre]+1;L[x]=L[pre];R[x]=R[pre];
    if(l==r) return x;
    if(k<=mid) L[x]=update(L[pre],l,mid,k);
    else R[x]=update(R[pre],mid+1,r,k);
    return x;
}
int query(int u,int v,int l,int r,int L,int R){
    if(L>R) return 0;
    if(L<=l&&r<=R) return t[v]-t[u];
    int ans=0;
    if(L<=mid) ans+=query(::L[u],::L[v],l,mid,L,R);
    if(mid<R) ans+=query(::R[u],::R[v],mid+1,r,L,R);
    return ans;
}
int queryk(int u,int v,int l,int r,ll k){
    if(l==r) return l;
    if(t[L[v]]-t[L[u]]>=k) return queryk(L[u],L[v],l,mid,k);
    else return queryk(R[u],R[v],mid+1,r,k-(t[L[v]]-t[L[u]]));
}
int querys(int l,int r,int L,int R){return query(rt[l-1],rt[r],1,nt,L,R);}
int calcti(int i,int j){
    int x=p[i].x;ll k=((f[j]-f[i])/pr[x])+(((f[j]-f[i])%pr[x])?1:0);
    return queryk(rt[p[i].t],rt[p[j].t-1],1,nt,k);
}
deque<pair<int,int> >q[100010];
int ti[N];
ll solve(int N,int M,int W,vector<int> T,vector<int> X,vector<int> Y,vector<int> A,vector<int> B,vector<int> C,vector<int> L,vector<int> R){
    n=N,m=M,w=W;
    rep(i,1,n) pr[i]=T[i-1];
    rep(i,1,m) e[i].x=X[i-1]+1,e[i].y=Y[i-1]+1,e[i].a=A[i-1],e[i].b=B[i-1],e[i].w=C[i-1];
    rep(i,1,w) ml[i]={L[i-1],R[i-1]};
    rep(i,1,m) tb[++nt]=e[i].a,tb[++nt]=e[i].b;
    rep(i,1,w) tb[++nt]=ml[i].first,tb[++nt]=ml[i].second;
    sort(tb+1,tb+nt+1);nt=unique(tb+1,tb+nt+1)-tb-1;
    rep(i,1,m) findid(e[i].a),findid(e[i].b);
    rep(i,1,w) findid(ml[i].first),findid(ml[i].second),ps[ml[i].first].push_back(ml[i].second);
    //上方为对时间进行离散化
    rep(i,1,nt){rt[i]=rt[i-1];for(int x:ps[i]) rt[i]=update(rt[i],1,nt,x);}
    memset(f,0x3f,sizeof(f));
    memset(ti,0x3f,sizeof(ti));
    p[0]={1,0};f[0]=0;q[1].emplace_back(0,N);
    rep(i,1,m) p[i]={e[i].x,e[i].a},p[i+m]={e[i].y,e[i].b};
    iota(id+1,id+2*m+1,1);sort(id+1,id+2*m+1,cmp);
    rep(i,1,m<<1){
        int nw=id[i],x=p[nw].x,t=p[nw].t;
        if(nw<=m){
            if(q[x].empty()) continue;
            while(sz(q[x])>1&&t>=ti[q[x].front().first]) q[x].pop_front();
            int ix=q[x].front().first;
            f[nw+m]=f[ix]+1ll*pr[x]*querys(p[ix].t+1,t-1,p[ix].t+1,t-1)+e[nw].w;
        }
        else{
            if(sz(q[x])>1){
                bool fl=0;
                do{
                    int ix=q[x].back().first,tl=q[x].back().second;
                    if(f[nw]<=f[ix]) q[x].pop_back();
                    else{
                        int nt=calcti(ix,nw);
                        if(nt<=tl) q[x].pop_back();
                        else q[x].emplace_back(nw,ti[ix]=nt),fl=1;
                    }
                }while((!fl)&&(!q[x].empty()));
                if(!fl) q[x].emplace_back(nw,N);
            }
            else if(sz(q[x])==1){
                int ix=q[x].front().first;
                if(f[nw]<=f[ix]) q[x].pop_front(),q[x].emplace_back(nw,N);
                else q[x].emplace_back(nw,ti[ix]=calcti(ix,nw));
            }
            else q[x].emplace_back(nw,N);
        }
    }
    if(q[n].empty()) return -1;
    ll ans=inf;
    for(auto it:q[n]){int x=it.first;ans=min(ans,f[x]+1ll*pr[n]*querys(p[x].t+1,nt,p[x].t+1,nt));}
    return ans>=inf?-1:ans;
}
```
