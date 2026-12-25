来点猫猫虫火箭，所有线段树能维护的权值不多 $\log$ 的通用做法。

考虑 DP 一个 $f_{i,j}$ 表示 $j$ 步只能跳到 $i$ 以后的最小代价，转移权值就是被转移区间包含的传送设备的权值和。

这是经典的满足四边形不等式的权值，我们首先 wqs 二分掉第二维，显然剩下一维的 DP 也是有决策单调性的。

考虑简易版 LARSCH 算法，看上去我们要求 $n\log n$ 个权值，复杂度是三个 $\log$。但是实际上这个算法只是要求 $n$ 次一个区间的权值，而我们知道线段树搜索区间内的每个点复杂度是 $\mathcal O(len+\log n)$ 的。所以我们可以做到总时间复杂度 $\mathcal O(m\log n+n\log n\log V)$。常数有点大。

:::success[AC Code]
```cpp
constexpr int N = 1e5+5, M = N<<5;

int n,m,k;
vector<pair<int,ll>> vc[N];
ll sm[M];
int ls[M],rs[M],tot,rt[N];
void ins(int &u,int v,int L,int R,int x,ll y){
    u=++tot,sm[u]=sm[v]+y,ls[u]=ls[v],rs[u]=rs[v];
    if(L==R)return;
    int M=L+R>>1;
    if(x<=M)ins(ls[u],ls[v],L,M,x,y);
    else ins(rs[u],rs[v],M+1,R,x,y);
}
pair<ll,int> f[N];
int p[N];
ll C;
ll ck(int u,int L,int R,int l,int r,int t,ll o){
    if(L>=t)return o;
    if((r<L&&R<t)||R<l)return o+sm[u];
    if(L==R){
        o+=sm[u];
        pair<ll,int> pr(f[L].fir+o+C,f[L].sec+1);
        if(pr<f[t])f[t]=pr,p[t]=L;
        return o;
    }
    int M=L+R>>1;
    o=ck(rs[u],M+1,R,l,r,t,o);
    o=ck(ls[u],L,M,l,r,t,o);
    return o;
}
void dc(int l,int r){
    if(l+1==r)return;
    int mid=l+r>>1;
    ck(rt[mid-1],1,n,p[l],p[r],mid,0);dc(l,mid);
    ck(rt[r-1],1,n,l+1,mid,r,0);dc(mid,r);
}
void slv(){
    rep(i,1,n+1)f[i]={1e18,0},p[i]=0;
    f[1]={0,0};
    ck(rt[n],1,n,1,1,n+1,0),dc(1,n+1);
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);

    cin>>n>>m>>k,++k;
    rep(i,1,m){
        int s,t;ll c;cin>>s>>t>>c;
        vc[t].emplace_back(s,c);
    }
    rep(i,1,n){
        rt[i]=rt[i-1];
        for(auto [x,y]:vc[i])ins(rt[i],rt[i],1,n,x,y);
    }
    ll l=0,r=1e15;while(l<r){
        ll mid=l+r>>1;
        C=mid,slv();if(f[n+1].sec<=k)r=mid;else l=mid+1;
    }
    C=l,slv();cout<<f[n+1].fir-k*l<<'\n';
}
```
:::
