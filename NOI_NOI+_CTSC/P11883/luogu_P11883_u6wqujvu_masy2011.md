一个不用 dp 的做法。

首先由于我先做的是 P15093 并且什么代码也不想改所以先把这个题转化一下。

首先令题目中的 $a$ 序列为 $c$。

设 $K \times N$ 的 01 矩阵 $V$ 满足 $V_{i,j} = S_j[K-i] \oplus S_{j \bmod N+1}[K-i]$，则原问题等价于构造 $V$ 使其第 $j$ 列和为 $c_j$，且每行和均为偶数（此时令 $S_1$ 全 $0$，按列异或前缀即可还原 $S_2, \dots, S_N$）。统一归约为：

> 构造 $n \times m$（$n=K$）的 01 矩阵 $M$，满足第 $j$ 列和为 $a_j \in [0, n]$，且每行和均为奇数。

- $N$ 为奇数：取 $m=N,\; a_j = K - c_j$，构造出 $M$ 后取反 $V_{i,j} = 1 - M_{i,j}$，行和由奇数变为 $N$ 减奇数即为偶数，列和为 $c_j$。
- $N$ 为偶数：取 $m=N+1,\; a_j = c_j\ (j \le N),\; a_{N+1} = K$。因 $a_{N+1}=n$，第 $N+1$ 列必全为 $1$，令 $V_{i,j} = M_{i,j}\ (j \le N)$，前 $N$ 列行和为奇数减 $1$ 即为偶数。

先说明一下这个有点诡异的阶段是 AI 起的因为后面证明要用。（如果不想看证明可以不管）

首先我们先一行一行放尽可能大的奇数，在这个基础上先放 $a_i$ 大的数。（阶段 1）

那么现在分为 2 种情况：

1. 有空行。（阶段 2）

那么由于我们要尽量多放几行所以把所有个数 $>2$ 个的行拆 $2k$ 个并放入 $2k$ 个空行（如果有那么多空行）。

注意这里一定不要只每行拆 2 个不然你会像我赛时一样获得 O 分。

2. 没有空行也就是还必须填。（阶段 3）

那么我们需要让尽量少的行变成偶数。

考虑我们先随便把剩下的 $a_i$ 填入矩阵再调整。（阶段 3a）

只有一种调整：（这里默认可以操作）

- 一个奇行拿出两个 $1$，分别给两个偶行。（阶段 3b）

注意这里显然给 1 个最优因为要尽量多奇行。

调整完成后直接转成原问题输出答案即可，我们钦定这是最优的，其实感性理解一下正确性显然。（证明在最后）

复杂度 $O(nk\log n)$ 但是并不卡常。

:::success[code]
```
bool work(int N,int K,vector<int>&c,vector<string>&out)
{
    n=K,m=N+(N%2==0);
    for(int i=1;i<=N;i++) a[i]=(N&1)?K-c[i]:c[i];
    if(!(N&1)) a[N+1]=K;
    int tmp=0;
    for(int i=1;i<=m;i++) if(a[i]) tmp++,q.push({a[i],i});
    int lim=tmp&1?tmp:tmp-1;
    for(int i=1;i<=n;i++)
    {
        while((int)q.size()<lim) lim-=2;
        if(lim<=0) break;
        for(int j=1;j<=lim;j++)
        {
            int x=q.top().second;q.pop();
            fl[i].push_back(x),a[x]--;
        }
        for(int x:fl[i]) if(a[x]) q.push({a[x],x});
    }
    int res=0;
    for(int i=1;i<=n;i++) res+=!fl[i].size(),mp[i].resize(m+1,1);
    if(res)
    {
        vector<int>v;
        for(int i=1;i<=n;i++) if(!fl[i].size()) v.push_back(i);
        for(int i=1;i<=n;i++)
        {
            while(fl[i].size()>2&&v.size()>=2)
            {
                fl[v.back()].push_back(fl[i].back());
                v.pop_back(),fl[i].pop_back();
                fl[v.back()].push_back(fl[i].back());
                v.pop_back(),fl[i].pop_back();
            }
        }
    }
    res=0;
    for(int i=1;i<=m;i++) res+=a[i]>0;
    if(res)
    {
        vector<int>v;
        for(int i=1;i<=m;i++) if(a[i]>0) v.push_back(i);
        for(int i=1;i<=n;i++)
        {
            tim++;
            for(int x:fl[i]) vi[x]=tim;
            for(int x:v) if(a[x]&&vi[x]!=tim) cnt[i]++;
        }
        sort(cnt+1,cnt+1+n,greater<int>());
        for(int i=1;i<=n;i++)
        {
            tim++;
            for(int x:fl[i]) vi[x]=tim;
            for(int x:v) if(a[x]&&vi[x]!=tim) fl[i].push_back(x),a[x]--;
        }
        for(int i=1;i<=n;i++)
        {
            if(SIZE(i)%2==1) continue;
            tim++;
            for(int x:fl[i]) vi[x]=tim;
            for(int j=1;j<=m;j++) if(vi[j]!=tim) off[j].insert(i);
        }
        for(int i=1;i<=n;i++)
        {
            if(SIZE(i)%2==0) continue;
            tim++;
            for(int x:fl[i]) vi[x]=tim;
            vector<int>v;
            for(int j=1;j<=m;j++)
            {
                if(vi[j]==tim&&off[j].size())
                {
                    int A=*off[j].begin();
                    while(fx[A]&&off[j].size()>1) off[j].erase(A),A=*off[j].begin();
                    if(!fx[A]) v.push_back(j);
                }
            }
            for(int I=0;I+1<(int)v.size();I+=2)
            {
                int x=v[I],y=v[I+1];
                if(off[x].size()<off[y].size()) swap(x,y);
                int A=*off[x].begin(),B=*off[y].begin();
                while(fx[A]&&off[x].size()>1) off[x].erase(A),A=*off[x].begin();
                if(fx[A]) continue;
                while(fx[B]&&off[y].size()>1) off[y].erase(B),B=*off[y].begin();
                vector<int>tv;
                while(A==B&&off[x].size()>1)
                {
                    off[x].erase(A);
                    A=*off[x].begin();
                }
                for(int t:tv) off[x].insert(t);
                if(A==B) continue;
                mp[i][x]=mp[i][y]=0;
                fx[A]=fx[B]=1;
                fl[A].push_back(x),fl[B].push_back(y);
                off[x].erase(A),off[y].erase(B);
            }
        }
    }
    int ans=0;
    for(int i=1;i<=n;i++) ans+=SIZE(i)&1;
    bool ok=(ans==n);
    if(ok)
    {
        out.assign(N+1,string(K,'0'));
        for(int i=1;i<=n;i++)
        {
            tim++;
            for(int x:fl[i]) vi[x]=tim;
            int cur=0;
            for(int j=1;j<N;j++)
            {
                int val=(vi[j]==tim&&mp[i][j]);
                if(N&1) val^=1;
                cur^=val;
                if(cur) out[j+1][K-i]='1';
            }
        }
    }
    clear();
    return ok;
}
```
:::

然后就是我确实不会证明所以：

:::success[proof by Gemini 4 Neon high]
### 正确性证明

算法每一步都保持矩阵元素在 $\{0, 1\}$ 内、无重复列且阶段 2 / 3b 不改变列和，最后显式检验所有行和为奇数，因此**输出 `YES` 时解必合法**。只需证明：**只要目标问题有解，算法一定能构造出合法解**。

有解的两个基本必要条件为：$\sum_{j=1}^m a_j \equiv n \pmod 2$，且 $\sum_{j=1}^m a_j \ge n$。注意阶段 1 中只有在 $q_i = 0$ 时 $\text{lim}$ 才会 $\le 0$，因此阶段 2 与阶段 3 **严格互斥**。

#### 情况一：阶段 1 结束后所有 $a_j = 0$（可能进入阶段 2）

设阶段 1 结束后有 $r$ 个空行，其余 $n - r$ 行均为正奇数行。

- 由 $\sum a_j \equiv n - r \pmod 2$ 及有解条件 $\sum a_j \equiv n \pmod 2$，知 $r$ 必为**偶数**。
- 所有非空行总计可拆出的元素对数为 $\frac{1}{2}\sum_{\vert{}fl[i]\vert{}>0}(\vert{}fl[i]\vert{} - 1) = \frac{1}{2}(\sum a_j - (n - r)) \ge \frac{r}{2}$（因为 $\sum a_j \ge n$）。
- 阶段 2 每次消耗 $1$ 对冗余元素消除 $2$ 个空行，因此必定能将全部 $r$ 个空行变为长度为 $1$ 的奇数行。

#### 情况二：阶段 1 结束后仍有剩余量 $R = \sum_{j=1}^m a_j^{(n)} > 0$（进入阶段 3）

因为阶段 1 的 $n$ 行均为奇数行，放置的 $1$ 总数与 $n$ 同奇偶，结合 $\sum a_j^{(0)} \equiv n \pmod 2$ 可得 $R$ 为**正偶数**，即 **$R \ge 2$**。

**引理 1**：阶段 1 中必然存在首次出现如下情形的行 $i^* \in [1, n]$：处理行 $i^*$ 前，剩余非零列的个数 $q$ 为**偶数**，且这 $q$ 个列（记其集合为 $S$）的剩余值**完全相等**，记为 $v$；此外必有 **$v \ge 2$**。

*证明*：记处理第 $i$ 行前剩余 $a$ 的最大值、正数最小值分别为 $M_i, m_i$。若某行满足「$q_i$ 为奇数」或「$q_i$ 为偶数且 $m_i < M_i$」，则所有取到 $M_i$ 的列都会被选入该行，于是 $M_{i+1} = M_i - 1$。若全部 $n$ 行都满足此性质，则 $M_{n+1} \le M_1 - n \le n - n = 0$，与 $R > 0$ 矛盾。故上述首个行 $i^*$ 必存在。又若 $v = 1$，则行 $i^*$ 会选走 $q-1$ 列，仅剩 $1$ 列的余量为 $1$，导致 $R \le 1$，与 $R \ge 2$ 矛盾，故 $v \ge 2$。$\square$

**引理 2**：设 $\overline{S} = \{1, \dots, m\} \setminus S$。在阶段 1 中，凡是包含至少一个 $\overline{S}$ 中元素的行 $r$，都**不会跳过任何 $S$ 中的列**（即 $S \subseteq fl[r]$）。

*证明*：反设某列 $x \in S$ 在某个含 $\overline{S}$ 元素的行中被跳过。取使「存在 $y \in \overline{S}$ 满足 $a_y^{(r-1)} > 0$ 且 $x$ 在第 $r$ 行被跳过」成立的**最后**一行 $r$（显然 $r < i^*$）。

- 在第 $r$ 行被跳过意味着 $x$ 是当前正数最小值，故 $a_x^{(r-1)} \le a_y^{(r-1)}$；该行 $y$ 减 $1$ 而 $x$ 不变，于是 $a_x^{(r)} \le a_y^{(r)} + 1$。
- 设 $y$ 在第 $r'$ 行（$r \le r' < i^*$）降为 $0$。由 $r$ 的最大性，在第 $r+1, \dots, r'$ 行中 $x$ 均未被跳过，每行必减 $1$，而 $y$ 每行至多减 $1$，因此 $a_x - a_y$ 单调不增，得 $a_x^{(r')} \le a_y^{(r')} + 1 = 1$。
- 进而 $v = a_x^{(i^*-1)} \le a_x^{(r')} \le 1$，与引理 1 的 $v \ge 2$ 矛盾。$\square$

**刻画阶段 3a 结束后的矩阵结构**：

- 阶段 1 中每个 $x \in S$ 在第 $1, \dots, i^*-1$ 行始终非零，而每行至多跳过 $1$ 个非零列，且对所有 $i \ge i^*$，行 $i$ 也只可能从 $S$ 中选 $q-1$ 列（因为若在最后一行之前就有列归零，剩余元素全为 $1$，至多经过两行剩余总和必 $\le 1$，与 $R \ge 2$ 矛盾）。
- 因此阶段 1 结束后，**每一行至多缺失 $S$ 中的 $1$ 列**；结合引理 2，凡是缺失 $S$ 中某列的行，其 $\overline{S}$ 部分必为空。
- 阶段 3a 补齐的余量全部来自 $S$（因为 $\overline{S}$ 已在第 $i^*$ 行前归零），且因为初始 $a_x^{(0)} \le n$，所有余量必能完全填完。由于每行至多缺 $1$ 个 $S$ 中的列，阶段 3a 会给恰好 $\vert{}E\vert{} = R$ 行各补上 $1$ 个 $S$ 中的列，形成偶行集合 $E$，其余行构成奇行集合 $O$。
- 对任意行 $i$，记 $s_i = \vert{}fl[i] \cap S\vert{},\; t_i = \vert{}fl[i] \cap \overline{S}\vert{}$，则阶段 3a 后有：
- **偶行 $r \in E$**：$fl[r] = S$，即 $s_r = q,\; t_r = 0$。
- **奇行 $i \in O_q$（含 $\overline{S}$ 元素）**：$s_i = q$，且 $t_i \ge 1$ 为**奇数**。
- **奇行 $i \in O_{q-1}$（不含 $\overline{S}$ 元素）**：$s_i = q - 1,\; t_i = 0$。

**阶段 3b 必然修复全部偶行**：
考虑任意合法解矩阵 $M^*$，记其第 $i$ 行在 $S, \overline{S}$ 中的 $1$ 的个数分别为 $s_i^*, t_i^*$。因为 $s_i^* + t_i^*$ 为奇数且 $\vert{}S\vert{} = q$ 为偶数：

- 若 $t_i^* = 0$，则 $s_i^*$ 必为奇数，有 $s_i^* \le q - 1 \implies s_i^* - t_i^* \le q - 1$；
- 若 $t_i^* \ge 1$，由 $s_i^* \le q$ 同样有 $s_i^* - t_i^* \le q - 1$。

对全部 $n$ 行求和，得到有解的**必要条件**：

$$
\sum_{j \in S} a_j - \sum_{j \notin S} a_j \le n(q - 1)
$$

另一方面，在阶段 3a 后的当前矩阵中（具有相同的列和）：

$$
\sum_{j \in S} a_j - \sum_{j \notin S} a_j = \sum_{r \in E} q + \sum_{i \in O_{q-1}} (q-1) + \sum_{i \in O_q} (q - t_i) = n(q - 1) + \vert{}E\vert{} - \sum_{i \in O_q} (t_i - 1)
$$

联立两式立得：

$$
\vert{}E\vert{} \le \sum_{i \in O_q} (t_i - 1)
$$

在阶段 3b 中，所有偶行 $r \in E$ 都满足 $fl[r] = S$，因此对任意 $j \in \overline{S}$ 均有 $\text{off}[j] = E$（而对 $j \in S$ 有 $\text{off}[j] = \emptyset$）。遍历每个奇行 $i \in O_q$ 时，其拥有的 $t_i$ 个 $\overline{S}$ 列均可两两配对，每对都能从剩余的 $E$ 中任取两个不同偶行进行转移，共能提供 $\frac{t_i - 1}{2}$ 对（修复 $t_i - 1$ 个偶行，同时自身保留至少 $1$ 个 $\overline{S}$ 列、维持奇数大小）。因为所有 $\text{off}[j]\ (j \in \overline{S})$ 初始完全相同，每次均修复 $E$ 中编号最小的两个未修复偶行，不会产生冲突或漏配。

由于总供给 $\sum_{i \in O_q} (t_i - 1) \ge \vert{}E\vert{}$，**仅阶段 3b 就必定将全部 $\vert{}E\vert{}$ 个偶行修复为奇数行**。综上，算法正确性得证。
:::

本文只有证明使用了 AI。
