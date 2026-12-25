给定 $n,m,k,p$。求 $\sum\limits_{i=1}^{n-1}\sum\limits_{j=1}^{m-1}(\max\{i\oplus j,k\}-k)$。

问题转化为求出 $(i,j)$ 使得 $i\oplus j>k$ 的数量 $S_1$ 和总和 $S_2$。则答案为 $S_2-k\cdot S_1$。

考虑用数位 DP。设 $f_{pos,N,M,kk}$ 表示考虑 $pos$ 及以下的位，$i$ 有没有选满，$j$ 有没有选满，$k$ 是否没有被当前选择的 $i\oplus j$ 超越（由于从高到低，若已经被超了则之后永远被超）。这样状态下，满足条件的数量以及总和。

思考数位低的会给高的带来怎样的贡献。首先，数量直接汇聚到高的里面，总和加上低位的和，之后若当前位存在 $[i\oplus j=1]$，则统计 低位的和$\times 2^{当前数位}$ 即可。于是我们定义一个 $\texttt{pair}$ 作为状态记录。分别为有多少对数满足 $(i\oplus j)>k$，以及 ta 的和。则贡献按照上述统计即可。在加和的时候考虑当前数位是否为 $1$，以及当前是第几位，就可以在结构体里包装贡献的过程。

令 $a,b,c$ 分别表示 $n,m,k$ 的当前位，则存在转移
$$f_{pos,N,M,kk}=\sum\limits_{i=0}^{N?a:1}\sum\limits_{j=0}^{M?b:1}[!kk\vee(i\oplus j)\ge c]\{f_{pos-1,N\wedge[i=a],M\wedge[j=b],kk\wedge[(i\oplus j)=c]},i\oplus j,pos\}$$

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
#define fi first
#define se second

ll n,m,k,p;

struct pii{
  int x,y;
  inline void operator+=(const tuple<pii,bool,int>&A){
    auto&[a,b,c]=A;
    (x+=a.x)%=p,(y+=a.y)%=p;
    if(b) (y+=(1ll<<c)%p*a.x%p)%=p;
  }
  explicit operator int() const{
    return (y-x*(k%p)%p+p)%p;
  }
};

pii f[64][2][2][2];
bool vis[64][2][2][2];
#define CO [pos][N][M][kk]
#define For(i,a,b) for(char i=a;i<=(b);++i)

inline pii dfs(int pos,bool N,bool M,bool kk){
  if(pos==-1) return {1,0};
  if(vis CO) return f CO; vis CO=1;
  f CO={0,0};
  bool a=n>>pos&1,b=m>>pos&1,c=k>>pos&1;
  For(i,0,N?a:1) For(j,0,M?b:1) if(!kk||(i^j)>=c)
    f CO+={dfs(pos-1,N&&i==a,M&&j==b,kk&&(i^j)==c),i^j,pos};
  return f CO;
}

void solve(){
  memset(vis,0,sizeof vis);
  cin>>n>>m>>k>>p,--n,--m;
  cout<<int(dfs(60,1,1,1))<<'\n';
}

main(){
  cin.tie(0)->sync_with_stdio(0);
  int T; cin>>T;
  while(T--) solve();
}
```
