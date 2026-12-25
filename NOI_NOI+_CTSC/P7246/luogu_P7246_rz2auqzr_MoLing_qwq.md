题意：一棵树，$n$ 个点，点有自然数点权 $a_i$。每次可以选择一条树上简单路径，将路径上的点的点权减 $1$。求最小操作次数。$n\le 3\times 10^6$，$a_i\le 10^9$。

不妨 $1$ 为根。考虑差分。令 $fa_i$ 为点 $i$ 的父亲（$fa_1=0$），$S_i$ 为点 $i$ 的儿子所成集合（$S_0=\{1\}$）。令

$$
b_i=a_i-\sum_{j\in S_i}a_j
$$

此时，树链 $u\sim v$ 的点权 $a_i$ 减 $1$，化为两种操作（不妨 $u$ 的深度不超过 $v$）：

1. $u$ 是 $v$ 的祖先：$b_v\gets b_v+1$，$b_{fa_u}\gets b_{fa_u}-1$；
2. $u,v$ 无祖先-后代关系：令 $c=\operatorname{LCA}(u,v)$，$b_u\gets b_u+1$，$b_v\gets b_v+1$，$b_c\gets b_c-1$，$b_{fa_c}\gets b_{fa_c}-1$。

感性理解，操作就是，在树上按照一定限制放置 $1/2$ 个 $+1$ 和 $-1$，目标是用尽量少的操作次数，给点 $i$ 放置 $b_i$ 个 $+1$（$b_i\ge 0$）或 $-b_i$ 个 $-1$（$b_i\lt 0$）。我们当然希望一次操作放置 $2$ 个了。下面进行严谨的推导：

- 引理 $1$：在一个结点同时放置 $+1$ 和 $-1$ 以消除，是没有意义的。

考虑如果操作 $1$ 放置的 $-1$ 与一个 $+1$ 消除了，就可以将操作 $1$ 的链与上方提供 $+1$ 的链合并，操作次数减少。

若操作 $2$ 放置的 $-1$ 与某个 $+1$ 消除了，把操作 $2$ 看成 $u\to c$ 和 $v\to s$（$s$ 是 $v\to c$ 路径上 $c$ 的儿子）两条链，其中一条与提供 $+1$ 的链合并，操作次数不变。引理 $1$ 证毕。

递归地放置子树内的 $+1$ 和 $-1$，在递归到某点时，处理路径 $\operatorname{LCA}$ 为该点的路径放置的数。可以看到，若 $b_i<0$，则点 $i$ 放置的 $-1$ 只能在点 $i$ 处处理掉。我们有以下贪心原则：

- 前提：若 $b_i<0$，保证放置好 $i$ 点的 $-1$；
- 首要目标：在点 $i$ 处进行尽量多的操作 $2$。

我们先实现这个贪心算法。可以看见，递归过程中，一个点处理完毕时，我们只关心子树内还有多少 $+1$ 未放置。我们边递归边统计答案。

设点 $i$ 的儿子传上来的，仍需放置的 $+1$ 的个数为 $c_1,c_2,\dots,c_k$。为了进行操作 $2$，需要匹配两个不同子树的 $c_i$。那么容易证明点 $i$ 处操作 $2$ 的次数上限为

$$
M=\min\{\lfloor\frac{\sum c_i}{2}\rfloor,\sum c_i-\max c_i\}
$$

考虑点 $i$ 的放置目标，分类讨论：

- Case $1$：若 $b_i\ge 0$，则点 $i$ 处无需放置 $-1$。由引理 $1$，放置 $-1$ 没有意义，因此 $i$ 子树内的 $+1$ 都只能上传处理。返回 $b_i+\sum c_i$ 个 $+1$。以下假设 $b_i<0$。
- Case $2$：若 $-b_i\le M$，则可以用 $-b_i$ 次操作 $2$，匹配 $-b_i$ 组 $+1$。这会导致 $b_i$ 和 $b_{fa_i}$ 上都放置 $-b_i$ 个 $-1$，我们令 $b_{fa_i}\gets b_{fa_i}+(-b_i)$，返回 $\sum c_i - 2(-b_i)$ 个 $+1$。

不过，如果 $b_{fa_i}$ 上 $-1$ 放多了怎么办？没关系，若果真如此，过会儿处理 $fa_i$ 时 $b_{fa_i}$ 肯定大于 $0$，走 Case $1$ 直接上传 $+1$，这相当于原本 $i$ 子树内的 $+1$ 被放到了 $fa_i$ 上（用来消除多余的 $-1$）。由于上传的 $+1$ 没有区别，这样做不影响答案。以下同理。

- Case $3$：若 $-b_i\gt \sum c_i-M$，此时不能匹配 $M$ 对 $+1$，否则 $i$ 点的 $-1$ 会放置不够数量。由于一组匹配的 $+1$ 与一个未匹配的 $+1$ 均给 $i$ 放置一个 $-1$，容易证明匹配的 $+1$ 至多 $\sum c_i-(-b_i)$ 对。

最优时，子树内 $+1$ 均在处理 $i$ 时放置完毕。令 $b_{fa_i}\gets b_{fa_i}-(\sum c_i-(-b_i))$，返回 $0$ 个 $+1$。

- Case $4$：若 $M\lt -b_i\le \sum c_i-M$，则可以匹配 $M$ 对 $+1$ 后额外完成 $-b_i-M$ 个子树内 $+1$ 的放置。令 $b_{fa_i}\gets b_{fa_i}-M$，返回 $\sum c_i-(-b_i)-M$ 个 $+1$。

对于 Case $2,3,4$，均用 $-b_i$ 次操作在 $i$ 处放置 $-1$，对答案造成 $-b_i$ 的贡献。

接下来，我们来证明贪心的正确性。

若某个点 $i$ 处操作 $2$ 的次数没有最大化，其目的只能是，在后续某个结点用操作 $2$ 匹配，以获取更多操作 $2$ 的次数。然而，我们证明，这样做，操作 $2$ 的次数不会变多。考虑若放弃 $\delta$（$\delta$ 为正整数）对 $+1$ 的匹配，相当于多上传 $\delta$ 个 $+1$，则某个结点的某个 $c_i$ 增加 $\delta$，我们证明：

- 引理 $2$：

$$
M=\min\{\lfloor\frac{\sum c_i}{2}\rfloor,\sum c_i-\max c_i\}
$$

若某个 $c_i$ 增大 $\delta$（$\delta$ 为正整数），则 $M$ 的增量不会超过 $\delta$。

首先分别证 $M_1=\lfloor\frac{\sum c_i}{2}\rfloor$，$M_2=\sum c_i-\max c_i$，满足此性质。

对于 $M_1$，容易验证，$c_i$ 增大 $\delta$，$\lfloor\frac{\sum c_i}{2}\rfloor$ 增大 $\lfloor\frac{\delta}{2}\rfloor$ 或 $\lceil\frac{\delta}{2}\rceil$。由于 $\delta$ 为正整数，$\delta\ge \lceil\frac{\delta}{2}\rceil$，即证。

对于 $M_2$，考虑将 $c_i$ 增大 $\delta$ 次 $1$，每次增大 $1$，若 $c_i$ 不是 $c$ 的最大值，则 $M_2$ 增大 $1$，否则 $M_2$ 增大 $0$。因此 $M_2$ 的增大次数不超过 $c_i$，即证。

最后，$M=\min\{M_1,M_2\}$，设 $c_i$ 增大后 $M,M_1,M_2$ 变为 $M',M'_1,M'_2$。以上两段说明 $M'_i-M_i$（$i=1,2$）均不大于 $\delta$。若 $\min$ 的方向不变（即增大前后较小值均取 $M_1$ 或均取 $M_2$），则已经证毕。若改变，不妨 $M=M_1\le M_2$，$M'=M'_2\le M'_1$，则 $M'-M=M'_2-M'_1\le M'_1-M_1\le \delta$，证毕。

于是引理 $2$ 得证，我们说明了贪心的正确性。

时间复杂度是 $O(n)$。以下是代码，特殊输入方式略去。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 3000004
#define ll long long
int n,x[N],y[N];ll a[N];
namespace Generate{ const int Seed=0x66ccff; }
vector<int> v[N];
ll ans;
void diff(int p,int f){
    ll dt=a[p];
    for(int i:v[p])if(i!=f)dt-=a[i],diff(i,p);
    a[p]=dt;
}
ll dfs(int p,int f){
    ll ps=0,pm=0,c;
    for(int i:v[p])if(i!=f)c=dfs(i,p),ps+=c,pm=max(pm,c),assert(c>=0);
    ll pr=min(ps>>1,ps-pm);
    if(a[p]>=0)return ps+a[p];
    if(-a[p]>ps-pr)return ans+=(-a[p]),a[f]+=(ps-(-a[p])),0;
    if(-a[p]>pr)return ans+=(-a[p]),a[f]+=pr,ps-(-a[p])-pr;
    return ans+=(-a[p]),a[f]+=(-a[p]),ps-((-a[p])<<1);
}
int main(){
    scanf("%d",&n);
    for(int i=1;i<=n;++i)scanf("%lld",&a[i]);
    for(int i=1;i<n;++i)scanf("%d%d",&x[i],&y[i]);
    for(int i=1;i<n;++i)v[x[i]].push_back(y[i]),v[y[i]].push_back(x[i]);
    a[0]=-a[1],diff(1,0);
    ans+=dfs(1,0);
    printf("%lld\n",ans);
	return 0;
}
```
