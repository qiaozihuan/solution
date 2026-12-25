> 维护一个可重集 $S$，支持 $q$ 次操作：
>
> - 给定 $x$，令 $S \gets S \cup \{x\}$。
> - 给定 $x$，将 $x$ 从 $S$ 中删去，若存在多个 $x$ 则仅删去一个。
> - 给定 $x,k,v$，对所有 $\text{lowbit}(x \oplus y) \ge 2^k$ 的 $y$ 增加 $v$，对 $2^{32}$ 取模。
> - 给定 $x$，查询 $\max \limits_{y \in S} \text{lowbit}(x \oplus y)$。
>
> 规定 $\text{lowbit}(0)=2^{32}$。
>
> $q \le 5 \times 10^5$，$x,y,v <2^{32}$，2 秒，512 MB。

考虑刻画 $\text{lowbit}(x \oplus y) \ge 2^k$ 的 $y$ 组成的结构。我们从低位向高位建立 $32$ 层 01-Trie，将 $x$ 拆成二进制，自顶向下地走向与 $x$ 该位相同的方向，直到完成 $k$ 次游走停止。此时我们所在的子树即为所有可能的 $y$。

插入删除是平凡的，查询只要维护每个节点的计数器，类比上述游走过程，直到无法进行游走就得到了答案。重点在于$+v$ 的操作。

对 $k$ 层节点，子树中任意数值 $x$ 必可表示为 $x=2y+b$，其中 $b \in \{0,1\}$ 表示最低位取值，对应着左右儿子。我们将 $x+v$ 写成 $2y'+b'$ 的形式：

- 若 $b=0$，则 $2y+v=2\left(y+\lfloor \frac{v}{2} \rfloor\right)+(v \bmod 2)$。
- 若 $b=1$，则 $2y+v+1=2\left(y+\lfloor \frac{v+1}{2} \rfloor\right)+((v+1) \bmod 2)$。

考虑维护懒标记 $v$，下传标记时对 $v$ 的奇偶性进行讨论：

- 若 $v \bmod 2 =0$，则 $0 \to 0, 1\to 1$，左右儿子位置不变，下传标记 $\frac{v}{2}$。
- 若 $v \bmod 2 =1$，则 $0 \to 1, 1 \to 0$，交换左右儿子，新左儿子下传标记 $\frac{v+1}{2}$，新右儿子下传标记 $\frac{v-1}{2}$。

这样我们得到了全局 $+v$ 的做法。

考虑子树 $+v$ 的做法。我们将子树劈下来，对根链 pushup，并对劈下来的子树接上一条根链，打上全局 $+v$ 的标记后做线段树合并。注意及时 pushdown。

复杂度均摊 $O(q \log V)$。

```cpp line-numbers
const int N = 5e5 + 5;
int q, rt;

int tot, ch[2][40*N], cnt[40*N];
u32 tag[40*N];
#define ls ch[0][rt]
#define rs ch[1][rt]
int pushup(int rt) {
    cnt[rt] = cnt[ls] + cnt[rs];
    return rt;
}
void pushdown(int rt) {
    if (!tag[rt]) return;
    if (tag[rt] & 1) swap(ls, rs), tag[ls] += (tag[rt]+1)/2, tag[rs] += (tag[rt]-1)/2;
    else tag[ls] += tag[rt]/2, tag[rs] += tag[rt]/2;
    tag[rt] = 0;
}
void insert(u32 x, int c, int& rt, int d = 0) {
    if (!rt) rt = ++tot;
    if (d >= 32) return cnt[rt] += c, void();
    pushdown(rt);
    insert(x, c, ch[x >> d & 1][rt], d + 1);
    pushup(rt);
}
int ask(u32 x, int rt, int d = 0) {
    if (d >= 32) return d;
    pushdown(rt);
    if (!cnt[ch[x >> d & 1][rt]]) return d;
    return ask(x, ch[x >> d & 1][rt], d + 1);
}
int merge(int u, int v, int d = 0) {
    if (!u || !v) return u ? u : v;
    if (d >= 32) return cnt[u] += cnt[v], u;
    pushdown(u), pushdown(v);
    ch[0][u] = merge(ch[0][u], ch[0][v], d + 1);
    ch[1][u] = merge(ch[1][u], ch[1][v], d + 1);
    return pushup(u);
}
void update(u32 x, int k, u32 v) {
    if (k == 0) return tag[rt] += v, void();
    int u = rt, d = 0, fo = -1;
    stack<int> p;
    while (k--) {
        if (!u || !cnt[u]) return;
        pushdown(u), p.emplace(u);
        fo = x >> d & 1, u = ch[x >> d & 1][u], d++;
    }
    ch[fo][p.top()] = 0;
    while (!p.empty()) pushup(p.top()), p.pop();
    while (d--) {
        int f = ++tot;
        ch[x >> d & 1][f] = u, u = pushup(f);
    }
    tag[u] += v, rt = merge(rt, u);
}

void _main() {
    cin >> q;
    for (u32 op, x, k, v; q--; ) {
        cin >> op >> x;
        if (op == 1) insert(x, 1, rt);
        else if (op == 2) insert(x, -1, rt);
        else if (op == 3) cin >> k >> v, update(x, k, v);
        else cout << (1LL << ask(x, rt)) << '\n';
    }
}
```
