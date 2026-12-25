被诈骗的彻头彻尾。。。

赛时被 T1T2T3 的表象大大的诈骗了，以为这题也是观察性质。于是什么都没注意到。真给我唐完了。

发现条件就是一坨屎。如果你去分析条件的性质，就真的输了。

考虑转化，注意到条件是对称的，所以建图出来是个无向图。序列就是选一条简单路径。

等价于对每个点 $z$，算多少个点对 $x,y$ 满足任意经过 $x,y$ 的路径都与某一条固定的以 $z$ 为端点的简单路径交为 $1$。

这显然很圆方树。

然后开始陶。继续刻画充要条件。以下都在圆方树上讨论。

1. 如果 $z$ 是 $x,y$ 路径上的圆点。显然可以。

2. 如果 $z$ 在 $x,y$ 路径上的某个点双上，也就是挂在 $x,y$ 路径上的一个方点上，不可以。

3. 根据 $2$，进一步发现，对于任意的 $z$，使得 $z$ 到路径 $x,y$ 的路径上的最后一个点（在 $x,y$ 路径上，下文称之为关键点）如果是方点，就一定不行，因为不能保证交唯一。

4. 同理得到，如果关键点是圆点，就一定可以。

考虑如何计算答案，先把有序变无序，最后乘个二。

然后考虑对关键点算其对别点的贡献。算出每个点各个子树内的圆点数量。

不妨 $x,y,z$ 互不相同，相同的话答案加 $n$ 即可。

对于关键点 $u$，我们有 $x,y,z$ 一定不在其同一个子树中。所以算一下其他子树（$u$ 子树外的也是）的形如 $\sum_{x} \sum_{y\neq x} s_xs_y$ 的贡献即可，$x,y$ 指 $u$ 的儿子（$u$ 的父亲也算），$s_x$ 表示 $x$ 子树内圆点个数。就做完了，复杂度 $\mathcal{O}(n)$。

不知道官方题解说的什么换根 dp 是啥意思。。。这不是很好写吗。

```cpp
#include <bits/stdc++.h>
#define il inline
using namespace std;
typedef long long ll;
const int N=3e5+5;
int n,m,lg[N],pw[20];
int sum[N<<1],df[N<<1],tot,id[N<<1],siz[N<<1],fa[N<<1];ll ans[N],s[N<<1];
il int to(int x){
    if(!(x%3) || x>m) return -1;
    return (x/3)+(x%3)*pw[lg[x]];
}
int dfn[N],low[N],cnt,st[N],top,bel[N],idx;
vector<int> e[N],g[N<<1];
il void adde(int x,int y,vector<int> e[]){e[x].push_back(y),e[y].push_back(x);}
void tarjan(int x,int fath){
    int y,z;dfn[x]=low[x]=++cnt,st[++top]=x;
    for(int y:e[x]){
        if(y==fath) continue;
        if(!dfn[y]){
            tarjan(y,x),low[x]=min(low[x],low[y]);
            if(low[y]>=dfn[x]){
                ++idx,adde(idx+n,x,g);
                do{
                    z=st[top--],bel[z]=idx,adde(idx+n,z,g);
                }while(z!=y);
            }
        }
        else low[x]=min(low[x],dfn[y]);
    }
}
il void add(int x,ll w){s[df[x]]+=w,s[df[x]+siz[x]]-=w;}
void dfs0(int x,int fath){
    int y,z;fa[x]=fath,df[x]=++tot,id[tot]=x,sum[x]=(x<=n),siz[x]=1;
    for(int y:g[x]) if(y!=fath) dfs0(y,x),sum[x]+=sum[y],siz[x]+=siz[y];
}
void dfs(int x,int fath){
    int y,z;ll u,v,w,s1=0,s2=0;
    for(int y:g[x]) if(y!=fath) dfs(y,x);
    if(x>n) return ;
    s1=0;for(int y:g[x]) if(y!=fath) s1+=1ll*sum[y],s2+=1ll*sum[y]*sum[y];
    w=(s1+1ll)*(s1+1ll)-(s2+1ll),w>>=1;
    s[1]+=w,s[df[x]]-=w,s[df[x]+siz[x]]+=w;
    s2+=1ll*(n-s1)*(n-s1),++s2;ans[x]+=((n+1ll)*(n+1ll)-s2)/2;
    for(int y:g[x]) if(y!=fath) w=(n+1ll-sum[y])*(n+1ll-sum[y])-(s2-1ll*sum[y]*sum[y]),w>>=1,add(y,w);

}
int x,y,z;ll u,v,w;
int main(){
    scanf("%d%d",&n,&m);
    pw[0]=1;for(int i=1;i<=12;++i) pw[i]=pw[i-1]*3;
    for(int i=3;i<=n;++i) lg[i]=lg[i/3]+1;
    for(int i=1;i<=n;++i){
        adde(i,i/3,e),x=to(i);
        if(x>0 && i!=x && x<=n) adde(i,x,e);
    }
    tarjan(0,-1);
    dfs0(0,-1),dfs(0,-1);
    for(int i=1;i<=tot;++i) s[i]+=s[i-1];
    for(int i=1;i<=tot;++i){
        x=id[i];if(x<=n) ans[x]+=s[i];
    }
    for(int i=0;i<=n;++i) printf("%lld\n",ans[i]*2ll);
    return 0;
}

```
