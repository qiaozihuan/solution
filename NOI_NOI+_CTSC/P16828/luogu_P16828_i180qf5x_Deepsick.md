## Part 1
考虑起始点固定在 $1$ 号点时，如何处理。以下全部“子树”“祖先”等均默认以 $1$ 为根。

对于每个点对，路径的数量都是确定的，等于根度数的阶乘，乘以其他所有点度数减一的阶乘。这也就等于根的度数乘以所有点度数的阶乘，可以求出度数并预处理出第二项 $z$。
::::info[部分代码]
```
vector<int> a[500001];
int deg[500001],n,mod=1000000007;
long long fact[500001],z=1;
int main() {
    int i,u,v;
    cin>>n;fact[0]=1;
    for(i=1;i<=n;i++) fact[i]=fact[i-1]*i%mod;
    for(i=1;i<n;i++) {
        cin>>u>>v;deg[u]++;deg[v]++;
        a[u].push_back(v);a[v].push_back(u);
    }
    for(i=1;i<=n;i++) z=z*fact[deg[i]-1]%mod;
}
```
::::
如果两个点互不为祖先，则当选择这两个点时，恰有一半的路径满足条件。记这样的点对数量为 $y$。

否则，若祖先节点的编号小于后代，则任何路径都不会满足条件，这样的点对可以忽略。反之，若它大于后代，那么所有路径都满足条件，记这样的点对数量为 $x$。

$y$ 等于所有点对数量减去每个子树的“大小减一”之和，显然可以通过一次 dfs 求出。

对于 $x$，我们希望在这次 dfs 过程中统计每个子树中小于子树根的点数（为了后续使用，称该值为 $b$），显然 $x$ 就等于这些值之和。方法如下：

建立一个树状数组，记录每个编号的节点是否被遍历到。对点 $i$ 的遍历结束时，与开始时相比，树状数组中恰好插入了其子树的所有节点，所以可以在这两个时刻分别查询小于 $i$ 的编号数量，我们需要的值即为两个查询结果之差。
::::info[部分代码]
```
vector<int> a[500001];
int b[500001],siz[500001],tr[500001],n;
long long x,y;
void inc(int i) {while(i<=n) {tr[i]++;i+=i&-i;}}
int ask(int i) {
    int x=0;
    while(i) {x+=tr[i];i-=i&-i;}
    return x;
}
void dfs1(int i,int fa) {
    int j,k;
    siz[i]=1;b[i]=-ask(i);
    for(k=0;k<a[i].size();k++) if((j=a[i][k])!=fa) {
        dfs1(j,i);siz[i]+=siz[j];
    }
    x+=b[i]+=ask(i);inc(i);y-=siz[i]-1;
}
int main() {
    ……
    y=n*(n-1LL)/2;dfs1(1,0);
}
```
::::
## Part 2
再进行一次 dfs，求出每个起始点对应的 $x$ 和 $y$，并更新答案。考虑在起始点从 $i$ 变为其子节点 $j$ 时，这两个值如何变化。

对于 $x$，增加的点对必然由 $j$ 及其子树外一个小于 $j$ 的节点组成，这样的节点有 $j-1-b_j$ 个；而减少的点对由 $i$ 及其子树内一个小于 $i$ 的节点组成，有 $b_i$ 个。所以 $x$ 的值增加了 $j-1-b_j-b_i$。

对于 $y$，同理可得减少的点对有 $n-1$ 减去“$j$ 的子树大小”个，增加的点对有“$j$ 的子树大小”减 $1$ 个。
::::info[部分代码]
```
vector<int> a[500001];
int b[500001],siz[500001],deg[500001],n,mod=1000000007;
long long x,y,z=1,ans;
void dfs2(int i,int fa,long long x,long long y) {
    int j,k;
    ans=(ans+z*deg[i]%mod*(x+y%mod*500000004LL%mod))%mod;
    for(k=0;k<a[i].size();k++) if((j=a[i][k])!=fa)
        dfs2(j,i,x+j-1-b[j]-b[i],y+siz[j]*2-n);
}
int main() {
    ……
    dfs2(1,0,x,y);cout<<ans;
}
```
::::
::::success[AC 代码]
```
#include <iostream>
#include <vector>
using namespace std;
vector<int> a[500001];
int b[500001],siz[500001],deg[500001],tr[500001],n,mod=1000000007;
long long x,y,fact[500001],z=1,ans;
void inc(int i) {while(i<=n) {tr[i]++;i+=i&-i;}}
int ask(int i) {
    int x=0;
    while(i) {x+=tr[i];i-=i&-i;}
    return x;
}
void dfs1(int i,int fa) {
    int j,k;
    siz[i]=1;b[i]=-ask(i);
    for(k=0;k<a[i].size();k++) if((j=a[i][k])!=fa) {
        dfs1(j,i);siz[i]+=siz[j];
    }
    x+=b[i]+=ask(i);inc(i);y-=siz[i]-1;
}
void dfs2(int i,int fa,long long x,long long y) {
    int j,k;
    ans=(ans+z*deg[i]%mod*(x+y%mod*500000004LL%mod))%mod;
    for(k=0;k<a[i].size();k++) if((j=a[i][k])!=fa)
        dfs2(j,i,x+j-1-b[j]-b[i],y+siz[j]*2-n);
}
int main() {
    ios::sync_with_stdio(0);cin.tie(0);
    int i,u,v;
    cin>>n;fact[0]=1;
    for(i=1;i<=n;i++) fact[i]=fact[i-1]*i%mod;
    for(i=1;i<n;i++) {
        cin>>u>>v;deg[u]++;deg[v]++;
        a[u].push_back(v);a[v].push_back(u);
    }
    for(i=1;i<=n;i++) z=z*fact[deg[i]-1]%mod;
    y=n*(n-1LL)/2;dfs1(1,0);dfs2(1,0,x,y);cout<<ans;
    return 0;
}
```
[AC 记录](https://www.luogu.com.cn/record/281465926)。
