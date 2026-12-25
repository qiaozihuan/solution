我是奶龙。

非常不需要码力的根号做法。

首先有显然的暴力，维护 $g_i$ 为由 $i$ 开始最后到达的点的编号，把操作按 $y$ 值从大到小遍历，可以知道一个操作的影响就是交换 $g_x$ 和 $g_{x+1}$，每一次加入操作暴力重构，复杂度是 $O(q^2)$ 的。

这个重构看起来很有说法，考虑平衡一下，把操作按 $y$ 值分块，对每一个块分别维护一个 $g$，依然是暴力重构，整一个哈希表只需要记录被影响过的位置就行，那每一个块的插入复杂度就是 $O((\sqrt q)^2)=O(q)$，插入的复杂度就变成了 $O(q\sqrt q)$，查询暴力跳也是根号的。

还有一个疑点就是操作分块把 $y$ 相同的分到两块有没有正确性，因为题目保证了每一个点只连一个边，所以是有的。

::::success[AC Code]
```
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
bool MED;
#define i64 long long
#define u64 unsigned long long
#define fi first
#define se second
#define inf 0x3f3f3f3f
#define inf64 0x3f3f3f3f3f3f3f3fll
#define rep(i,j,k) for(int (i)=(j);(i)<=(k);(i)++)
#define per(i,j,k) for(int (i)=(j);(i)>=(k);(i)--)
#define pb push_back
#define mkp make_pair
#define SIZ(x) ((int)x.size())
#define cl(x,y) memset((x),(y),sizeof(x))
#define popcnt(x) __builtin_popcount((x))
using namespace std;
template<typename T,typename U>
inline bool gmin(T &x,const U &y){return x>y?(x=y,1):0;}
template<typename T,typename U>
inline bool gmax(T &x,const U &y){return x<y?(x=y,1):0;}
void Fopen(){
    freopen("x.in","r",stdin);
    freopen("x.out","w",stdout);
}
const int N=100005,B=405;
int n,m,q,qq,qf,b[N],cnt,LC[B],RC[B],pos[N],K,blocks;
struct changes{
    int x,y,z,ord;
    inline bool operator<(const changes&rhs)const{
        return y>rhs.y;
    }
}Q[N];
vector<int> dQ[N];
multiset<changes> C[B];
__gnu_pbds::gp_hash_table<int,int> P[B];
bool MST;
signed main(){
    cin.tie(0)->sync_with_stdio(0);//Fopen();
    cin>>n>>m>>qq;
    rep(i,1,qq){
        int op;cin>>op;
        if(op==1)++q,cin>>Q[q].x>>Q[q].y,Q[q].z=q;
        else cin>>op,dQ[q].pb(op);
    }

    K=sqrt(q)+1,blocks=q/K+(q%K!=0);
    rep(i,1,blocks)LC[i]=(i-1)*K+1,RC[i]=i*K;
    RC[blocks]=q;
    rep(i,1,q)pos[i]=(i-1)/K+1;

    sort(Q+1,Q+1+q,[&](changes a,changes b){return a.y<b.y;});
    rep(i,1,blocks)rep(j,LC[i],RC[i])Q[j].ord=j;

    sort(Q+1,Q+1+q,[&](changes a,changes b){return a.z<b.z;});

    for(auto v:dQ[0])cout<<v<<"\n";
    rep(u,1,q){
        C[pos[Q[u].ord]].insert(Q[u]);
        P[pos[Q[u].ord]].clear();
        for(auto v:C[pos[Q[u].ord]]){
            if(!P[pos[Q[u].ord]][v.x])P[pos[Q[u].ord]][v.x]=v.x;
            if(!P[pos[Q[u].ord]][v.x+1])P[pos[Q[u].ord]][v.x+1]=v.x+1;
            swap(P[pos[Q[u].ord]][v.x],P[pos[Q[u].ord]][v.x+1]);
        }
        for(auto v:dQ[u]){
            rep(i,1,blocks)if(P[i][v])v=P[i][v];
            cout<<v<<"\n";
        }
    }
    fprintf(stderr,"MEMO:%.3lfMB\n",(&MED-&MST)/1048576.0);
    fprintf(stderr,"TIME:%.3lfs\n",(double)clock()/CLOCKS_PER_SEC);
    return 0;
}
```
::::
