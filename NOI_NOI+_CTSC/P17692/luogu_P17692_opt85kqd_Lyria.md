出题人题解给出两种做法，时间复杂度均为线性。

# 做法 $1$

不妨按照数值从大到小插入排列，假设当前正在插入数字 $x$，则以前的所有数字都比 $x$ 大。

- 如果把 $x$ 插入排列两端，那么它缺少一侧更大的数，贡献为 $0$；
- 如果把 $x$ 插入某个相邻元素 $L,R$ 之间，那么这两个元素就是其左右第一个更大的数，贡献为 $\min(L,R).$

把相邻元素之间的空隙标记为 $\min(L,R)$。

- 将 $x$ 插入端点，会产生一个标记为 $x$ 的空隙；
- 将 $x$ 插入内部空隙，会获得这个空隙的标记**作为贡献**，并产生两个标记为 $x$ 的空隙。

因此：

- 若 $x$ 自身贡献为 $0$，以后最多有一个更小的数以 $x$ 为贡献；
- 若 $x$ 自身贡献非零，插入后产生两个空隙，以后最多有两个更小的数以 $x$ 为贡献；
- 最大值 $n$ 一定不能作为贡献值，因为它是第一个被插入的数，此时排列中还没有任何内部空隙。

---

**关键点：贡献非零的数字构成连续段**

设恰好有 $m$ 个位置贡献非零。这 $m$ 个位置对应的数值可以任取，但我们可知**取一段连续区间 $[l, l+1, \ldots, l+m-1]$ 一定是不劣的**。

:::info[为什么可以取连续段？]
若贡献非零的数字集合中存在某个值 $y$ 贡献非零，但 $x(x<y)$ 贡献为零，则可以将 $y$ 与更小的某个数字 $x$ 互换。
:::

设贡献非零的数字为 $[l, r]$，其中 $r = l+m-1$。对每个 $i \in [l, r]$，选择一个父亲 $p_i > i$，表示数字 $i$ 的贡献为 $p_i$。

考虑父亲 $v$ 的可用位置数量：

- $l+1 \le v \le r$：因为 $v$ 自身也有贡献，可以作为**两个**位置的父亲；
- $r+1 \le v \le n-1$：自身贡献为零，只能作为**一个**位置的父亲；
- $l$ 不能作为父亲（父亲必须严格大于孩子，而 $l$ 是最小的孩子）；
- $n$ 不能作为父亲。

因此题目转化为需要从下面的多重集合中选出 $m$ 个数：

$$
\{\,l+1,\ l+1,\ l+2,\ l+2,\ \ldots,\ r,\ r,\ r+1,\ r+2,\ \ldots,\ n-1\,\}.
$$

将选出的数排序为 $q_1 \le q_2 \le \cdots \le q_m$，还需要满足 $q_i > l+i-1$（即第 $i$ 小的父亲必须严格大于第 $i$ 小的孩子）。

---
接下来可以考虑贡献的计算，对于**最小贡献和** $\operatorname{low}(l,m)$，对应每个孩子都取刚好比它大 $1$ 的父亲：
$$
\operatorname{low}(l,m) = (l+1) + (l+2) + \cdots + (l+m) = \frac{m(2l+m+1)}{2}.
$$

**最大贡献和** $\operatorname{high}(l,m)$ 对应从上述多重集合中贪心地取最大的 $m$ 个数：

- 先取 $r+1, r+2, \ldots, n-1$（每个可取一次）；
- 再从大到小取 $r, r, r-1, r-1, \ldots, l+1, l+1$（每个可取两次），直到取够 $m$ 个。

可以证明，固定 $l, m$ 时，所有 $[\operatorname{low}(l,m),\ \operatorname{high}(l,m)]$ 内的整数均能构造。

:::info[怎么证明？]
设 $c(x)$ 表示 $x$ 可以作为父亲的最大数量：
- 当 $l+1 \le x \le r$ 时，$c(x) = 2$；
- 当 $r+1 \le x \le n-1$ 时，$c(x) = 1$。

对当前多重集 $q$，若它不是最大方案，则寻找最大的一个数值 $v$，使得 $v+1$ 在 $q$ 中的出现次数严格小于其最大容量 $c(v+1)$。

**存在性**：反证法：如果不存在这样的 $v$，说明 $q$ 中每一个可以往上一格的元素都已经被堵死了，意味着所有数字都已经取满，此时 $\sum q = \operatorname{high}(l,m)$，矛盾。

所以我们可以将某个等于 $v$ 的元素替换为 $v+1$，得到新状态，总贡献恰好 $+1$；这个新状态依旧满足 $q_i > l+i-1$（因为只是把某个值增大了）。故 $[\operatorname{low}(l,m), \operatorname{high}(l,m)]$ 中所有整数值均可以达到。
:::

---


对每个 $m$ ($1 \le m \le n-2$)：

- 先判断可行性：若 $\operatorname{low}(1, m) > K$，则 $m$ 越大越无解，可以直接停止循环。
- 求出使 $\operatorname{low}(l, m) \le K$ 成立的**最大** $l$（同时需要保证 $l+m-1 \le n-2$ 即 $l \le n-m-1$）：$l = \min\!\Bigl(\,n-m-1,\ \Big\lfloor \tfrac{K - m(m+1)/2}{m} \Big\rfloor\,\Bigr)$
- 若 $l \ge 1$ 且 $K \le \operatorname{high}(l, m)$，则 $(l, m)$ 就是可行的构造。

单次时间复杂度 $O(n)$。

:::info[为什么"最大 $l$" 就够？]
固定 $m$，随 $l$ 增大，$\operatorname{low}$ 单调递增而 $\operatorname{high}$ 单调递增（右端也在扩张但更慢）。取最大的 $l$ 保证 $\operatorname{low} \le K$，再校验 $K \le \operatorname{high}$ 就能覆盖所有可行情形（可以证明，若某个 $l' < l$ 时 $K \le \operatorname{high}(l', m)$，则取到最大 $l$ 时同样 $K \le \operatorname{high}(l, m)$）。
:::

---


具体地，选定 $(l, m)$ 后，从大到小枚举 $v = n-1, n-2, \ldots, l+1$，贪心地把 $v$ 分配作为若干孩子的父亲：

- 若 $v \le r$，$v$ 可以最多做两个孩子的父亲；否则最多一个；
- 尝试的分配数 `j` 从大到小枚举，取满足以下条件的最大值：
  1. `j` 个 $v$ 都严格大于其对应孩子。
  2. 剩余 `res - j` 个孩子对应的子问题是可行的，即 $\operatorname{low}(l, \text{res}-\text{j}) \le K - \text{j} \cdot v \le \operatorname{high}(l, \text{res}-\text{j})$。

被分配了父亲 $v$ 的孩子按当前最大的未分配孩子从大到小取。最后按笛卡尔树的中序遍历输出即可（贡献为零的数拼成右链，贡献非零的数按 $p_i \to i$ 的父子关系构造即可）。

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 2000005
using namespace std;
int n,k,l[N],r[N];
void dfs(int u){
    if(!u) return ;
    dfs(l[u]);
    cout<<u<<" ";
    dfs(r[u]);
}
int max_s(int k,int u,int L,int R){
    if(!k) return 0;
    if(u<L+k) return -2e18;
    int c=max(0ll,min(k,u-R)); k-=c;
    int t=min(u,R),p=k/2;
    if(k>2*max(0ll,t-L)) return -2e18;
    return c*(u*2-c+1)/2+p*(t*2-p+1)+(k&1)*(t-p);
}
int min_s(int k,int L){
    return k*(L*2+k+1)/2;
}
signed main(){
    cin.tie(0)->sync_with_stdio(0);
    int T; cin>>T;
    int C; cin>>C;
    while(T--){
        cin>>n>>k;
        for(int i=0;i<=n;i++) l[i]=r[i]=0;
        if(!k){
            for(int i=1;i<=n;i++) cout<<i<<" ";
            cout<<"\n"; continue;
        }
        if(k==1||n<=2){
            cout<<"-1\n";
            continue;
        }
        int L=-1,m=-1;
        for(int i=1;i<=n-2;i++){
            if(i*(i+3)/2>k) break;
            int cur_L=min(n-i-1,(k-i*(i+1)/2)/i);
            if(cur_L<1) continue;
            int R=cur_L+i-1;
            if(min_s(i,cur_L)<=k&&k<=max_s(i,n-1,cur_L,R)){
                L=cur_L; m=i; break;
            }
        }
        if(L==-1){
            cout<<"-1\n";
            continue;
        }
        int R=L+m-1,res=m,rt=n;
        for(int i=n-1;i>=1;i--) if(i<L||i>R) rt=r[rt]=i;
        for(int i=n-1;i>=L+1&&res>0;i--){
            for(int j=min(i<=R?2ll:1ll,res);j>=0;j--){
                if(j&&i<=L+res-1) continue;
                int nk=k-i*j,nr=res-j;
                if(nk>=0&&min_s(nr,L)<=nk&&nk<=max_s(nr,i-1,L,R)){
                    while(j--) (l[i]?r[i]:l[i])=L+(res--)-1;
                    k=nk;
                    break;
                }
            }
        }
        
        dfs(n);
        cout<<"\n";
    }
}
```

# 做法 $2$

如果我们在排列的末尾放升序序列 $c, c+1, c+2, \dots, n$。这样显然代价为 $0$。考虑前缀为一个降序序列，形如 $c-1, c-2, c-3, \dots, 2, 1, c$。

我们来计算它的美感度：
- $c-1$：左边无，右边是 $c \implies L=0, R=c \implies 0$
- $c-2$：左边是 $c-1$，右边是 $c \implies \min(c-1, c) = c-1$
- $c-3$：左边是 $c-2$，右边是 $c \implies \min(c-2, c) = c-2$
- $\dots$
- $1$：左边是 $2$，右边是 $c \implies \min(2, c) = 2$

总美感度为 $s = 2 + 3 + 4 + \dots + (c-1)$。因此我们可以枚举从而贪心地找到最大的 $c$，此时设 $s \le K$，剩下的差 $k \in [0, c-1]$，我们可以考虑微调这种构造。

现在需要给排列增加 $k$ 点美感度（$k < c$）。观察排列中的较小元素（如 $1$）。在原排列中，$1$ 在最右侧，它的贡献是 $2$。如果我们把 $1$ 往左边移动：
- 每将 $1$ 向左跨越一个数（例如把 $[ \dots, 3, 1, 2, c ]$ 改为 $[ \dots, 1, 3, 2, c ]$），$1$ 的左右两边更大的数就会发生改变，从而使得它的 $\min(L, R)$ 增加 $1$。
- 类似地，元素 $1$ 最多可以通过移动贡献 $c-4$ 的增量。如果还不够，我们把 $1$ 固定在最左边，再拿元素 $2$ 往左移……
- 依次类推，第 $i$ 个小数（从 $1$ 开始计数）能够调整的最大步长为 $x = c - 2i$。

所以我们可以微调出一种等于 $K$ 的方案，但是我们注意需要**分析可能不能微调出的情况**。所有微调的总和 $\sum x \ge c - 1$（能够覆盖所有可能的余数 $k$）。

我们算一下不同 $c$ 时的最大可能的微调值 $\sum_{i=2}^{\lfloor c/2 \rfloor} (c - 2i)$：
- $c \le 4$ 时，总和为 $0$。
- $c = 5$ 时，总和为 $1$。
- $c = 6$ 时，总和为 $2$。
- $c = 7$ 时，总和为 $3+1=4$。
- $c = 8$ 时，总和为 $4+2=6$。
- $c = 9$ 时，总和为 $5+3+1 = 9 \ge c$。

也就是说当 $c \ge 9$ 时贪心一定有解。而当 $c<9$ 时，$s = \sum_{j=2}^{8} j = 35$，所以需要特判 $K < 35$ 时的所有可能的情况，应该比解法 $1$ 更好想一些。
