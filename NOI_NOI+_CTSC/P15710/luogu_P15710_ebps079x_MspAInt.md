注意题面的意思是“要求该方案存在一个叶子，删除后仍然是双子树。”

这题实际上是线性的，代码也很短。

经验之谈，先特判小数据：若 $n\le 3$，输出 $2^n$。

把颜色改成黑白。这个问题套了两层，先判定双子树：若有 $i$ 个黑点，要求存在一条边，使得断开后有一侧连通块大小为 $i$。**注意以下连通块定义不同寻常，它是断开一条边得到的。**

这件事不难办到。搜一遍，记录大小为 $x$ 的连通块有 $c_x$ 条边断开能得到。

随后，枚举黑点个数 $i$，如果能直接求方案数 $F_i$，答案为 $ans=2+[2\mid n]F_{\frac n2}+\sum\limits_{1\le i\le \lfloor\frac n2\rfloor}2F_i$。

若 $c_i=0$，跳过。否则可知初始为双子树的方案有 $\binom ni$ 种。接下来减去“删去任何一个叶子，都不能保持为双子树的方案数”。

* 一个方案中，若大小为 $i$ 的连通块内存在黑叶子，删去它仍然合法，排除。故大小为 $i$ 的连通块内只有白叶子。
* 若 $c_i>1$，删去一个大小为 $i$ 的连通块内的白叶子仍然合法，排除。
* 现在有 $c_i=1$，即该连通块唯一，其外部若有白叶子，删去它仍合法。故外部只有黑叶子。
* 考虑删除外部的黑叶子。若存在一个大小为 $i-1$ 且不包含该黑叶子的连通块，删去它仍然合法，排除。否则若存在大小为 $i-1$ 的连通块，这棵树被分成两块，大小分别为 $i,i-1$。由于 $i$ 的枚举上限，这不可能。因此 $c_{i-1}=0$。
* 考虑删除内部的白叶子，此时唯一要求是 $c_i$ 不会在删除后仍然为 $1$。设获取大小为 $i$ 的连通块的唯一一条边是 $(u,v)$，这等同于 $deg_v>2$。

现在，把剩余的黑点分配一下，非法方案数是 $\binom {n-lf_{rt}}{i-(lf_{rt}-lf_u)}$。$lf_u$ 是 $u$ 子树中叶子个数。

:::success
```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
using namespace std;

const int N=1e5+10,mod=998244353;
int n,c[N],z[N],ans,lf[N],rt,fct[N],inv[N],p[N],fa[N];
vector<int>e[N];

void dfs(int u){
    if(e[u].size()==1)lf[u]=1;
    z[u]=1;
    for(int v:e[u])if(v!=fa[u])fa[v]=u,dfs(v),z[u]+=z[v],lf[u]+=lf[v];
    c[z[u]]++;p[z[u]]=u<<1|1;
    c[n-z[u]]++;p[n-z[u]]=u<<1;
}
int qpow(int x,int y){
    int z=1;
    while(y){
        if(y&1)z=1llu*z*x%mod;
        y>>=1;x=1llu*x*x%mod;
    }
    return z;
}
int C(int x,int y){
    if(y<0||x<y)return 0;
    return 1llu*fct[x]*inv[x-y]%mod*inv[y]%mod;
}
void add(int &x,int y){if((x+=y)>=mod)x-=mod;}

signed main(){
    scanf("%d",&n);
    for(int i=1,x,y;i<n;i++)scanf("%d%d",&x,&y),e[x].push_back(y),e[y].push_back(x);
    if(n<=3)return printf("%d\n",1<<n),0;
    fct[0]=1;
    for(int i=1;i<=n;i++)fct[i]=1llu*fct[i-1]*i%mod;
    inv[n]=qpow(fct[n],mod-2);
    for(int i=n;i>=1;i--)inv[i-1]=1llu*i*inv[i]%mod;
    for(int i=1;i<=n;i++)if(e[i].size()>1){dfs(rt=i);break;}
    ans=2;
    for(int i=1;i<=n/2;i++)if(c[i]){
        long long o=1+(i*2!=n);
        int res=C(n,i);
        if(c[i]!=1||c[i-1]){add(ans,o*res%mod);continue;}
        int v=p[i]>>1;
        if(e[(p[i]&1)?fa[v]:v].size()>=3)
            add(res,mod-C(n-lf[rt],i-((p[i]&1)?lf[rt]-lf[v]:lf[v])));
        add(ans,res*o%mod);
    }
    printf("%d\n",ans);
    return 0;
}
```
:::
