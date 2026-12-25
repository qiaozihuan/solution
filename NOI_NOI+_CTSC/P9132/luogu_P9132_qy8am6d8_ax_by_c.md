第一版被打回了，原因是应当补充对解法进一步的说明。

对于单个 $k$ 的求解考虑 dp，设 $f_{u,0/1}$ 表示考虑 $u$ 子树及 $u$ 是否选时的最小代价。初始若 $u$ 是观看点则 $f_{u,0}=+\infty,f_{u,1}=k$，否则 $f_{u,0}=0,f_{u,1}=k$。转移 $f_{u,0}\leftarrow\min(f_{v,0},f_{v,1}),f_{u,1}\leftarrow\min(f_{v,0},f_{v,1}-k)$。答案为 $w_k=\min(f_{1,0},f_{1,1})$。

容易将该过程用线性规划刻画，因此 $w_k$ 关于 $k$ 有凸性，即 $c_k=w_k-w_{k-1}$ 单调递减。同时答案是 $O(n)$ 的（直接全部选上），故 $c_k=O(\frac{n}{k})$（$kc_k\le\sum_{i=1}^{k}c_i=w_k=O(n)$）。

使用 [trick](https://codeforces.com/blog/entry/134445) 求解。有 $O(n\sqrt n)$ 求出所有 $c_k$ 的算法：分治，若 $c_l=c_r$ 则 $c_l=c_{l+1}=\dots=c_r$，否则求解 $c_{mid=\lfloor\frac{l+r}{2}\rfloor}$ 后递归处理。

证明：类似线段树结构，考虑第 $i$ 层的区间，共有 $2^i$ 个。去掉前 $2^{i/2}$ 个，易知剩余区间有 $c=O(2^{i/2})$，而值相同的情况会在上一层结束。因此该层求解次数为 $O(2^{i/2})$，总求解次数为 $\sum_{i=0}^{\log_2^n}O(2^{i/2})=O(\sqrt n)$。

将 dp 顺序存下来不 dfs 即可卡过。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
#define pb push_back
using namespace std;
namespace ax_by_c{
constexpr int intinf=1e9;
constexpr int N=2e5+5;
inline int frint(){int n=0;char c=getchar();while(c<'0'||'9'<c)c=getchar();while('0'<=c&&c<='9')n=n*10+c-48,c=getchar();return n;}
inline int fr01(){char c=getchar();while(c<'0'||'1'<c)c=getchar();return c-'0';}
void wrint(int x){if(x>9)wrint(x/10);putchar(x%10+48);}
int n,a[N];vector<int>g[N];
int fa[N],oa[N],Tim;void dfs(int u){for(auto v:g[u])if(v!=fa[u])fa[v]=u,dfs(v);oa[++Tim]=u;}
int k,f[N][2];inline void DFS(){rep(i,1,n){int u=oa[i];f[u][0]=a[u]?intinf:0,f[u][1]=k+1;for(auto v:g[u])if(v!=fa[u])f[u][0]=min(f[u][0]+min(f[v][0],f[v][1]),intinf),f[u][1]=min(f[u][1]+min(f[v][0],f[v][1]-k),intinf);}}
int w[N],c[N];inline void cal(int x){if(w[x]==-1)k=x,DFS(),w[x]=min(f[1][0],f[1][1]);if(w[x-1]==-1)k=x-1,DFS(),w[x-1]=min(f[1][0],f[1][1]);c[x]=w[x]-w[x-1];}
void work(int l,int r){if(l>r)return ;if(c[l-1]==c[r+1])rep(i,l,r)c[i]=c[l-1];else{int mid=l+((r-l)>>1);cal(mid),work(l,mid-1),work(mid+1,r);}}
void main(){
    n=frint();rep(i,1,n)a[i]=fr01();rep(_,1,n-1){int u,v;u=frint(),v=frint();g[u].pb(v),g[v].pb(u);}
    dfs(1);rep(i,0,n)w[i]=-1;cal(1),cal(n),work(2,n-1);
    for(int i=1,ans=w[0];i<=n;i++)wrint(ans+=c[i]),putchar('\n');
}
}
int main(){
    auto _Tst=TIME;
    ax_by_c::main();
    auto _Ted=TIME;
    cerr<<"\nTIME:"<<_Ted-_Tst<<'\n';
    return 0;
}
/*
ulimit -s 262144
g++ -O2 -std=c++14 -static A.cpp -o A.exe
g++ -O2 -std=c++14 -fsanitize=address,leak,undefined A.cpp -o A.exe
./A.exe
*/
```
:::
