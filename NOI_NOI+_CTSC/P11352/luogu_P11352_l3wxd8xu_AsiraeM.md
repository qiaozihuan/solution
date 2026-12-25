一个简单一点的做法。  
若在一次称量中得知 $x$ 比 $y$ 轻，则由 $x$ 向 $y$ 连一条有向边（称这条边的编号为此次称量的序号），构成一个 DAG。在某一时刻，$x$ 与 $y$ 的大小关系是确定的，当且仅当有一条从 $x$ 到 $y$ 的路径或有一条从 $y$ 到 $x$ 的路径。  
于是可以得出一个硬币 $x$ 的排名被唯一确定的条件：当前时刻每个拓扑序小于 $x$ 的点都有一条到 $x$ 的路径；每个拓扑序大于 $x$ 的点，都有一条从 $x$ 到它的路径。  
**接下来只考虑拓扑序小于 $x$ 的部分，另一部分是对称的。**  
发现仅保留拓扑序小于等于 $x$ 的点时，若除 $x$ 以外每个点都有至少一条出边，那么每个点必定有一条到 $x$ 的路径。根据拓扑序从小到大扫描线，扫到一个点时加入这个点与其所有入边（具体地，设 $f_x$ 表示 $x$ 出边的编号的最小值，则用数据结构维护 $f_x$，加入一条边时更新这条边起点的 $f_x$），此时若除这个点以外所有点都有出边，则答案为所有 $f_x$ 的最大值，否则它的排名无法确定。  

---

代码：
```cpp
#include<bits/stdc++.h>
namespace xcy{
const int MAXN=200005;
typedef long long ll;
typedef std::pair<ll,ll> sp;
const ll INF=0x3f3f3f3f3f3f3f3f;
ll nxt[MAXN],ans[MAXN],deg[MAXN],q[MAXN],h,t,n,m,i,j,k,l;
std::vector<sp>g[MAXN],rv[MAXN];std::set<ll>s;

namespace FIO{char B[1<<20],*S=B,*T=B;}
#define getchar() (FIO::S==FIO::T&&(FIO::T=(FIO::S=FIO::B)+fread(FIO::B,1,1<<20,stdin),FIO::S==FIO::T)?EOF:*FIO::S++)
inline void fread(ll &X){ll A=1;X=0;char C=getchar();while(!isdigit(C)&&C!='-')C=getchar();if(C=='-')A=-1,C=getchar();while(isdigit(C))X=(X<<1)+(X<<3)+(C^48),C=getchar();X*=A;}
inline void fout(ll X,char Ch=' '){if(X<0)putchar('-'),X=-X;if(!X){putchar('0'),putchar(Ch);return;}char C[25]{};int Len=0;while(X)C[++Len]=X%10+'0',X/=10;for(;Len;--Len)putchar(C[Len]);putchar(Ch);}

int mian()
{
    fread(n);fread(m);for(i=1;i<=m;++i)fread(j),fread(k),
        g[j].push_back({k,i}),rv[k].push_back({j,i}),++deg[k];
    for(i=1;i<=n;++i)if(!deg[i])q[++t]=i;
    for(h=1;h<=n;++h)
    {
        i=q[h];for(auto I:g[i])if(!(--deg[j=I.first]))q[++t]=j;
        for(auto I:rv[i])j=I.first,s.erase(nxt[j]),
            nxt[j]=std::min(nxt[j],I.second),s.insert(nxt[j]);
        if(s.size())ans[i]=*s.rbegin();s.insert(nxt[i]=INF+i);
    }
    for(h=n,s.clear();h;--h)
    {
        i=q[h];for(auto I:g[i])j=I.first,s.erase(nxt[j]),
            nxt[j]=std::min(nxt[j],I.second),s.insert(nxt[j]);
        if(s.size())ans[i]=std::max(ans[i],*s.rbegin());s.insert(nxt[i]=INF+i);
    }
    for(i=1;i<=n;++i)if(ans[i]<=m)fout(ans[i]);else fout(-1);putchar('\n');
    return 0;
}}
int main(){return xcy::mian();}
```
