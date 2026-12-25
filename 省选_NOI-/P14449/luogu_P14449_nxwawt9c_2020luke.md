通过手推可以发现合法的图一定能满足：在图中能找到一条链，使得每一个点到链的距离都 $\leq1$。

考虑这玩意得靠直觉，首先发现链一定可行，又想到题目的这个限制好像蛮强的因为怪物动的挺快；于是想在链上往外延申一些点考虑是否可行；发现延申超过一层就一定炸也就得出了这个结论。

考虑这个该如何维护。

设不在链上的结点为叶子节点，则所有叶子结点的度数都为 $1$，否则 $>1$ 的都为链上节点。我们只需要判断是否所有点相邻的 $d_v>1$ 的点的数量 $\leq2$，记这个数量为 $f_u$，则对于每个点都有 $f_u\leq2$。

发现如果一个图满足，那么它的任意一个子图也满足，说明有二分性，也就是可以双指针。

双指针加入和删除点的本质其实是加入和删除当前点所有的边。接下来模拟的过程比较抽象。

考虑双指针时加入每条边 $(u,v)$ 时，$d_u,d_v$ 都 $+1$。如果修改完此时 $d_u=2$ 就说明原来 $u$ 是叶子，将与 $u$ 相邻的点的 $f_{frm_u}\gets f_{frm_u}+1$ 计算贡献，如果 $d_v\geq2$ 就 $f_u$ 加贡献；对于 $d_v=2$ 同理。

考虑删边时 $d_u\gets d_u-1$，大致同理，考虑修改完 $d_u=1$，则说明变成了叶子节点 $f_{frm_u}\gets f_{frm_u}-1$。

只需要存下来此时有多少点 $f_i>2$ 然后双指针即可。

```cpp
#include <bits/stdc++.h>
using namespace std;
// #define int long long
#define LL long long
#define ULL unsigned long long
#define IL __int128
#define DB double
#define LD long double
#define SZ(x) (int)(x.size())
#define PII pair<int,int>
#define PLL pair<long long,long long>
#define fr first
#define sc second
#define popcnt __builtin_popcount
// #define mp make_pair
const int N=2e6+10,M=30;
const LL P=998244353;
int n,m,q,d[N],f[N],res[N],cnt=0,frm[N];
vector<int> g[N];
void Add(int x,int k) {
    cnt-=(f[x]>=3); f[x]+=k; cnt+=(f[x]>=3);
}
void Ins(int x,int v) {
    if ((++d[x])==2) Add(frm[x],1);
    frm[x]^=v;
    if (d[x]>=2) Add(v,1);
}
void Del(int x,int v) {
    if (d[x]>=2) Add(v,-1);
    frm[x]^=v;
    if ((--d[x])==1) Add(frm[x],-1);
}
int work() {
    cin>>n>>m>>q;
    for (int i=1,u,v;i<=m;i++) {
        cin>>u>>v;
        g[u].push_back(v); g[v].push_back(u);
    }
    for (int i=1,j=1;i<=n;i++) {
        for (auto v:g[i]) {
            if (v>i||v<j) continue;
            Ins(v,i); Ins(i,v);
        }
        while (j<=i&&cnt) {
            for (auto v:g[j]) {
                if (v>i||v<j) continue;
                Del(v,j); Del(j,v);
            } j++;
        }
        res[i]=j;
    }
    while (q--) {
        int l,r; cin>>l>>r;
        if (l>=res[r]) cout<<"Yes\n";
        else cout<<"No\n";
    }
    return 0;
}
signed main() {
    ios::sync_with_stdio(false); cin.tie(nullptr); cout.tie(nullptr);
    // init();
    // freopen("test.in", "r", stdin);
    // freopen("test.out", "w", stdout);
    int T=1;
    // cin>>T;
    while (T--) { work(); }
    return 0;
}
```
