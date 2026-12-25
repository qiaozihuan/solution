设 $m=\left|T\right|$。

显然，若有二元组 $(l,r,k)$，那么必然有 $(l,r,k+1)$，设 $dp_{l,r}$ 表示二元组 $(l,r,x)$ 中最小的 $x$。

设 $to_i$ 表示最大的 $j$，满足 $T_{i\cdots j}$ 为一个 $S$ 的前缀，显然对于 $k\in[i,to_i]$，$T_{i\cdots k}$ 都满足条件，没有的话设置为 $i-1$，表示空串，可以简单二分求得。

转移显然，为：$dp_{l,r}=\min_{l<i\le \min(to_l,r)+1}(f_{i,r})+1$。

但是接下来似乎没有优化空间了，考虑 $K$ 较小的时候的部分分，设 $f_{l,k}$ 表示最大的 $r$，满足 $(l,r,k)$ 为合法区间，显然对于 $r'\in[l,r]$ 随之也都满足。

考虑转移，显然为：$f_{l,k}=\max_{l\le i\le f_{l,k-1}+1}(f_{i,1})$。

而 $f_{i,1}$ 实际上就是 $to_i$，方便起见设 $f_{m+1,1}=m$。

那么转化为 RMQ 问题，简单的 ST 表维护即可。

考虑如何统计答案，对于答案 1，为 $\sum_{i=1}^{m}\sum_{j=1}^K f_{i,j}-i+1$。

对于答案 2，若枚举到了 $f_{i,j}$，那么相当于对于 $[i,i]$ 加上1，$[i,i+1]$ 加上 1，以此类推。

考虑维护二维差分数组 $c$，相当于 $c_i\gets f_{i,j}-i+1,c_{i+1}\gets -(f_{i,j}-i+1),c_{i+1}\gets -1,c_{f_{i,j}+2}\gets 1$

如何进一步的优化呢？

我们发现，第一维不同的 $f$ 互不干扰，设现在考虑 $f_{l,?}$。

我们知道，$f_{l,1}=to_l$，而转移到 $f_{l,2}$ 的时候，相当于在 $[l,f_{l,1}+1]$ 中找一个 $to_j$ 最大的 $j$，然后进一步的转移。

然后，我们可以发现这个 $j$ 一定是单调不降的，也就是说每次 $f_{l,k-1}=to_j$ 的时候，若要转移到 $f_{l,k}$，新的 $j$ 一定是 $[j,to_j+1]$ 中满足 $to_{j'}$ 最大的 $j'$。

那么设 $fa_i$ 表示满足 $j\in[i,to_i+1]$ 且 $to_j$ 最大的 $j$。

那么建立一个 $fa_i\to i$ 的边，这样子建立出来基环树森林，且环为自环，所谓的 dp 转移其实就是在这个森林上面跳。

然后考虑答案如何统计，比较麻烦。

先考虑答案 1，那么贡献其实是 $K\times \left|T\right|-K\times\frac{(m+1)m}{2}+\sum \sum f_{i,j}$，而 $f_{i,j}$ 可以树上倍增简单计算 $to_i$ 的和。

考虑答案 2，设 $sum_u=\sum f_{u,i}-i+1,val_u=\text{u被跳到的次数}$，前者在求答案 1 的时候顺带求得，后者树上差分求得，需要注意的是一个子孙节点可能对一个根节点有多次的贡献。

那么类似上面维护 $c$ 的，此时对于 $c$ 的贡献为：$c_i\gets sum_i,c_{i+1}\gets -sum_i,c_{i+1}\gets -K,c_{to_i+2}\gets val_i$。


```c++
#include<bits/stdc++.h>
#define ull unsigned long long
#define int long long
#define p_b push_back
#define m_p make_pair
#define pii pair<int,int>
#define fi first
#define se second
#define ls k<<1
#define rs k<<1|1
#define mid ((l+r)>>1)
#define gcd __gcd
#define lowbit(x) (x&(-x))
using namespace std;
int rd(){
    int x=0,f=1; char ch=getchar();
    for(;ch<'0'||ch>'9';ch=getchar())if (ch=='-') f=-1;
    for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<1)+(x<<3)+(ch^48);
    return x*f;
}
void write(int x){
    if(x>9) write(x/10);
    putchar('0'+x%10);
}
const int N=5e5+5,INF=0x3f3f3f3f;
const ull p=13331;
int n,m,K,len[11],ans;
char S[11][N],T[N];
ull pn[N],Ha[N],Has[11][N];
int to[N],dad[N],c[N],val[N],sum[N],fa[N][20],s[N][20],tag[N];
int st[N][20],lg[N];
int Max(int u,int v){return to[u]>to[v]?u:v;}
int ask(int l,int r){
    int k=lg[r-l+1];
    return Max(st[l][k],st[r-(1<<k)+1][k]);
}
vector<int> G[N];
bool vis[N];int deep[N];
void dfs(int u){
    fa[u][0]=dad[u],s[u][0]=to[u],vis[u]=1,deep[u]=deep[dad[u]]+1;
    for(int i=1;i<=19;i++) s[u][i]=s[u][i-1]+s[fa[u][i-1]][i-1],fa[u][i]=fa[fa[u][i-1]][i-1];
    for(auto v : G[u]) dfs(v);
} 
void DFS(int u){
    vis[u]=1;
    for(auto v : G[u]) DFS(v),val[u]+=val[v];
}
bool check(int x,int len){
    ull tmp=Ha[x+len-1]-Ha[x-1]*pn[len];
    for(int i=1;i<=n;i++) if(tmp==Has[i][len])return 1;
    return 0;
}
signed main(){
    int id=rd();n=rd(),K=rd();
    for(int i=1;i<=n;i++){
        scanf("%s",S[i]+1);len[i]=strlen(S[i]+1);
        for(int j=1;j<=len[i];j++) Has[i][j]=Has[i][j-1]*p+(S[i][j]-'a'+1);
    }
    scanf("%s",T+1);m=strlen(T+1);
    for(int i=1;i<=m;i++)Ha[i]=Ha[i-1]*p+(T[i]-'a'+1);
    pn[0]=1;for(int i=1;i<N;i++)pn[i]=pn[i-1]*p;
    for(int i=1;i<=m;i++){
        int l=1,r=m-i+1,res=0;
        while(l<=r){
            if(check(i,mid))res=mid,l=mid+1;
            else r=mid-1;
        }
        to[i]=i+res-1,st[i][0]=i;
    }
    to[m+1]=m,lg[1]=0;
    for(int i=2;i<=m;i++)lg[i]=lg[i>>1]+1;
    for(int j=1;j<=19;j++){
        for(int i=1;i+(1<<j)-1<=m;i++) st[i][j]=Max(st[i][j-1],st[i+(1<<(j-1))][j-1]);
    }
    for(int i=1;i<=m;i++)dad[i]=ask(i,min(m,to[i]+1));
    for(int i=1;i<=m;i++) if(dad[i]!=i)G[dad[i]].p_b(i);
    for(int i=m;i>=1;i--) if(!vis[i]) dfs(i);
    memset(vis,0,sizeof(vis));
    for(int i=1;i<=m;i++){
        int res=0,u=i;
        for(int j=0;j<=19;j++) if((K>>j)&1) res+=s[u][j],u=fa[u][j];
        ans+=res,sum[i]=res-i*K+K;
        val[i]++,val[u]--;
        if(deep[i]<=K) tag[u]+=K-(deep[i]-1); 
    }
    ans+=K*m-(m+1)*m/2*K;
    for(int i=m;i>=1;i--) if(!vis[i]) DFS(i);
    for(int i=1;i<=m;i++) val[i]+=tag[i],c[i]+=sum[i],c[i+1]-=sum[i],c[i+1]-=K,c[to[i]+2]+=val[i];
    for(int i=1;i<=m;i++) c[i]+=c[i-1];
    for(int i=1;i<=m;i++) c[i]+=c[i-1];
    printf("%lld\n",ans);
    for(int i=1;i<=m;i++) printf("%lld ",c[i]);
    return 0;
}
```
