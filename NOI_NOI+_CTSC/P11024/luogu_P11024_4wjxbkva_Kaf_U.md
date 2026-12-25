# P11024 Solution

恐怖 % 你考 T3，但是为什么 $5 \times 10^5$ 能被 $\mathcal{O}(n^2\log n)$ 冲过去啊！

> upd：感谢 @[M_CI](https://www.luogu.com.cn/user/556851) 指出原本关于暴力贪心的代码复杂度有问题，期望复杂度是 $\mathcal{O}(nm \sqrt m)$，最坏复杂度则为 $\mathcal{O}(nm^2)$。
>
> 然而据他所言，想要做到看上去 $\mathcal{O}(nm)$ 的贪心（事实上其实是期望 $\mathcal{O}(m\sqrt{nm})$ 最坏依然是 $\mathcal{O}(nm^2)$ 的算法）需要拿并查集维护并使用一点点卡常技巧，所以笔者代码中的暴力部分仅给出最基础的 $\mathcal{O}(nm^2)$ 代码供读者理解。
>
> ~~事实上并查集优化后再卡卡常的暴力贪心是可以直接跑过去的，这位佬已经在申请加强数据了。~~

## 题面

有 $n$ 个格子，每个格子有一个颜色属性 $a_i$，初始时每个格子没有颜色。

给定 $m$ 次操作，第 $i$ 次操作给出 $l_i,r_i,c_i$ 表示可以将第 $l_i$ 至第 $r_i$ 个格子涂成颜色 $c_i$。

如果一个格子被多次涂色，以最后一次覆盖的颜色为最终颜色。

问能否通过安排这 $m$ 次操作的顺序使得最终的颜色序列 $a$ 与给定的序列 $b$ 相同（若 $b$ 中有为 $0$ 的元素说明该位置不需要涂任何色），能则输出 $\texttt{DA}$ 并给出一个方案，否则报告无解输出 $\texttt{NE}$。

## 思路

以下为基础贪心部分。

要求构造一个操作顺序，使得最终状态与给定状态一致。

发现涂色操作是覆盖性的（后涂的颜色会覆盖先涂的），我们可以从最后一次操作反着决定方案。

具体的，由于是倒着决定方案，每个格子的颜色只与第一次被覆盖时的颜色有关；每次操作转化为只需要决定第一次被什么颜色覆盖，以后则可以任意操作。

用一个标记属性来表示每个格子是否已经被覆盖过，则可以有以下贪心策略：

- 对于一个操作 $(l,r,c)$，如果 $b_l$ 至 $b_r$ 的所有元素要么为 $c$，要么已经被覆盖过（有标记），那么当前操作是可以执行的。

- 那么显然可以直接执行当前操作。

  由于执行当前操作后不会使局面无解，且覆盖了一些区间使得可以后来被重覆盖，一定不劣。

正确性显然，当然需要判一下 $b_i=0$ 即不上色的情况。

然而我们需要枚举第 $m$ 次至第 $1$ 次操作，每次需要重新扫一遍操作序列并将序列打标记，分析复杂度得到是均摊 $\mathcal{O}(nm)$ 的，证明略去。

该部分 brute force 代码在下方代码 `brute_force()` 函数中，可帮助理解。

> upd：注意 $\mathcal{O}(nm)$ 的贪心是需要优化的，详见文章开头部分讲解；    
> 本题解给出的暴力代码事实上最坏可以跑到 $\mathcal{O}(nm^2)$ 的复杂度，仅供思路参考。  
> （其实文章开头已说明，经解释，优化后复杂度并不是 $\mathcal{O}(nm)$ 的，然而能冲过去 /jk）

---

现在考虑如何优化「寻找符合条件的操作」这个过程。

对于一个操作 $i=(l_i,r_i,c_i)$，如果其为最后一次操作，则其必须满足：

- 对于操作 $i$ 覆盖的区间 $[l_i,r_i]$ 上的所有格子 $j$，其最终颜色 $b_j$ 都必须是 $c_i$。
- 在操作 $i$ 覆盖的区间 $[l_i,r_i]$ 内，没有其他操作会在 $i$ 之后执行。

推广该思想：若某个操作 $i$ 满足以上条件，则操作 $i$ 就可以被认为是当前状态下「最晚」可以执行的操作之一。

基于此，我们可以改进一下贪心：

- 找到所有满足上面两个条件的操作 $i$。
- 将找到的这些操作 $i$ 加入一个队列。每次从队列中取出一个操作 $j$，将其记录到答案序列中。
-  将操作 $j$ 覆盖的区间 $[l_j,r_j]$ 在木板上打上清除标记。标志着这些格子在 $j$ 之前被涂色，现在它们被「清除」，不再影响后续操作的判断。这个更新可能会导致新的操作满足「最晚」操作的条件，从而加入队列。

重复第二、三个过程，直至队列为空。

需要在正确的复杂度内进行区间打标记 & 区间查询是否满足上述条件，显然可以套一棵线段树。

---

从此处起就是一类很典的线段树拆分区间写法了，其余题解皆有提及，本题解以下部分将着重于较详细的对其他题解的实现方式等作出补充。

下面称一个区间 $[l,r]$ 被「解释」，当且仅当其包含的所有格子 $j\in[l,r]$ 满足：要么已被颜色覆盖，要么被「清除」与其余操作无关。

### 节点所维护的信息

每个线段树节点 $u$ 对应木板上的一个区间 $[l_u,r_u]$。

需要维护一个计数器 $\text{cnt}$，$\text{cnt}_i$ 表示操作 $i$ 覆盖了多少线段树节点（需要满足节点表示的区间未被解释）。

其作用为：当 $\text{cnt}_i=0$ 时说明操作 $i$ 覆盖的所有区间都被「解释」，不会影响接下来的操作，可以将其加入贪心队列。

另外需要维护每个区间的**颜色状态**，**具体颜色**（如果有的话）与**处理状态**。

其中**处理状态**和**具体颜色**的作用即为维护当前区间**颜色状态**：有两种未标记的颜色，或是已被「清除」。

而**颜色状态**则直接用于维护 $\text{cnt}_i$，当该区间被「解释」时，令所有覆盖了该区间的操作 $i$ 对应的 $\text{cnt}_i$ 减 $1$，此处直接暴力遍历（此处暴力复杂度的正确性将在下文说明）。

注意到要存储一个区间被哪些操作覆盖，对于每个区间开个 `vector` 存一下即可。

最后根据贪心策略，判掉各种无解情况；若有解，我们将得到一个答案序列，输出即可。

### 某些代码部分的实现注意

- 由子节点自底向上维护时，注意合并信息时满足一定信息可加性，若区间管辖的所有子区间合法则该区间合法，可以简短实现。
- 关于一些区间维护信息的具体说明。
  - **处理状态**包含「未处理」，「被具体颜色覆盖」或是「被清除」。
  - **颜色状态**包含「具体颜色」或是「被清除」。
  
  状态的用处应该不难理解，即判断相关操作是否可行 / 执行何种操作。

更多具体细节见代码，结合上方思路应不难理解，若有疑问可私信或评论提出。

### 关于时间复杂度

线段树每个区间上的操作最多只会被遍历两次，分别为覆盖颜色的那一次和「清除」的那一次。

总操作数 $m$，每个操作最多放到 $\log n$ 个线段树节点区间上。

所以对于所有可能修改 $\text{cnt}$ 的线段树操作，暴力修改 $\text{cnt}$ 是 $\log n$ 的；$m$ 次操作会分别入队一次并执行修改，修改至多两次，复杂度 $\mathcal{O}(m \log n)$。

判无解时扫一遍颜色序列并使用复杂度 $\mathcal{O}(\log n)$ 的查询判断所有格子是否被满足，复杂度 $\mathcal{O}(n \log n)$。

时间复杂度即 $\mathcal{O}((n+m) \log n)$。

叠甲：上述复杂度说明可能尚有不足之处，若发现恳请告知笔者。

## 代码

::::success[Code]
```c++
#include <bits/stdc++.h>
#define break ({break;})
#define continue ({continue;})
#define return(x) ({return x;})

using namespace std;
typedef long long i64;
typedef double f16;
typedef pair <int, int> pii;

const int N = 5e5 + 10;
int n, m, b[N];
queue <int> pr;

struct sections { int l, r, c; }; sections s[N];

struct SGT
{
    struct node
    {
        int l, r;
        int sta, col, tag;
        // 颜色状态, 具体颜色, 处理状态
        vector <int> d;
    }; node tr[N << 2];
    int cnt[N];

    #define ls(i) ((i) << 1)
    #define rs(i) ((i) << 1 | 1)
    #define len(i) (tr[i].r - tr[i].l + 1)
    #define mid(i) (tr[i].l + ((len (i) - 1) >> 1))

    const int sDIF = -1, sCLR = -2; // 颜色不一致 / 被清除
    const int tUNV = -1, tCLR = -2, tVAL = -3; // 未访问 / 被清除 / 有颜色

    void init_sec (int u, int l, int r)
    {
        tr[u].l = l, tr[u].r = r;
        tr[u].tag = tUNV;
        if (l == r) return;
        int m = mid (u);
        init_sec (ls (u), l, m), init_sec (rs (u), m + 1, r);
    }
    
    void cover (int u)
    {
        if (tr[u].sta == sCLR && tr[u].tag != tCLR)
        {
            tr[u].tag = tCLR;
            for (int v : tr[u].d)
                if (s[v].c != tr[u].col)
                    -- cnt[v], ({if (!cnt[v]) pr.push (v);});
        }
        if (tr[u].sta > 0 && tr[u].tag == tUNV)
        {
            tr[u].col = tr[u].sta, tr[u].tag = tVAL;
            for (int v : tr[u].d)
                if (s[v].c == tr[u].col)
                    -- cnt[v], ({if (!cnt[v]) pr.push (v);});
        }
    }
    
    void update (int u)
    {
        int stl = tr[ls (u)].sta, str = tr[rs (u)].sta;
        int &curs = tr[u].sta;
        if (stl == sDIF || str == sDIF) curs = sDIF;
        else if (stl == sCLR) curs = str;
        else if (str == sCLR) curs = stl;
        else if (stl == str) curs = stl;
        else curs = sDIF;
        cover (u);
    }
    
    void create (int u, int d)
    {
        if (s[d].l <= tr[u].l && tr[u].r <= s[d].r)
            return tr[u].d.push_back (d), cnt[d] ++, void ();
        int m = mid (u);
        if (m >= s[d].l) create (ls (u), d);
        if (m < s[d].r) create (rs (u), d);
    }

    void build (int u)
    {
        if (tr[u].l == tr[u].r)
            tr[u].sta = b[tr[u].l], cover (u), return (void ());
        int m = mid (u);
        build (ls (u)), build (rs (u));
        update (u);
    }

    void modify (int u, int L, int R)
    {
        if (L <= tr[u].l && tr[u].r <= R && tr[u].sta == sCLR) return;
        if (tr[u].l == tr[u].r) tr[u].sta = sCLR, cover (u), return (void ());
        int m = mid (u);
        if (m >= L) modify (ls (u), L, R);
        if (m < R) modify (rs (u), L, R);
        update (u);
    }

    int query (int u, int d)
    {
        if (tr[u].l == tr[u].r) return tr[u].sta;
        int m = mid (u);
        if (m >= d) return query (ls (u), d);
        else return query (rs (u), d);
    }
}; SGT sgt;

void brute_force () // 暴力
{
    vector <int> ans (m + 1);
    bitset <N> tag, chs;
    for (int i = m; i; i --)
    {
        bool can_get = false;
        for (int j = 1; j <= m; j ++)
        {
            if (chs[j]) continue;
            bool flag = true;
            for (int l = s[j].l; l <= s[j].r; l ++)
                if (b[l] != s[j].c && !tag[l])
                    flag = false, break;
            if (flag)
            {
                ans[i] = j, chs[j] = true;
                for (int l = s[j].l; l <= s[j].r; l ++)
                    tag[l] = true;
                can_get = true;
                break;
            }
        }
        if (!can_get) cout << "NE", exit (0);
    }
    cout << "DA\n";
    for (int i = 1; i <= m; i ++) cout << ans[i] << ' ';
    exit (0);
}

void seikai () // 正解
{
    vector <int> ans (m + 1);
    int ansid = m;
    sgt.init_sec (1, 1, n);
    for (int i = 1; i <= m; i ++) sgt.create (1, i);
    sgt.build (1);

    while (pr.size ())
    {
        int cur = pr.front (); pr.pop ();
        ans[ansid] = cur, ansid --;
        sgt.modify (1, s[cur].l, s[cur].r);
    }
    
    if (ansid) cout << "NE", exit (0);
    for (int i = 1; i <= n; i ++)
    {
        int nQ = sgt.query (1, i);
        if (nQ != sgt.sCLR && nQ != 0) cout << "NE", exit (0);
    }
    cout << "DA\n";
    for (int i = 1; i <= m; i ++) cout << ans[i] << ' ';
}

int main ()
{
    cin >> n >> m;
    for (int i = 1; i <= m; i ++)
        cin >> s[i].l >> s[i].r >> s[i].c;
    for (int i = 1; i <= n; i ++) cin >> b[i];
    // brute force.
    // brute_force ();
    // ---
    // seikai.
    seikai ();
    return 0;
}
```
::::

---

写在最后：

::::info[声明]{open}
本题解有借鉴题解区其他题解部分，并使用 Gemini-2.5-flash 润色修改（upd：现在还有机房巨佬的帮助了 XD）。

笔者在此承诺：本人编写部分严格大于借鉴 / GenAI 修改 / 他人帮助修改部分，笔者严格遵守相关学术诚信。
::::
