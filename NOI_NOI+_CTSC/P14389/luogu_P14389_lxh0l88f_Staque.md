咋没脑子。

显然每一个起始点的可达集合是一个区间，我们需要求出所有区间，考虑扫描序列，使用之前的连通性刻画。

扫描到 $i$，之前已经有了 $1$ 到 $i-1$ 的连通性，我们考虑求出其现在最大可达的右端点，然后考虑能不能和前面相邻的连通区间合并，如果 $i-1$ 到 $i$ 的钥匙可以在 $[i,R]$ 找到，那么可以合并，这个不难通过预处理 $nxt$ 判断，因此只需要 $O(n)$ 次判断及合并即可。

最后需要解决的问题是求刚刚说的最大可达右端点，我们考虑对每一个边求其之前最近的一个钥匙在哪，设起点为 $x$，左端点为 $l$，则 $x$ 可以到 $y$ 可以通过 $\min_{i=x+1}^y lst_i$ 与 $l$ 的关系判定，这个具有单调性，容易二分套一个数据结构解决。

```cpp
#include<bits/stdc++.h>
bool Med;
#define rep(i,j,k) for(int i=(j);(i)<=(k);(i)++)
#define per(i,j,k) for(int i=(j);(i)>=(k);(i)--)
#define debug(...) fprintf(stderr,##__VA_ARGS__)
#define mcl(x,y) memset((x),(y),sizeof (x))
#define pb push_back
#define i64 long long
#define u64 unsigned long long
#define inf 0x3f3f3f3f
#define inf64 0x3f3f3f3f3f3f3f3fll
namespace Staque{
    int mod=998244353;
    template<typename T,typename U>inline void add(T &x,const U &y){x=(x+y)%mod;}
    template<typename T,typename U>inline void sub(T &x,const U &y){x=(x-y+mod)%mod;}
    template<typename T,typename U>inline void mul(T &x,const U &y){x=1ll*x*y%mod;}
    template<typename T,typename U>inline bool gmax(T &x,const U &y){return x<y?(x=y,1):0;}
    template<typename T,typename U>inline bool gmin(T &x,const U &y){return x>y?(x=y,1):0;}
    void Freopen(){freopen("x.in","r",stdin),freopen("x.out","w",stdout);}
}
using namespace Staque;
const int N=500005;
int n,q,c[N],LC[N],RC[N],st[N][19],lg[N],nxt[N];
std::vector<int> P[N];
std::map<int,int> mp;
inline int qry(int l,int r){
    int k=lg[r-l+1];
    return std::min(st[l][k],st[r-(1<<k)+1][k]);
}
int fa[N];
int find(int x){
    return x==fa[x]?x:fa[x]=find(fa[x]);
}
void merge(int x,int y){
    x=find(x),y=find(y);
    if(x<y)std::swap(x,y);
    fa[x]=y;
}
int getR(int l,int x){
    int L=x+1,R=n,res=x;
    while(L<=R){
        int mid=L+R>>1;
        if(qry(x+1,mid)>=l)L=mid+1,res=mid;
        else R=mid-1;
    }
    return res;
}
void Init(){}
void testCase(){
    std::cin>>n;
    rep(i,1,n-1)std::cin>>c[i];
    rep(i,1,n){
        int len;std::cin>>len;
        P[i].resize(len);
        rep(j,0,len-1)std::cin>>P[i][j];
    }
    rep(i,1,n){
        st[i][0]=mp[c[i-1]];
        for(auto v:P[i])mp[v]=i;
    }
    mp.clear();
    per(i,n,1){
        nxt[i]=mp[c[i]];
        if(!nxt[i])nxt[i]=n+1;
        for(auto v:P[i])mp[v]=i;
    }
    rep(i,2,N-1)lg[i]=lg[i>>1]+1;
    rep(j,1,18)rep(i,1,n-(1<<j)+1){
        st[i][j]=std::min(st[i][j-1],st[i+(1<<(j-1))][j-1]);
    }
    rep(i,1,n)fa[i]=i;
    rep(i,1,n){
        int L=i,R=i,lstl,lstr;
        while(1){
            lstl=L,lstr=R;
            int nowR=getR(L,i);
            R=nowR;
            if(L!=1&&nxt[L-1]<=R)merge(L-1,L),L=find(L);
            if(lstl==L&&lstr==R)break;
        }
        LC[i]=L,RC[i]=R;
    }
    std::cin>>q;
    while(q--){
        int x,y;std::cin>>x>>y;
        if(LC[x]<=y&&RC[x]>=y)std::cout<<"YES\n";
        else std::cout<<"NO\n";
    }
}
bool Mst;
signed main(){
    // Freopen();
    std::cin.tie(0)->std::ios::sync_with_stdio(0);
    int CC,TC=1;
    // std::cin>>CC>>TC;
    Init();
    while(TC--){
        testCase();
    }
    debug("Time:%.3lfs\nMemory:%.3lfMB\n",1.0*clock()/CLOCKS_PER_SEC,(&Med-&Mst)/1048576.0);
    return 0;
}
/*
Coder:Staque

2026.11.4

P14389 [JOISC 2017] 幽深府邸 / Long Mansion [省选/NOI−]

Time Limit:  3.00s
Memory Limit:  256.0MB

扫描，并查集合并，均摊复杂度。
chk方式用st表二分即可。
*/
```
