#### [P7595 「EZEC-8」猜树](https://www.luogu.com.cn/problem/P7595)

这个限制给的很松，随便做了。

首先对所有点 $u$ 跑一遍 $\operatorname{qry1}(1,u)$ 是比较自然的，可以得出所有点的深度。

考虑两种操作找儿子节点的代价：

- 操作 1 对 $dep_i$ 点与 $dep_{i+1}$ 点两两查询，距离为 $1$ 的即为儿子节点，代价为 $dep_i\times dep_{i+1}$。
- 操作 2 对每个点 $u$ 查询子树，子树中深度为 $dep_u+1$ 的节点即为儿子节点，代价为 $\mathcal O(n)$。

两者可以事先计算，取较小项。是根号分治的形式，查询次数 $\mathcal O(n\sqrt n)$。

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=2100;
vector<int> dep[N];
int qry1(int u,int v){
    printf("? 1 %d %d\n",u,v);
    fflush(stdout);
    int res=0;
    scanf("%d",&res);
    return res;
}
vector<int> qry2(int u){
    printf("? 2 %d\n",u);
    fflush(stdout);
    int m=0;
    scanf("%d",&m);
    vector<int> res;
    for (int i=1;i<=m;i++){
        int x;
        scanf("%d",&x);
        res.push_back(x);
    }
    return res;
}
int fa[N],sum[N];
int main(){
    int n;
    scanf("%d",&n);
    int mx=0;
    for (int i=2;i<=n;i++){
        int t=qry1(1,i);
        if (t==1) fa[i]=1;
        dep[t].push_back(i);
        mx=max(mx,t);
    }
    for (int i=mx-1;i>=1;i--) sum[i]=sum[i+1]+dep[i].size();
    for (int i=1;i<mx;i++){
        if (dep[i].size()*dep[i+1].size()<sum[i]){
            for (auto u : dep[i]){
                for (auto v : dep[i+1]){
                    if (qry1(u,v)==1) fa[v]=u;
                }
            }
        }
        else {
            for (auto u : dep[i]){
                vector<int> t=qry2(u);
                vector<bool> vis(n+1);
                for (auto v : dep[i+1]) vis[v]=1;
                for (auto v : t){
                    if (vis[v]) fa[v]=u;
                }
            }
        }
    }
    printf("! ");
    for (int i=2;i<=n;i++) printf("%d ",fa[i]);
    printf("\n");
    return 0;
}
```
:::

#### [P7597 「EZEC-8」猜树 加强版](https://www.luogu.com.cn/problem/P7597)

首先求出所有点的深度。

通过操作 2 可以得到一棵子树内的节点，通过深度可以得到子树根的儿子，对于每个节点求一次即可得到答案，但是查询次数是 $\mathcal O(n^2)$ 的。

发现已知节点 $u$ 的子树，节点 $\{son_u\}\setminus v$ 的子树，可以得到节点 $v$ 的子树，因此对于每个节点可以省去一次操作 2 查询，应该省去哪一个儿子的子树？操作 2 的代价与子树大小相关，因此省去重儿子，类似于 dsu on tree，查询次数是 $\mathcal O(n\log n)$ 的。

如何找到重儿子？在子树中随机找 $k$ 个点，最多点的子树就当作重儿子，事实上 $k=1$ 是最优的，原因是 $k$ 大了会带来若干倍 $n$ 次的查询 1，并且这个东西很难卡，想要拉开选错的差距需要使得重儿子与轻儿子差距尽可能大，但相应的选对的概率也增大了，期望一下就对了。

查询次数期望 $\mathcal O(n\log n)$，代码中能凹的基本都凹了，有一些操作 1 的常数意义不大就没管了，洗把脸多交几发可以过。

:::success[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=5100;
mt19937 rrng(random_device{}());
vector<int> dep[N],son[N];
int fa[N],dp[N];
int rng(int l,int r){
    return rrng()%(r-l+1)+l;
}
int qry1(int u,int v){
    printf("? 1 %d %d\n",u,v);
    fflush(stdout);
    int res=0;
    scanf("%d",&res);
    return res;
}
void qry2(int u){
    printf("? 2 %d\n",u);
    fflush(stdout);
    int m=0;
    scanf("%d",&m);
    for (int i=1;i<=m;i++){
        int x;
        scanf("%d",&x);
        son[u].push_back(x);
    }
}
int main(){
    int n;
    scanf("%d",&n);
    for (int i=2;i<=n;i++){
        int t=qry1(1,i);
        dep[t+1].push_back(i);
        dp[i]=t+1;
    }
    dp[1]=1;
    dep[1].push_back(1);
    qry2(1);
    for (int d=1;d<=n;d++){
        for (auto u : dep[d]){
            if (son[u].size()==1) continue;
            random_shuffle(son[u].begin(),son[u].end());
            int v=son[u][rng(0,son[u].size()-1)];
            while (v==u) v=son[u][rng(0,son[u].size()-1)];
            vector<bool> vis(n);
            int hvy=0;
            for (auto sn : son[u]){
                if (dp[sn]!=dp[u]+1) continue;
                fa[sn]=u;
                if (!hvy and (sn==v or qry1(sn,v)==dp[v]-dp[u]-1)){
                    hvy=sn;
                    continue;
                }
                qry2(sn);
                for (auto k : son[sn]) vis[k]=1;
            }
            fa[hvy]=u;
            vis[u]=1;
            for (auto sn : son[u]){
                if (!vis[sn]) son[hvy].push_back(sn);
            }
        }
    }
    printf("! ");
    for (int i=2;i<=n;i++) printf("%d ",fa[i]);
    printf("\n");
    return 0;
}
```
:::
