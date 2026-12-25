## 做法

先尝试思考一些性质，发现 $a$ 最大的点 $u$ 对应的答案就是自身。

发现此时把点 $u$ 与 $u$ 的父亲合并成一个点做是不劣的，因此，我们可以得到以下做法：

我们维护若干联通块，初始每一个连通块只包含自己。每次选取平均权值最大的联通块，设这个联通块深度最小的点为 $rt$，可以得出 $ans_{rt}$ 为当前的平均权值，然后，合并 $rt$ 和 $fa(rt)$ 所属的联通块（$fa(rt)$ 表示 $u$ 的父亲）。

使用并查集和优先队列维护，复杂度 $O(n\log n)$。

:::info[这里面的东西与题解无关，如果你有兴趣可以点开]{}

讲述一下 vp 时是怎么做这一个题的。

发现求一个点可以直接二分 + 分数规划 + DP 解决。

然而我读漏了一个限制：`以 u 为根`。

所以我得出了一个神秘的想法，大概是先 $\times 10^6$ 把二分的东西变为整数，然后整体维护 $f_{i,j}$ 表示考虑 $i$ 的子树二分的值为 $j$ 的结果。

$f_i$ 可以被表示成一个和 $j$ 有关的分段一次函数，可以使用权值线段树维护差分。

但这个 DP 貌似不好做换根。

事实上，上面提到的 DP 应该是可以解决原问题的（但貌似开不下这么多的空间），如果担心空间问题可以使用平衡树 + 启发式合并维护。

如果有时间可以尝试实现一下这一个想法。

:::

## 代码

```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define mk make_pair
#define fi first
#define se second
#define double long double
#define GT(a,b) get<b>(a)
using namespace std;
const int N=2e5+10;
int n;int a[N],fa[N],siz[N];bool vis[N];double ans[N],val[N];
int pr[N];int fd(int x){return (pr[x]==x)?(x):(pr[x]=fd(pr[x]));}
void slv(){
    cin>>n;
    for(int i=2;i<=n;i++) cin>>fa[i];
    for(int i=1;i<=n;i++) cin>>a[i];
    priority_queue<pair<double,int>> pq;
    for(int i=1;i<=n;i++) pq.emplace(a[i],i),val[i]=a[i],pr[i]=i,siz[i]=1;
    while(!pq.empty()){
        pair<double,int> it=pq.top();pq.pop();
        int id=it.se;if(vis[id]) continue;vis[id]=1;
        ans[id]=it.fi;int par=fd(fa[id]);pr[id]=par;
        val[par]=(val[par]*siz[par]+val[id]*siz[id])/(siz[par]+siz[id]);
        siz[par]=siz[par]+siz[id];pq.emplace(val[par],par);
    }for(int i=1;i<=n;i++) cout<<fixed<<setprecision(10)<<ans[i]<<'\n';
}
int main(){
    //freopen("1.in","r",stdin);
    //freopen("1.out","w",stdout);
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    int t=1;//cin>>t;
    while(t--) slv();
    cerr<<clock()*1.0/CLOCKS_PER_SEC<<endl;
    return 0;
}
```
