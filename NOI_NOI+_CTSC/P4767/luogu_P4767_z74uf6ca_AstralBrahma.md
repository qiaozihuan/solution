还是先考虑暴力嘛，不难想到说，我们可以去确定那些村庄要建立邮局，具体的，我们令 $dp_{i,k}$ 表示从 $1\sim i$ 最后一个邮局建在 $i$，然后总共建立了 $k$ 个邮局的距离和的最小值。

那么自然有 $dp_{i,k}=\min_{j<i} \{dp_{j,k-1}+w(j,i)\}$。其他的先不说，先考虑这个 $w(l,r)$ 如何求解。

比较显然，对于区间 $[l,r]$，由于两头都是有邮局的，那么肯定是取中间值的一个过程，具体的，我们找到了 $a_{mid}$ 之后，对于当前是否是奇数进行分类讨论一下，然后处理一下前缀和，那么左侧就是 $(mid-(l+1)+1)\times a_{mid}-(s_{mid}-s_l)=(mid-l)\times a_{mid}-(s_{mid}-s_l)$，右侧就是 $((r-1)-(mid+1)+1)\times a_r -(s_{r-1}-s_{mid})=(r-1-mid)\times a_r-(s_r-s_{mid})$，简单处理一下即可，如下：

:::info[Code]

```cpp
for (int j=1;j<=n;j++){
    int mid=j;
    for (int i=j+1;i<=n;i++){
        while (mid+1<i&&2*a[mid+1]<=a[j]+a[i])mid++;
        ll L=(s[mid]-s[j])-1ll*(mid-j)*a[j];
        ll R=1ll*(i-mid-1)*a[i]-(s[i-1]-s[mid]);
        w[j][i]=L+R;
    }
}
```

:::

然后考虑其他的部分。因为此时是和 $j$ 挂钩，而 $k$ 也只和 $k-1$ 挂钩，因此，此处我们考虑优化的话，只能对着 $j$ 做。考虑去固定 $k$，然后考虑后续有什么性质。

:::success[知识点：四边形不等式]{open}

此处介绍一个东西叫做**四边形不等式**，具体的，我们取 $p<q<r<s$，然后对于一个二元函数 $h(x,y)$，若有 $h(p,r)+h(q,s)\le h(p,s)+h(q,r)$，那么我们就称其有 Monge 性质。我们记录 $p(y)= \text{arg} \min_x h(x,y)$，那么有 $p(y)$ 关于 $y$ 单调不减。

也就是说，我们可以从 $y_1\le y_2$ 推出 $p(y_1)\le p(y_2)$。

:::

那么类似的，如果说我们固定 $k$，先不关注 $dp_{j,k-1}$，也就是说，我们去关注 $w(j,i)$，如果说满足上述的式子，那么就可以表明随着 $i$ 的增加，最优的 $j$ 一定是单调不减的。形式化的就是记录 $P(i)=\text{arg} \min_j w(j,i)$，然后在固定 $k$ 的时候，$P(i)$ 是随着 $i$ 的增加而单调不减的。

那么现在的问题就是考虑如何证明。同样的，取 $p<q<r<s$，然后我们要证明的是 $w(p,r)+w(q,s)\le w(p,s)+w(q,r)$，稍微调换一下顺序，有 $w(p,r)-w(q,r)\le w(p,s)-w(q,s)$，我们不妨设 $F(i)=w(p,i)-w(q,i)$，那么原式就会变成证明 $F(r) \le F(s)$，也就是说要证明 $F(i)$ 这个函数单调不降。

考虑如何证明。貌似可以画图然后分类讨论来做。思考一下 $F(i)$ 这个函数的含义，很显然是我们放弃距离较近的一个村庄 $q$ 而去选择一个较远的村庄 $p$ 所需要付出的代价。如果可以证明在 $p,q$ 固定的情况下，随着 $i$ 的增加，这个差距会单调不减，那么就可以说明最原始的单调性。

考虑一个具体的村庄 $t$ 对答案的贡献，他其实有两个大类，我们先考虑第一个：

- 首先是 $t\in (q,i)$，然后无论左侧是 $p$ 还是 $q$，我们都会去 $i$，这种对答案的贡献就是 $0$，因为没有变化。

- 然后就是 $t\in (q,i)$，当当前的区间是 $(q,i)$ 的时候，我们去 $q$，当当前区间是 $(p,i)$ 的时候，我们回去 $i$，那么此时对答案的贡献就是 $(a_i-a_t)-(a_t-a_q)=a_i-2a_t+a_q$，很显然，在固定 $t$ 的时候，是随着 $i$ 的增加而增加的。

- 最后就是 $t\in (q,i)$，然后两次都选择左侧的邮局，所以说贡献就是 $a_t-a_p-(a_t-a_q)=a_q-a_p$ 是个定值。

不难发现对于这种情况，$F(i)$ 肯定是随着 $i$ 的增加而单调不减的。

还有一种情况就是 $t\in (p,q)$ 的，很显然，第一次肯定是选择 $q$，那么贡献就是一个定值，记录为 $o$，考虑第二次，要选择的是 $\min (a_i-a_t,a_t-a_p)$，那么整体的贡献就是 $\min(a_i-a_t,a_t-a_p)-o$，很显然，是随着 $i$ 的增大而单调不减的。

那么就可以说明 $F(i)$ 是随着 $i$ 的增加单调不减的，那么就可以说明在固定 $k$ 的时候，$P(i)$ 是随着 $i$ 的单调不减的。

但是我们现在是只做完了和 $w(l,r)$ 相关的，原本是还有个 $dp_{j,k-1}$。考虑观察。现在是有 $w(p,r)-w(q,r)\le w(p,s)-w(q,s)$ 的，有个观察，我们令 $L(j,i)=dp_{j,k-1}+w(j,i)$ 注意到 $dp_{j,k-1}$ 只和 $j$ 有关，那么我们完全可以在不等式的两侧同时加上 $dp_{p,k-1}+dp_{q,k-1}$，那么就有 $L(p,r)-L(q,r)\le L(p,s)-L(q,s)$。然后对应的单调性也就有了。

那么我们现在就是可以预见性的，在 $k$ 一定的前提下，随着 $i$ 的增加，$j$ 一定是单调不减的，也就是把 $i$ 给划分出了很多个区间，然后每个区间是一个 $j$ 且是单调递增的。

那么就可以考虑一种分治的做法。具体的，我们知道一个区间 $[l,r]$ 的对应的 $j$ 是落在 $[L,R]$ 的。那么我们可以求其中间值 $mid$，然后暴力求出来 $mid$ 对应的 $j_{mid}$，那么有 $[l,mid-1]$ 应该是落在 $[L,j_{mid}]$ 的，$[mid+1,r]$ 应该是落在 $[j_{mid},R]$ 的，然后递归下去处理即可。

整体的大小就是 $n\log n$ 级别的，最外层再枚举一个 $k$，整体的时间复杂度就是 $\cal O(n^2 \log n)$ 的。代码如下：

:::info[Code]

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int MAXN=3e3+10;
const ll INF=4e18;

int n,P,a[MAXN],s[MAXN],w[MAXN][MAXN];
ll f[MAXN],g[MAXN];
namespace yixing{
    inline void solve(int l,int r,int L,int R){
        if (l>r)return;
        int mid=(l+r)>>1,pos=-1;
        g[mid]=INF;
        for (int j=L;j<=min(mid-1,R);j++){
            ll val=f[j]+w[j][mid];
            if (val<g[mid])g[mid]=val,pos=j;
        }
        solve(l,mid-1,L,pos);
        solve(mid+1,r,pos,R);
    }
    inline void Main(){
        cin>>n>>P;
        for (int i=1;i<=n;i++)cin>>a[i];
        sort(a+1,a+1+n);
        for (int i=1;i<=n;i++)s[i]=s[i-1]+a[i];
        for (int j=1;j<=n;j++){
            int mid=j;
            for (int i=j+1;i<=n;i++){
                while (mid+1<i&&2*a[mid+1]<=a[j]+a[i])mid++;
                ll L=(s[mid]-s[j])-1ll*(mid-j)*a[j];
                ll R=1ll*(i-mid-1)*a[i]-(s[i-1]-s[mid]);
                w[j][i]=L+R;
            }
        }
        for (int i=1;i<=n;i++)f[i]=1ll*(i-1)*a[i]-s[i-1];
        for (int k=2;k<=P;k++){
            for (int i=1;i<=n;i++)g[i]=INF;
            solve(k,n,k-1,n-1);
            for (int i=1;i<=n;i++)f[i]=g[i];
        }
        ll ans=INF;
        for (int i=P;i<=n;i++){
            ll R=(s[n]-s[i])-1ll*(n-i)*a[i];
            ans=min(ans,f[i]+R);
        }
        cout<<ans<<"\n";
    }
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    yixing::Main();
    return 0;
}
```

:::
