设 $C(p)$ 是排列 $p$ 的置换环的个数，很难不注意到，如果询问排列 $p$，那么得到的答案是 $N-C(B^{-1}\circ p)$，其中 $\circ$ 表示排列的复合。

按照 $i=0,1,\dots,N-1$ 的顺序逐个确定 $B_i$，并实时维护一个排列 $p$，使得在 $B^{-1}\circ p$ 中，位置 $0,1,\dots,i-1$ 两两不在同一置换环上。对每个 $i$ 都做完这个过程后，得到的 $p$ 很难不满足 $B^{-1}\circ p=[0,1,\dots,N-1]$，于是 $B=p$。

假如做完 $1,2,\dots,i-1$ 得到的排列是 $p'$，我们希望询问出 $B^{-1}\circ p'$ 中，位置 $i$ 和前面的哪个位置在同一置换环上，或者它自己开了一个新的置换环。很难不发现，交换两个不在同一置换环上的 $p_i,p_j$ 可以将它们合并成一个置换环，所以考虑二分答案 $mid$，将 $p_0,p_1,\dots,p_{mid}$ 以及 $p_i$ 合并成一个置换环，询问一次即可得到 $i$ 所在的置换环是否 $\le mid$。

如果得到了 $p_i$ 和 $p_j$ 在同一置换环上，还需要交换 $p_i,p_j$ 使之分裂成两个置换环。

询问次数很难不是 $N+\sum_{i=1}^N \lceil \log_2 i\rceil$。

```cpp
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;
typedef unsigned long long ull;
typedef double db;
typedef long double ldb;
typedef pair<int,int>pii;
typedef vector<int>vi;
typedef vector<pair<int,int>>vpii;

#define rep(i,l,r) for(int i(l);i<=(r);++i)
#define per(i,r,l) for(int i(r);i>=(l);--i)
#define mp make_pair
#define pb emplace_back
#define File(filename) freopen(filename ".in","r",stdin),freopen(filename ".out","w",stdout)
#define Exit(p) fprintf(stderr,"[exit]: at breakpoint %d\n",p),exit(0);

#ifdef EXODUS
	#define Debug(...) fprintf(stderr,__VA_ARGS__)
#else
	#define Debug(...) 0
#endif

//=========================================================================================================
// Something about IO

template<typename T>
void read(T &x){
	x=0;T flg=1;
	char ch=getchar();
	while(!isdigit(ch)){if(ch=='-')flg=-1;ch=getchar();}
	while(isdigit(ch))x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
	x*=flg;
}
template<typename T>
void seq_read(T bg,T ed){for(auto i=bg;i!=ed;++i)read(*i);}
template<typename T,typename... Args>
void read(T &x,Args &...args){read(x),read(args...);}

//=========================================================================================================
//Some useful function

template<typename T>
void cmax(T& x,T y){x=max(x,y);}
template<typename T,typename... Args>
void cmax(T& x,T y,Args ...args){cmax(x,y);cmax(x,args...);}
template<typename T>
void cmin(T& x,T y){x=min(x,y);}
template<typename T,typename... Args>
void cmin(T& x,T y,Args ...args){cmin(x,y);cmin(x,args...);}
template<typename T,typename U>
void seq_assign(T bg,T ed,U val){for(auto i=bg;i!=ed;++i)(*i)=val;}
template<typename T,class F,class=enable_if_t<is_invocable_v<F>>>
void seq_assign(T bg,T ed,F func){for(auto i=bg;i!=ed;++i)(*i)=func(i);}
template<typename T>
void seq_copy(T dstbg,T dsted,T srcbg,T srced){for(auto i=dstbg,j=srcbg;i!=dsted&&j!=srced;++i,++j)(*i)=(*j);}

//=========================================================================================================
// Define the global variables here.
#include "library3.h"
#define For(Ti,Ta,Tb) for(auto Ti=(Ta);Ti<=(Tb);++Ti)
#define Dec(Ti,Ta,Tb) for(auto Ti=(Ta);Ti>=(Tb);--Ti)
#define debug(...) fprintf(stderr,__VA_ARGS__)
#define range(Tx) begin(Tx),end(Tx)
using ll=long long;
void solve(int n){
  auto query=[&](const vector<int>& a){
    return n-::query(a);
  };
  vector<int> p(n);
  iota(range(p),0);
  For(i,0,n-1){
    int l=0,r=i,tot=query(p);
    while(l<r){
      int mid=(l+r)/2;
      vector<int> p_(p);
      rotate(p_.begin(),p_.begin()+1,p_.begin()+mid+1);
      swap(p_[0],p_[i]);
      if(query(p_)==tot-mid-1){
        l=mid+1;
      }else{
        r=mid;
      }
    }
    if(l<i){
      swap(p[l],p[i]);
    }
  }
  answer(p);
}
```
