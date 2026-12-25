> [题目传送门](https://www.luogu.com.cn/problem/P9527)
> 树上问题，ad-hoc。

## 题意

维护一棵带点权的树，一次修改会将距离点 $X$ 不超过 $D$ 的所有点乘上 $W$。单点查询。注意 $D\le40$。

## 题目

方法与题解区的略有不同，但本质相同，是另一种思维路径。

肯定要利用 $D\le40$ 针对其可以设计出一种搜寻修改标记的方法。

设修改标记 $f_{x,d}$ 表示将距离点 $X$ 不超过 $D$ 的所有点都乘上 $f_{x,d}$。

修改是一圈一圈覆盖开的，但是我们没有必要全部打上修改标记。

很容易想到对于一次修改只给它的祖先打上标记。对于标记 $f_{x,d}$，对它的父亲打上 $f_{fa_x,d-1}$，再递归下去修改，复杂度 $O(D)$。

对于查询，我们只需要从一个点往上最多跳 $40$ 次，就能找到所有的标记。如果跳的次数 $p$ 要小于等于标记的 $d$，那么就可以算上。

如图，显然**不会漏贡献**，下面我们都记蓝色是修改，红色是查询。

![](https://cdn.luogu.com.cn/upload/image_hosting/eivzzqk5.png)

---

接下来的问题就是往上跳的过程中可能会多次计算一次修改的贡献，导致**计算重复**。

这里我发现了一个重要性质，可以想象修改和查询是同时往上跳的，那么我们会发现 $p$ 会不断 $+1$，$d$ 会不断 $-1$，每次 $p$ 和 $d$ 的差值会 $-2$，所以只需令在 $p=d$ 或 $p+1=d$ 时才计算贡献就行，由于每次差值是 $-2$ 的，所以可能会刚好差 $1$，这样就**不重不漏**了。

如图，对应两种情况：

![](https://cdn.luogu.com.cn/upload/image_hosting/zonpgbyn.png)

---

最后的问题就是如果跳到根节点时 $d>0$ 怎么办？我当时唐了很久，觉得这样我的方法假了。但是实际上很简单，由于根节点上面没有节点了，所以不用管计算重复的问题，直接全部截留在根节点，给 $d' \in [0,d]$ 全部打上标记就行了。还有一种方法就是在根节点上方建立 $40$ 个虚拟节点，不过没必要。 

## 代码

```cpp
#include <bits/stdc++.h>
#define int long long
#define eb emplace_back

using namespace std;
const int N=2e5+5;
const int D=45;

int n,l,q;
int h[N],fa[N],f[N][D];
vector<int> e[N];

void dfs(int u,int da){
    fa[u]=da;
    for(auto v:e[u]) if(v!=da) dfs(v,u);
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    cin>>n>>l;
    for(int i=1,u,v;i<n;i++) cin>>u>>v,e[u].eb(v),e[v].eb(u);
    for(int i=1;i<=n;i++) cin>>h[i];
    for(int i=1;i<=n;i++) 
        for(int j=0;j<D;j++) f[i][j]=1; 
    dfs(1,1);

    cin>>q;
    while(q--){
        int op,x,d,w;
        cin>>op>>x;
        if(op==1){
            cin>>d>>w;
            while(d>=0&&x!=1){
                f[x][d]=f[x][d]*w%l;
                d--;
                x=fa[x];
            }
            if(x==1) for(int i=0;i<=d;i++) f[1][i]=f[1][i]*w%l;
        }else{
            int d=0;
            int ans=h[x];
            while(d<=40&&x!=1){
                ans=ans*f[x][d]%l*f[x][d+1]%l;
                x=fa[x];
                d++;
            }
            if(x==1) ans=ans*f[1][d]%l; 
            cout<<ans<<"\n";
        }
    }
    return 0;
}
```

> 题外话：糖丸了，蓝题想了一个晚上，一直在想标记到根节点的时候怎么办。。。
