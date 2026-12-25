一个代码不到 $\text{1k}$ 的简单易懂实现。

考虑先最大化 $Q_1$。发现判定是否可以用 $\le k$ 的代价走到符文 $\ge Q_1$ 的点可以直接 dp，因此二分 $Q_1\ge mid$。

定义代价为魔力值，操作为唤醒石像。

定义点/子树 $u$ 的『第一符文』为使用剩余的所有代价，从 $u$ 出发第一个到的最大符文 $q$。如 $Q_1$ 为 $1$ 的第一符文。

定义点 $u$『可行』表示 $u$ 的第一符文 $\ge mid$。

令 $f_u$ 表示使 $u$ 可行需要的最小代价。

:::info[具体转移]
显然左儿子 $l$ 必须可行；对于右儿子 $r$，要么 $r$ 可行，要么花费 $w_u$ 强制向左。

因此有 $f_u\leftarrow f_l+\min(f_r,w_u)$。
:::

将 $k$ 减掉走到 $Q_1$ 需要的代价，即 $f_1$。

走到 $Q_1$ 后树变成了酱紫（紫色节点符文为 $Q_1$）：

![](https://cdn.luogu.com.cn/upload/image_hosting/0cqlihx7.webp)

---

考虑 $Q_2,Q_3,\dots,Q_n$。优先保证图中编号小的子树答案小。依次递归这些子树。

例如考虑子树 $3$。但递归前还需要两步：

步骤 $1$：

子树 $3$ 递归前蓝色区域的操作会对递归造成影响。（子树 $1,2,4$ 则对应相应的绿色区域）

考虑递归时，蓝色区域内的操作会新增，或者取消（新增的操作使原先的操作不必要），不可预测。所以我们**先取消所有蓝色区域的操作，让 $k$ 加回这一部分的代价**。

考虑计算加回的代价。Bob 走向 $Q_1$ 的路上经过 $v$，所以 $v$ 是可行的，所以 $f_u\leftarrow f_v+w$。$w$ 即选择操作 $u$ 或子树 $3$ 的节点，即蓝色区域的操作代价，即 $f_u-f_v$。

```cpp
k+=f[i>>1]-f[i];//u=i>>1,v=i
```

步骤 $2$：

取消操作时还需要确保 Bob 第一个符文仍然是 $Q_1$。考虑两种情况：

- 子树 $3$ 的第一符文 $>v$ 的第一符文：不操作 $u$，直接递归；
- 子树 $3$ 的第一符文 $<v$ 的第一符文：操作 $u$，减掉操作 $u$ 的代价后递归。

因为符文为排列，比较字典需等价于比较第一符文。**计算第一符文即可，无需用递归函数尝试判断情况。**

```cpp
if(gt(i^1)<s) k-=w[i>>1];//u=i>>1,子树 3 根节点=i^1,gt() 为二分求第一符文
```

~~你看关键代码就两行。~~

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll N=2e5+10;
ll f[N],w[N],q[N],g[N],t,n,k,c,h;
void dp(ll u){
    if(u>>n&1)
    {f[u]=q[u]>=c?0:k+1; return;}
    dp(u<<1),dp(u<<1|1);
    f[u]=f[u<<1]+min(w[u],f[u<<1|1]);
}
ll gt(ll u){//二分求第一符文
    ll l=1,r=1<<n,s;
    while(l<=r){
        c=l+r>>1; dp(u);
        f[u]<=k?(s=c,l=c+1):r=c-1;
    }
    return s;
}
void dfs(ll u){
    ll s=gt(u); c=s,dp(u),k-=f[u];//找 u 的第一符文
    printf("%lld ",c);//直接输出
    for(ll i=g[s];i!=u;i>>=1){
        k+=f[i>>1]-f[i];//取消操作
        if(gt(i^1)<s) k-=w[i>>1];//用第一符文判断情况
        dfs(i^1);//递归
    }
}
int main(){
    scanf("%lld",&t);
    while(t--){
        scanf("%lld%lld",&n,&k),h=0;
        for(ll i=1;i<1<<n;i++)
        scanf("%lld",&w[i]);
        for(ll i=1<<n;i<1<<n+1;i++)
        scanf("%lld",&q[i]),g[q[i]]=i;
        dfs(1),printf("\n");
    }
    return 0;
}

```
