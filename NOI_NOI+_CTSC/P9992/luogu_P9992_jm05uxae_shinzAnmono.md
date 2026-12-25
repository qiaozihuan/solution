我们将询问离线，挂在 $w_i$ 上，使用 DFS 求解。

设点 $u$ 的深度为 $dep_u$，点 $u$ 的子树中深度最大的点的深度为 $mdep_u$。

对于每个询问 $i$ 和点 $v$，分以下几种情况讨论：

1. $dep_v<dep_{w_i}$ 或 $dep_v>dep_{w_i}+d_i$，没贡献。
2. $mdep_v\leq dep_{w_i}+d_i$，贡献为 $mdep_v-dep_v+1$。
3. $mdep_v>dep_{w_i}+d_i$，贡献为 $dep_{w_i}+d_i-dep_v+1$。

我们使用树状数组进行 DFS，统计即可。具体步骤：

- 我们使用三个树状数组 $b_1,b_2,b_3$。
- $b_1$ 统计第 $2$ 种情况。
- $b_2,b_3$ 统计第 $3$ 种情况。

具体地，每次回溯时将 $[mdep_u+1,n]$ 这个区间的 $b_1$ 增加 $mdep_u-dep_u+1$，将 $[dep_u,mdep_u]$ 这个区间的 $b_2$ 增加 $dep_u-1$，将这个区间的 $b_3$ 增加 $1$。

令树状数组 $bit$ 在 $x$ 处查询到的值为 $bit(x)$，我们将询问的 $dep_{w_i}+d_i$ 设为 $dd$，那么他的答案 $res\gets b_1(dd)+b_3(dd)\times dd-b_2(dd)$。

这个时候我们会发现树状数组中原来的信息可能影响现在的求值，于是容斥掉即可。具体地，在刚进入 $u$ 的子树中将 $ans$ 设为当前 $res$ 的相反数。在统计完子树后，进行 $ans\gets ans+res$ 即可。

最后输出答案即可。

说几点注意事项：

- $dep_{w_i}+d_i$ 可能很大。
- 不开 long long 见祖宗。

```cpp
#include<iostream>
#include<algorithm>
using ll=long long;
const int sz=1e6+10;
int n,q;
struct BIT{
    ll sum[sz];
    int lowbit(int x){
        return x&-x;
    }
    void add(int p,int val){
        for(int i=p;i<=n;i+=lowbit(i))sum[i]+=val;
    }
    ll query(int p){
        ll res=0;
        for(int i=p;i>0;i-=lowbit(i))res+=sum[i];
        return res;
    }
}bit[3];
std::basic_string<int>graph[sz];
int dep[sz],mdep[sz];
void dfs(int u,int fau){
    mdep[u]=dep[u]=dep[fau]+1;
    for(int v:graph[u]){
        if(v==fau)continue;
        dfs(v,u);
        mdep[u]=std::max(mdep[u],mdep[v]);
    }
}
int d[sz];
ll ans[sz];
std::basic_string<int>query[sz];
void solveDFS(int u,int fau){
    for(int qq:query[u]){
        ll sum=bit[0].query(std::min(n,dep[u]+d[qq]));
        sum-=bit[1].query(std::min(n,dep[u]+d[qq]));
        sum+=bit[2].query(std::min(n,dep[u]+d[qq]))*(dep[u]+d[qq]);
        ans[qq]-=sum;
    }
    for(int v:graph[u])solveDFS(v,u);
    bit[0].add(mdep[u]+1,mdep[u]-dep[u]+1);
    bit[1].add(dep[u],dep[u]-1),bit[1].add(mdep[u]+1,1-dep[u]);
    bit[2].add(dep[u],1),bit[2].add(mdep[u]+1,-1);
    for(int qq:query[u]){
        ll sum=bit[0].query(std::min(n,dep[u]+d[qq]));
        sum-=bit[1].query(std::min(n,dep[u]+d[qq]));
        sum+=bit[2].query(std::min(n,dep[u]+d[qq]))*(dep[u]+d[qq]);
        ans[qq]+=sum;
    }
}
int main(){
    std::ios::sync_with_stdio(false);
    std::cin.tie(nullptr);
    std::cin>>n>>q;
    for(int i=2,f;i<=n;i++)
        std::cin>>f,graph[f]+=i;
    dfs(1,0);
    for(int i=1,w;i<=q;i++)
        std::cin>>w>>d[i],query[w]+=i;
    solveDFS(1,0);
    for(int i=1;i<=q;i++)std::cout<<ans[i]<<"\n";
    return 0;
}
```
