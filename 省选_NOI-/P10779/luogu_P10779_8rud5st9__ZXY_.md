### 题意简述
求仙人掌的最大独立集大小。
### 题解
考虑先建出圆方树，然后 dp 求解。  

建圆方树的过程这里不再论述，直接跳到 dp 环节。  
设 $dp_{u,1/0}$ 表示选、不选节点 $u$，$u$ 子树的最大独立集大小。  
对于圆点的转移是显然的，直接用子节点更新即可。
$$
dp_{u,0}=\sum_{v\in \text{child}(u)} \max(dp_{v,0},dp_{v,1})\\
dp_{u,1}=1+\sum_{v\in \text{child}(u)} dp_{v,0}
$$
然后就是处理方点，我们再开一个 dp 数组 $g$。  
先处理出除方点父亲外环上的点。若不取方点的父亲，则环变链，两端不受限制。设 $g_{i,1/0}$ 表示取、不取环（不包括父亲）上第 $i$ 点的最大独立集大小。然后可以写出转移：
$$
g_{i,0}=\max(g_{i-1,0},g_{i-1,1})+dp_{\text{cyc}_i,0}\\
g_{i,1}=g_{i-1,0}+dp_{\text{cyc}_i,1}
$$
其中 $\text{cyc}_i$ 表示环（不包括父亲）上的第 $i$ 个节点。不难发现此时的答案为 $\max(g_{len,1},g_{len,0})$，将其记为 $A$。    

若取方点的父亲，则两端受限制，都不能取。我们沿用上面的转移式，此时的答案就是 $g_{len,0}$，记为 $B$。

那如何去更新方点 $u$？按正常思路来讲，方点不能取，所以应将 $dp_{u,0}$ 赋值为 $\max(A,B)$，$dp_{u,1}$ 赋值为极小值。但这样是错误的。

为什么？我们站在父亲的角度去考虑。此时更新 $dp_{fa_u,1}$，需要用 $dp_{u,0}$ 更新。但由于我们将 $dp_{u,0}$ 赋值为了 $\max(A,B)$，选和不选父亲的答案混在了一起，不再满足限制，所以转移失效。  

那应该怎么做？根据我们设计的 dp 状态，在方点上可以换一套语义：$dp_{i,1/0}$ 表示**不选、选 $i$ 的父亲**时 $i$ 子树的最大独立集大小。  
在 $dp_{i,1}$（按原状态定义）下这个变换后状态是很好理解的，选了 $i$ 就必定不能再选父亲。但 $dp_{i,0}$（按原状态定义）如何理解？不难发现父亲选或不选，对于儿子不选的情况来说是没有影响的，于是这个状态和原来几乎等价。然后用这个状态去更新，将 $dp_{i,0}$ 赋值为 $B$，$dp_{i,1}$ 赋值为 $A$，此时在父亲的转移时满足要求的。

然后把所有联通块的最大独立集加起来就是答案了。
```cpp
#include<bits/stdc++.h>
#define rep(l,r,i) for(int i=l;i<=r;i++)
#define rrep(l,r,i) for(int i=l;i>=r;i--)
#define rmp(x,v) for(auto x:v)
#define umap unordered_map
using namespace std;
namespace IO{
   template<typename T>
   inline void read(T &x){
      x=0;bool f=0;char ch=getchar();
      while(!isdigit(ch))f|=ch=='-',ch=getchar();
      while(isdigit(ch))x=x*10+(ch^48),ch=getchar();
      if(f)x=-x;
   }inline void read(string &s) {
      s.clear();char ch=getchar();
      while(isspace(ch))ch=getchar();
      while(ch!=' '&&ch!=EOF&&!isspace(ch))
      s.push_back(ch),ch=getchar();
   }template<typename T,typename...Args>
   inline void read(T &a,Args&...rest){read(a),read(rest...);}
   template<typename T>
   inline void write(T x){
      static short s[50];int t=0;
      if(x<0)putchar('-'),x=-x;
      do s[++t]=x%10,x/=10;while(x);
      while(t)putchar(s[t--]|48);
   }inline void write(char c){putchar(c);}
   template<typename T,typename...Args>
   inline void write(T a,Args...rest){write(a),write(rest...);}
   inline void fre(){
      //freopen(".in","r",stdin);
      //freopen(".out","w",stdout);
   }
}using namespace IO;
namespace ZXY{
   typedef long long ll;
   const int N=5e4+7;
   vector<int>f[N*2],G[N];
   int n,m;ll dp[N*2][2],g[N*2][2];
   int dfn[N],low[N],cnt=0,tot,stk[N],top=0;
   void tarjan(int u){
      dfn[u]=low[u]=++cnt;
      stk[++top]=u;
      rmp(v,G[u]){
         if(!dfn[v]){
            tarjan(v);
            low[u]=min(low[u],low[v]);
            if(dfn[u]==low[v]){
               tot++;
               do{
                  int v=stk[top];
                  f[tot].push_back(v);
                  f[v].push_back(tot);
               }while(stk[top--]!=v);
               f[tot].push_back(u);
               f[u].push_back(tot);
            }
         }else low[u]=min(low[u],dfn[v]);
      }
   }void dfs(int u,int fa){
      if(u<=n){
         dp[u][1]=1;dp[u][0]=0;
         rmp(v,f[u]){
            if(v==fa)continue;
            dfs(v,u);
            dp[u][0]+=max(dp[v][0],dp[v][1]);
            dp[u][1]+=dp[v][0];
         }
      }else{
         vector<int>cyc;
         rmp(v,f[u])if(v!=fa)
            cyc.push_back(v),dfs(v,u);
         int len=cyc.size();
         g[0][0]=dp[cyc[0]][0];
         g[0][1]=dp[cyc[0]][1];
         rep(1,len-1,i){
            g[i][0]=max(g[i-1][0],g[i-1][1])+dp[cyc[i]][0];
            g[i][1]=g[i-1][0]+dp[cyc[i]][1];
         }int ans1=max(g[len-1][1],g[len-1][0]);
         g[0][0]=dp[cyc[0]][0];
         g[0][1]=-2e9;
         rep(1,len-1,i){
            g[i][0]=max(g[i-1][0],g[i-1][1])+dp[cyc[i]][0];
            g[i][1]=g[i-1][0]+dp[cyc[i]][1];
         }int ans2=g[len-1][0];
         dp[u][0]=ans2;dp[u][1]=ans1;
      }
   }void solve(){
      read(n,m);tot=n;
      rep(1,m,i){
         int u,v;
         read(u,v);
         G[u].push_back(v);
         G[v].push_back(u);
      }int ans=0;
      rep(1,n,i)
         if(!dfn[i])
            tarjan(i),dfs(i,0),ans+=max(dp[i][0],dp[i][1]);
      write(ans);
   }
}
int main(){fre();ZXY::solve();}
```
