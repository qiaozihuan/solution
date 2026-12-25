# 题解

注意到原问题等价于不存在长度为 $3$ 的递减子序列。

:::info[证明（其实是经典结论了）]
称不存在长度为 $3$ 的递减子序列为“性质 A”。

考虑 $\sum(p_i-i)=0$，所以

$$\sum|p_i-i|=2\sum_{p_i>i}(p_i-i)$$

原始要求 $\operatorname{Inv}(p)=\sum_{p_i>i}(p_i-i)$，令右式为 $S$。

对每个位置 $i$ 定义 $r_i=\#\{j>i:p_j<p_i\}$，也就是 $(i,j)$ 状物的逆序对数量，则 $\operatorname{Inv}(p)=\sum r_i$。

+ 总有 $\operatorname{Inv}(p) \ge S$。

对于 $p_i>i$ 的位置 $i$，考虑 $\{1,2,\dots,p_i-1\}$ 这些值，它们最多在 $[1,i)$ 出现 $i-1$ 次，故最少在 $(i,n]$ 出现 $p_i-i$ 次。则 $r_i \ge p_i-i$，所以得证。

+ 考虑取等条件。

这要求：

> 对于 $p_i>i$ 的位置，$[1,i)$ 所有值 $<p_i$；
>
> 对于 $p_i \le i$ 的位置，$r_i=0$。

那么这个条件有什么用呢？

+ 能推出性质 A 成立。

假设性质 A 不成立，即存在 $i<j<k$ 使得 $p_i>p_j>p_k$。

若 $p_j \le j$，则 $r_j>0$ 矛盾；

若 $p_j>j$，则 $p_i >p_j$ 矛盾。

综上假设不成立，性质 A 成立。

+ 性质 A 能推出取等条件。

对于 $p_i \le i$ 的位置，要证明 $r_i=0$。

> 反证法，如果有 $v<p_i$ 的值放到了 $i$ 位置的后面，那么 $[1,p_i)$ 的值只剩下 $p_i-2 \le i-2$ 个，不能填满 $[1,i)$，故存在 $x \in [1,i)$ 和 $i$ 构成逆序对，性质 A 不成立。

对于 $p_i > i$ 的位置，要证明 $[1,i)$ 的值 $<p_i$。

> 由于 $<p_i$ 的数有 $p_i-1 > i-1$ 个，根据鸽巢原理，$(i,n]$ 一定存在一个 $<p_i$ 的数。而性质 A 成立，故不存在以 $i$ 结尾的逆序对，得证。
:::

考虑我们每步的操作：

+ 放一个前缀最大值；
+ 放一个当前未加入的数中，最小的值。

不难证明，除此之外的操作均非法。

我们将上面的逐位填数过程，转化到坐标系中：

+ $x$ 轴：表示当前已经确定的**排列长度**；
+ $y$ 轴：表示当前排列中出现的**最大值**。

在这个网格中：

+ 向右走一步 $(+1,0)$：填入一个位置；
+ 向上走一步 $(0,+1)$：解锁一个更大的数。

限制条件是，填入的数字个数 $x$ 不能超过最大值 $y$（鸽巢原理可证），是很典型的卡特兰数网格模型。

考虑原题给定了一个前缀，我们不妨先走到前缀对应的状态 $(k,\text{mx})$，也就是求 $(k,\text{mx}) \to (n,n)$ 的方案数（全程 $x \ge y$）。

先考虑总方案数，是 $\binom{(n-k)+(n-\text{mx})}{n-\text{mx}} = \binom{2n-k-\text{mx}}{n-\text{mx}}$ 的。

再考虑不合法方案数，将路径第一次触碰 $y=x-1$ 之前部分沿该直线翻折，发现等价于 $(\text{mx}+1,k-1)$ 走到 $(n,n)$，这是个双射，具体可以看[oi-wiki类似知识讲解](https://oi-wiki.org/math/combinatorics/catalan/#%E5%BA%94%E7%94%A8)。

所以不合法方案数 $\binom{(n-k+1)+(n-\text{mx}-1)}{n-\text{mx}-1} = \binom{2n-k-\text{mx}}{n-\text{mx}-1}$。

答案是 $\binom{2n-k-\text{mx}}{n-\text{mx}} - \binom{2n-k-\text{mx}}{n-\text{mx}-1}$，如果你愿意的话可以提取一下公因式得到

$$f_{k,\text{mx}}=\dfrac{\text{mx}-k+1}{n-k+1} \binom{2n-k-\text{mx}}{n-\text{mx}}$$

另外记得判一下 $A$ 序列是否存在长度为 $3$ 的递减子序列。

:::success[code，可参考]
```cpp
bool check(){
    Mn[k+1]=n+1;
    for(int i=1;i<=k;i++)Mx[i]=max(Mx[i-1],a[i]);
    for(int i=k;i;i--)Mn[i]=min(Mn[i+1],a[i]);
    for(int j=2;j<k;j++)
        if(Mx[j-1]>a[j]&&a[j]>Mn[j+1])return 0;
    return 1;
}

ll C(int n,int m){
    if(n<m||n<0||m<0)return 0;
    return fac[n]*invfac[m]%p*invfac[n-m]%p;
}

int main(){
    cin.tie(0)->sync_with_stdio(false);
    cin>>n>>k;init(n<<1);
    for(int i=1;i<=k;i++){
        cin>>a[i];
        mx=max(a[i],mx);
    }
    if(!check()){cout<<0;exit(0);}
    cout<<C(2*n-k-mx,n-mx)%p*(mx-k+1)%p*qp(n-k+1,p-2)%p;
}
```
:::

# bonus

如果你是你的话你会发现这道题是 [P4769](https://www.luogu.com.cn/problem/P4769) 的弱化版。那道题是求字典序 $> A$（其中 $A$ 为给定排列）的排列中有多少合法排列。

![](https://cdn.luogu.com.cn/upload/image_hosting/yiwlyrc5.png)

（可是我觉得很神圣啊）

我们可以枚举第一位大于 $A$ 的位置，假设是 $p$，则前 $p-1$ 位和 $A$ 相同，而第 $p$ 位 $>A_p$，后面不设限制。

我们根据这道题轻松写出答案为

$$\sum_{p}\sum\limits_{v>A_p} \delta(v,p)f_{p,\max(A_1,A_2,\dots,A_{p-1},v)}$$

其中 $\delta(v,p)$ 表示第 $p$ 位能不能填 $v$，实际上等价于满足以下两个之一：

+ $v>\max(A_1,A_2,\dots,A_{p-1})$；
+ $v$ 是未在 $[1,p)$ 前缀出现的最小值。

最小值单独拿出来处理即可。注意：这一项存在当且仅当该最小值在 $(A_p,\text{mx})$ 之间，并且 $p>1$。

考虑第一项的贡献，记 $\text{mx}=\max(A_1,A_2,\dots,A_{p-1},A_p)$，则要求

$$\sum_{i=\text{mx}+1}^n f_{p,i}$$

这个东西看上去很困难，但我们发现

$$f_{i,j}=\sum\limits_{k=j}^n f_{i+1,k}$$

所以我们要求的就是单点 $f_{p-1,\text{mx}+1}$ 了，惊不惊喜？

:::success[code，并非本题]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;

const int N=600005,p=998244353;
int n;
bitset<N>vis;
ll fac[N<<1],invfac[N<<1];

ll qp(ll a,int b){
    ll ret=1;
    for(;b;b>>=1,(a*=a)%=p)
        if(b&1)(ret*=a)%=p;
    return ret;
}

void init(int n){
    fac[0]=fac[1]=invfac[0]=1;
    for(int i=2;i<=n;i++)
        fac[i]=fac[i-1]*i%p;
    invfac[n]=qp(fac[n],p-2);
    for(int i=n-1;i;i--)
        invfac[i]=invfac[i+1]*(i+1)%p;
}

ll C(int n,int m){
    if(n<m||n<0||m<0)return 0;
    return fac[n]*invfac[m]%p*invfac[n-m]%p;
}

ll f(int k,int mx){
    return C(2*n-k-mx,n-mx)%p*(mx-k+1)%p*qp(n-k+1,p-2)%p;
}

void add(ll&x,ll y){
    x=x+y>=p?x+y-p:x+y;
}

void solve(){
    cin>>n;vis.reset();
    int mx=0,mn=1;ll ans=0;
    bool flag=0;
    for(int i=1,x;i<=n;i++){
        while(vis[mn])mn++;
        cin>>x;if(flag)continue;
        if(mx>x&&x>mn)flag=1;
        mx=max(mx,x);vis[x]=1;
        if(mn>x&&mn<mx)add(ans,f(i,mx));
        add(ans,f(i-1,mx+1));
    }
    cout<<ans<<'\n';
}

int main(){
    cin.tie(0)->sync_with_stdio(false);
    int T;cin>>T;init(1.2e6);
    while(T--)solve();
}
```
:::
