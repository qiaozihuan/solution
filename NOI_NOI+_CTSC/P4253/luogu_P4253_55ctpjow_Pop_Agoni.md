# P4253 [SCOI2015] 小凸玩密室

## 正解：

肯定是树形 DP，但是 DP 很难想。

考虑到数据范围和每次走另一个点实际上是和上一次停留在哪个点有关系。

设 $f_{i,j}$ 表示走完 $i$ 的子树（还没走完 $i$），最后停在 $j$ 上。

发现 $j$ 只于叶子节点有关，所以空间和时间复杂度都是对的。

$f_{i,j}=\displaystyle\max_{x \in ls} (f_{ls,x} + dis(i,ls) \times a_i + dis(x,rs) \times a_{rs} ) +f_{rs,j}，j \in rs$

$f_{i,j}=\displaystyle\max_{x \in rs} (f_{rs,x} + dis(i,rs) \times a_i + dis(x,ls) \times a_{ls} ) +f_{ls,j}，j \in ls$

但是题目没说一定从 $1$ 开始。

$f_{i,j}$ 肯定是从 $i$ 开始走的，因为你要走回 $i$ 这个节点上。

所以我们需要新定义一个 $g_{i,j}$ 表示遍历完了 $i$ 的整颗子树（包含 $i$），最终停在 $j$。

那么一开始 $g_{i,j}=f_{i,j}$ 即出发点是 $i$，

结束节点肯定也是叶子节点。

$g_{i,j}=\displaystyle\min_{x \in ls}(a_i\times dis(x,ls)+g_{ls,x})+f_{rs,j}+a_{rs}\times dis(i,rs)$

$g_{i,j}=\displaystyle\min_{x \in rs}(a_i\times dis(x,rs)+g_{rs,x})+f_{ls,j}+a_{ls}\times dis(i,ls)$

但是还是有一个特殊的，就是 $n$ 为偶数的情况。

会有一个节点只有一个儿子，那我们好像就不会转移了。

但是我们其实可以直接在颗树下新建一个节点，其点权为极大值，边权为 $0$。

那么我们肯定会优先选择这个节点，然后再去另一个儿子，因为边权为 $0$ 所以不会影响答案。

记得开动态数组。

```
#include<bits/stdc++.h>
#define ll __int128
#define pb push_back
using namespace std;
const int N=2e5+5;
const ll inf=1e24;
int n,fa[N],dep[N];
ll a[N],b[N],ans=inf;
vector<int> d[N],leaf[N];
vector<ll> f[N],g[N];
ll read(){
    ll x=0;
    char ch=getchar();
    while(ch<'0'||ch>'9') ch=getchar();
    while('0'<=ch&&ch<='9'){
        x=x*10+ch-'0';
        ch=getchar();
    }
    return x;
}
void write(ll x){
    if(x>9) write(x/10);
    putchar(x%10+'0');
}
void dfs(int x){
    if(!d[x].size()){
        leaf[x].pb(x);
        f[x].pb(0),g[x].pb(0);
        return;
    }
    else{
        // printf("%d\n",x);
        int ls=d[x][0],rs=d[x][1];
        dfs(ls),dfs(rs);
        int sizl=leaf[ls].size(),sizr=leaf[rs].size();
        leaf[x].resize(sizl+sizr),f[x].resize(sizl+sizr),g[x].resize(sizl+sizr);
        ll mxfl=inf,mxfr=inf,mxgl=inf,mxgr=inf;
        for(int i=0;i<sizl;i++){
            mxfl=min(mxfl,a[ls]*(dep[ls]-dep[x])+f[ls][i]+a[rs]*(dep[leaf[ls][i]]+dep[rs]-2ll*dep[x]));
            mxgl=min(mxgl,g[ls][i]+(dep[leaf[ls][i]]-dep[x])*a[x]);
        }
        for(int i=0;i<sizr;i++){
            mxfr=min(mxfr,a[rs]*(dep[rs]-dep[x])+f[rs][i]+a[ls]*(dep[leaf[rs][i]]+dep[ls]-2ll*dep[x]));
            mxgr=min(mxgr,g[rs][i]+(dep[leaf[rs][i]]-dep[x])*a[x]);
        }
        for(int i=0;i<sizl;i++){
            leaf[x][i]=leaf[ls][i];
            f[x][i]=mxfr+f[ls][i];
            g[x][i]=min(f[x][i],mxgr+f[ls][i]+(dep[ls]-dep[x])*a[ls]);
        }
        for(int i=0;i<sizr;i++){
            leaf[x][i+sizl]=leaf[rs][i];
            f[x][i+sizl]=mxfl+f[rs][i];
            g[x][i+sizl]=min(f[x][i+sizl],mxgl+f[rs][i]+(dep[rs]-dep[x])*a[rs]);
        }
    }
}
int main(){
    n=read();
    for(int i=1;i<=n;i++) a[i]=read();
    for(int i=2;i<=n;i++) b[i]=read();
    if(n%2==0) ++n,b[n]=0,a[n]=1e18;
    
    for(int i=2;i<=n;i++) fa[i]=i/2,dep[i]=dep[fa[i]]+b[i],d[fa[i]].pb(i);
    dfs(1);
    // printf("!");
    for(int i=0;i<g[1].size();i++) ans=min(ans,g[1][i]);
    write(ans);
    return 0;
}
```
