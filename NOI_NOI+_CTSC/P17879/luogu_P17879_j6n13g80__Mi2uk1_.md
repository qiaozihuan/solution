首先，不考虑 $b$ 序列，我们把不合法的条件重写成存在一个位置被所有极长不下降子序列经过。由此，这个位置一定是一个非严格的前缀最大值和后缀最小值，等价于这个位置不存在关联的逆序对。

接下来考虑序列 $b$。策略是先选择尽量多不满足上文条件（合法）且 $b_i>0$ 的位置 $i$，再用一些 $b_i\leq 0$ 的位置和满足条件（不合法）的 $b_i>0$ 位置组成逆序对。发现剩下 $b_i>0$ 的位置中 $a$ 是单调不降的，于是任意一个 $b_i\leq 0$ 的位置对应能匹配成逆序对的位置是一个区间。

现在问题变成了给你一个序列，有若干个带权区间，求一种选区间的方案使选择区间的权值和加上区间并集元素和最大。用 dp 解决这个问题，设 $dp_i$ 表示考虑了序列的前 $i$ 个数，考虑所有以 $i$ 为结尾的区间 $[l,i]$，设其权值为 $val$，有转移：
$$
dp_i=\max(dp_{i-1},s_i+val+\max_{l-1\leq j \leq i-1}dp_j-s_j)
$$
其中 $s$ 为前缀和，线段树优化这个 dp 即可。总复杂度 $O(n\log n)$。

```
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define i28 __int128
#define ull unsigned long long
#define pii pair<int,int>
#define pll pair<long long,long long>
#define fir first
#define INF (1e18)
#define sec second
#define pb push_back
#define eb emplace_back

const int N=1e6+9,M=1e6+9;
const int base=251,MOD=998244353;
const double eps=1e-9;
inline void chkmax(int &x,int y){x=x<y?y:x;}
inline void chkmin(int &x,int y){x=x<y?x:y;}
inline void chkmax(ll &x,ll y){x=x<y?y:x;}
inline void chkmin(ll &x,ll y){x=x<y?x:y;}
inline int lowbit(int x){return x&(-x);}
int qpow(int a,int b,int p){
    int ret=1;
    while(b){
        if(b&1) ret=1ll*ret*a%p;
        a=1ll*a*a%p;
        b>>=1;
    }
    return ret;
}

#define int long long
int n,m,a[N],b[N],dp[N],ans=0;
int A[N],B[N],S[N];
bool in[N];
vector<pll > T[N];
struct SegTree{
    int mx[N<<2];
    void push_up(int u){mx[u]=max(mx[u<<1],mx[u<<1|1]);}
    void build(int u,int l,int r){
        if(l==r) return mx[u]=-INF,void();
        int mid=l+r>>1;
        build(u<<1,l,mid); build(u<<1|1,mid+1,r);
        push_up(u);
    }
    void modify(int u,int l,int r,int x,int d){
        if(l==r) return mx[u]=d,void();
        int mid=l+r>>1;
        if(x<=mid) modify(u<<1,l,mid,x,d);
        if(x>mid) modify(u<<1|1,mid+1,r,x,d);
        push_up(u);
    }
    int query(int u,int l,int r,int L,int R){
        if(L<=l && r<=R) return mx[u];
        int mid=l+r>>1,ret=-INF;
        if(L<=mid) chkmax(ret,query(u<<1,l,mid,L,R));
        if(R>mid) chkmax(ret,query(u<<1|1,mid+1,r,L,R));
        return ret;
    }
} seg;
void init(){
    int mx=-INF,mi=INF;
    for(int i=1;i<=n;++i) if(b[i]>0){
        if(mx>a[i]) in[i]=1;
        chkmax(mx,a[i]);
    }
    for(int i=n;i>=1;--i) if(b[i]>0){
        if(mi<a[i]) in[i]=1;
        chkmin(mi,a[i]);
    }
    for(int i=1;i<=n;++i) if(b[i]>0 && in[i]) ans+=b[i];
    for(int i=1;i<=n;++i)
        if(b[i]>0 && !in[i]){
            ++m; A[m]=i,B[m]=a[i],S[m]=b[i];
        }
    for(int i=1;i<=m;++i) S[i]+=S[i-1];
    for(int i=1;i<=n;++i) if(b[i]<=0){
        int pos=lower_bound(A+1,A+m+1,i)-A;
        if(pos<=m && B[pos]<a[i]){
            int R=lower_bound(B+pos,B+m+1,a[i])-B-1;
            T[R].pb({pos,b[i]});
        }else if(pos>1 && B[pos-1]>a[i]){
            int L=upper_bound(B+1,B+pos,a[i])-B;
            T[pos-1].pb({L,b[i]});
        }
    }
}
void Mian(int TestCase){
    cin>>n;
    for(int i=1;i<=n;++i) cin>>a[i];
    for(int i=1;i<=n;++i) cin>>b[i];
    init(); seg.build(1,0,n); seg.modify(1,0,n,0,0);
    dp[0]=0; for(int i=1;i<=m;++i){
        dp[i]=dp[i-1];
        for(auto tt:T[i]){
            int pos=tt.fir,val=tt.sec;
            chkmax(dp[i],seg.query(1,0,n,pos-1,i-1)+S[i]+val);
        } seg.modify(1,0,n,i,dp[i]-S[i]);
    } cout<<ans+dp[m]<<'\n';
}
void Mianclr(){ m=ans=0;
    for(int i=1;i<=n;++i) in[i]=0;
    for(int i=1;i<=n;++i) T[i].clear();
}
signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);

	//freopen("sequence.in","r",stdin);
    //freopen("sequence.out","w",stdout);

    int c=0,T=1; cin>>c>>T;
    while(T--){
		Mian(c);
		Mianclr();
	}
}


```
