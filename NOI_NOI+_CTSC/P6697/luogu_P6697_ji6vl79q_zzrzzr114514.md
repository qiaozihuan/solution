# [BOI2020 D2T2] 村庄 / Village 题解

## 题意

给定一棵有 $n$ 个节点的树，设 $\operatorname{dis}(u,v)$ 为节点 $u$ 和节点 $v$ 间的距离，你需要求出两个排列 $p_{min}$ 和 $p_{max}$ 满足 $\forall i, p_{min}(i) \not= i, p_{max}(i) \not= i$，且 $\sum\limits_{i=1}^n \operatorname{dis}(i,p_{min}(i))$ 最小，$\sum\limits_{i=1}^n \operatorname{dis}(i,p_{max}(i))$ 最大。

## 对于距离和最小部分的解法

考虑将移动节点转化为交换一条边两端的节点，那么每次交换就会对答案产生 $2$ 的贡献。那么求距离和的最小值也就相当于求交换次数的最小值。

考虑使用贪心。假设现在位于节点 $u$，节点 $v$ 的子树内除了节点 $v$ 都已经做好了，正在考虑是否需要将 $u$ 和 $v$ 互换。

若 $p_{min}(v) = v$，那么肯定要换，因为这次不换 $v$ 以后也换不了。

若 $p_{min}(v) \not= v$，考虑节点 $u$ 在以后能不能被换。假设 $u$ 不是根节点，那么将 $u$ 与其父节点交换与本次交换相比不劣，所以不换。若 $u$ 是根节点，那么先将其它子节点考虑完，若 $p_{min}(u) = u$ 的话就随便选一个子节点交换即可。

:::info[参考实现]

```cpp
int r_min=0;
vector<int> p_min(n+1);
iota(p_min.begin(),p_min.end(),0);
auto dfs=[&](auto&& self,int u,int f) -> void
{
    for(int v:gra[u])
    {
        if(v==f) continue;
        self(self,v,u);
        if(p_min[v]==v)
        {
            swap(p_min[v],p_min[u]);
            r_min+=2;
        }
    }
};
dfs(dfs,1,0);
if(p_min[1]==1)
{
    swap(p_min[1],p_min[gra[1][0]]);
    r_min+=2;
}

```

:::

## 对于距离和最大部分的解法

首先考虑确定答案上界。对于一条边，假设其一边大小为 $siz$，那么另一边大小为 $n-siz$。那么这条边最多交换 $\min(siz,n-siz)$ 次。考虑能否达到这个上界。

节点 $u$ 上面的边交换了几次就相当于 $u$ 的子树内有几个节点在操作后不在 $u$ 的子树内。为了取到上界，需要找到一种方案，使得原来在 $u$ 的子树内的节点在移动后恰好有 $siz - \min(siz,n-siz) = \max(0,siz \times 2 - n)$ 个节点还在 $u$ 的子树内。

看到这个 $\max(0,siz \times 2 - n)$，考虑这个东西是怎么来的。

若 $\max(0,siz \times 2 - n) = 0$，那么说明 $siz \le \left\lfloor \dfrac{n}{2}\right\rfloor$，也就是说所有 $u$ 的子树内的节点都被换出去了，原来节点的集合和新的节点的集合不交。

若 $\max(0,siz \times 2 - n) = siz \times 2 - n$，那么说明 $siz > \left\lfloor \dfrac{n}{2}\right\rfloor$。因为原来节点的集合和新的节点的集合大小之和为 $siz \times 2$，且答案为 $siz \times 2 - n$，那么说明原来节点的集合和新的节点的集合之并覆盖了所有节点。

直接考虑比较困难，可以将问题转化到 dfs 序上。也就是我们希望找到一种映射方式使得 $[dfn_u,dfn_u+siz_u)$ 所映射到的部分满足上面的条件。先考虑一些简单的映射方式，如循环移动。假设循环右移了 $d$ 次。

如果需要满足第一个条件，那么移动的距离至少为 $siz$，至多为 $n-siz$。因为 $siz \le \left\lfloor \dfrac{n}{2}\right\rfloor$，所以 $\left\lfloor \dfrac{n}{2}\right\rfloor \le d \le n - \left\lfloor \dfrac{n}{2}\right\rfloor$。

如果需要满足第二个条件，那么移动的距离至少为 $n-siz$，至多为 $siz$。因为 $siz > \left\lfloor \dfrac{n}{2}\right\rfloor$，所以 $n - \left\lfloor \dfrac{n}{2}\right\rfloor -1 \le d \le \left\lfloor \dfrac{n}{2}\right\rfloor +1$。

可以发现当 $d = \left\lfloor \dfrac{n}{2}\right\rfloor$ 时，上面两个条件都满足，所以直接映射即可。

:::info[参考实现]

```cpp
ll r_max=0;
vector<int> p_max(n+1);
vector<int> dfn(n+1);
vector<int> idx(n);
int tim=-1;
auto dfs=[&](auto&& self,int u,int f) -> int
{
    dfn[u]=++tim;
    idx[tim]=u;
    int sizu=1;
    for(int v:gra[u])
    {
        if(v==f) continue;
        int sizv=self(self,v,u);
        sizu+=sizv;
        r_max+=min(sizv,n-sizv)<<1;
    }
    return sizu;
};
dfs(dfs,1,0);
for(int i=1;i<=n;++i)
    p_max[i]=idx[(dfn[i]+(n>>1))%n];

```

:::
