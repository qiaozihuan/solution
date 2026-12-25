题意：将一个四则混合运算表达式分配给两个并行的运算器（简称 ALU），尽量在最短时间内完成计算。

容易看出是个多机任务调度的 NP-Hard 问题。

做启发式一般都是先打根基。用双栈法将输入的中缀表达式转化为一棵 AST。叶子节点为变量名，非叶子节点为运算符。

然后我们回到题面。不难发现一个问题：如果两个 ALU 同时空闲，应先计算哪个就绪节点？

纯粹按照出现顺序调度是非常低效的，所以需要计算每个节点的到根节点的最大耗时距离以及它的子树整体耗时。最省时的办法就是，贪心分配时优先把距离最终结果最远、最容易引发后续阻塞的关键节点送入 ALU。而单一的贪心策略在复杂表达式下容易吃亏，所以我先一步优化了拓扑找点的复杂度，单次模拟调度的速度极快。

接着就是随机化。定一个 $0.85$ 秒的时限，在这段时间内，不断给节点的启发式优先级加入随机扰动，挑总耗时最短的最优解。

接下来就是本题的关键。对于形如 $A-B+C-D$ 的连续的加减法或乘除法，默认的语法树会形成一条深度极大的左偏单链，导致另一个 ALU 无法并行。所以可以将整块连加、连减彻底拆碎。

把所有正项剥离出来放进一个优先队列，负项放进另一个优先队列，按照类似构建哈夫曼树的方式，每次挑两个耗时最短的节点合并，可以直接将链深度从 $O(N)$ 压缩到 $\log$。

最后有一个关键的优化点。表达式中经常会出现形如 $(A+B) \times (A+B)$ 的完全相同的运算块，不难发现如果把它当成树来算，$A+B$ 会被重复计算两次。所以调度前先做一次同构判定，找出结构和叶子完全一致的子树。如果发现了就直接让父节点指向已经计算过的那块内存地址。

最终通过分数 $1416929$。

```cpp
#include <bits/stdc++.h>
using namespace std;

template<typename T>
inline void read(T &x) {
    x = 0;
    T f = 1;
    char c = getchar();
    while (c < '0' || c > '9') { if (c == '-') f = -1; c = getchar(); }
    while (c >= '0' && c <= '9') { x = x * 10 + (c ^ 48); c = getchar(); }
    x *= f;
}

template<typename T>
inline void write(T x, char ec = '\n') {
    if (x < 0) putchar('-'), x = -x;
    if (x > 9) write(x / 10, 0);
    putchar(x % 10 + '0');
    if (ec) putchar(ec);
}

template<typename T>
inline T qpow(T a, T b, T m) {
    T ans = 1;
    a %= m;
    while (b) {
        if (b & 1) ans = (ans * a) % m;
        a = (a * a) % m;
        b >>= 1;
    }
    return ans;
}

template<typename T>
inline T gcd(T a, T b) {
    return b ? gcd(b, a % b) : a;
}

struct Ev {
    int t, alu, op, a1, a2, a3;
};

unsigned int sd = 19980829;
inline unsigned int rnd() {
    sd ^= sd << 13;
    sd ^= sd >> 17;
    sd ^= sd << 5;
    return sd;
}

int ts[5];
char s[300], ops[300];
int va[26] = {0}, hs[26] = {0};
int nx = 1, opt = 0, nct = 0, ntp = 0;
int nop[1005] = {0}, nlc[1005] = {0}, nrc[1005] = {0}, nad[1005] = {0};
int ncp[1005] = {0}, nst[1005] = {0}, dtr[1005] = {0}, sz[1005] = {0}, val[1005] = {0};
int fpa[1005][300], fpct[1005] = {0};

int bnct, bnx;
int bnop[1005], bnlc[1005], bnrc[1005], bnad[1005], bnst[1005];

void bkup() {
    bnct = nct; bnx = nx;
    for (int i = 0; i <= nct; ++i) {
        bnop[i] = nop[i]; bnlc[i] = nlc[i]; bnrc[i] = nrc[i];
        bnad[i] = nad[i]; bnst[i] = nst[i];
    }
}

void rstr() {
    nct = bnct; nx = bnx;
    for (int i = 0; i <= nct; ++i) {
        nop[i] = bnop[i]; nlc[i] = bnlc[i]; nrc[i] = bnrc[i];
        nad[i] = bnad[i]; nst[i] = bnst[i];
    }
}

int pr(char c) {
    if (c == '+' || c == '-') return 1;
    if (c == '*' || c == '/') return 2;
    return 0;
}

void mknd() {
    char o = ops[--opt];
    int rc = nst[--ntp];
    int lc = nst[--ntp];
    int ux = ++nct;
    if (o == '+') nop[ux] = 1;
    if (o == '-') nop[ux] = 2;
    if (o == '*') nop[ux] = 3;
    if (o == '/') nop[ux] = 4;
    nlc[ux] = lc;
    nrc[ux] = rc;
    nad[ux] = nx++;
    nst[ntp++] = ux;
}

int gtcp(int ux) {
    if (nop[ux] == 0) return ncp[ux] = 0;
    int lc = gtcp(nlc[ux]);
    int rc = gtcp(nrc[ux]);
    ncp[ux] = ts[nop[ux]] + max(lc, rc);
    return ncp[ux];
}

struct QN {
    int cp, id, rv;
    bool operator>(const QN& o) const {
        if (cp != o.cp) return cp > o.cp;
        return rv > o.rv;
    }
};

int bhf(int* ar, int c, int op) {
    if (c == 1) return ar[0];
    priority_queue<QN, vector<QN>, greater<QN>> pq;
    for (int i = 0; i < c; ++i) pq.push({ncp[ar[i]], ar[i], (int)(rnd() % 1000000)});
    while (pq.size() > 1) {
        auto a = pq.top(); pq.pop();
        auto b = pq.top(); pq.pop();
        int nux = ++nct;
        nop[nux] = op;
        nlc[nux] = a.id;
        nrc[nux] = b.id;
        nad[nux] = nx++;
        ncp[nux] = max(a.cp, b.cp) + ts[op];
        pq.push({ncp[nux], nux, (int)(rnd() % 1000000)});
    }
    return pq.top().id;
}

void gpm(int u, int sg, int* P, int& pc, int* M, int& mc) {
    if (!u) return;
    if (nop[u] == 1) {
        gpm(nlc[u], sg, P, pc, M, mc);
        gpm(nrc[u], sg, P, pc, M, mc);
    } else if (nop[u] == 2) {
        gpm(nlc[u], sg, P, pc, M, mc);
        gpm(nrc[u], -sg, P, pc, M, mc);
    } else {
        if (sg == 1) P[pc++] = u;
        else M[mc++] = u;
    }
}

void gmd(int u, int sg, int* P, int& pc, int* M, int& mc) {
    if (!u) return;
    if (nop[u] == 3) {
        gmd(nlc[u], sg, P, pc, M, mc);
        gmd(nrc[u], sg, P, pc, M, mc);
    } else if (nop[u] == 4) {
        gmd(nlc[u], sg, P, pc, M, mc);
        gmd(nrc[u], -sg, P, pc, M, mc);
    } else {
        if (sg == 1) P[pc++] = u;
        else M[mc++] = u;
    }
}

int rbld(int u) {
    if (!u || nop[u] == 0) return u;
    if (nop[u] == 1 || nop[u] == 2) {
        int P[300], M[300];
        int pc = 0, mc = 0;
        gpm(u, 1, P, pc, M, mc);
        for (int i = 0; i < pc; ++i) P[i] = rbld(P[i]);
        for (int i = 0; i < mc; ++i) M[i] = rbld(M[i]);
        int rP = bhf(P, pc, 1);
        if (mc == 0) return rP;
        int rM = bhf(M, mc, 1);
        int nux = ++nct;
        nop[nux] = 2;
        nlc[nux] = rP;
        nrc[nux] = rM;
        nad[nux] = nx++;
        ncp[nux] = max(ncp[rP], ncp[rM]) + ts[2];
        return nux;
    } else if (nop[u] == 3 || nop[u] == 4) {
        int P[300], M[300];
        int pc = 0, mc = 0;
        gmd(u, 1, P, pc, M, mc);
        for (int i = 0; i < pc; ++i) P[i] = rbld(P[i]);
        for (int i = 0; i < mc; ++i) M[i] = rbld(M[i]);
        int rP = bhf(P, pc, 3);
        if (mc == 0) return rP;
        int rM = bhf(M, mc, 3);
        int nux = ++nct;
        nop[nux] = 4;
        nlc[nux] = rP;
        nrc[nux] = rM;
        nad[nux] = nx++;
        ncp[nux] = max(ncp[rP], ncp[rM]) + ts[4];
        return nux;
    }
    return u;
}

int ddp(int u) {
    if (!u) return 0;
    if (nop[u] == 0) {
        for (int i = 1; i < u; ++i) {
            if (val[i] && nop[i] == 0 && nad[i] == nad[u]) {
                val[u] = 0;
                return i;
            }
        }
        val[u] = 1;
        return u;
    }
    nlc[u] = ddp(nlc[u]);
    nrc[u] = ddp(nrc[u]);
    for (int i = 1; i < u; ++i) {
        if (val[i] && nop[i] == nop[u]) {
            if (nop[u] == 1 || nop[u] == 3) {
                if ((nlc[i] == nlc[u] && nrc[i] == nrc[u]) ||
                    (nlc[i] == nrc[u] && nrc[i] == nlc[u])) {
                    val[u] = 0;
                    return i;
                }
            } else {
                if (nlc[i] == nlc[u] && nrc[i] == nrc[u]) {
                    val[u] = 0;
                    return i;
                }
            }
        }
    }
    val[u] = 1;
    return u;
}

int ccp(int u) {
    if (!u || !val[u]) return 0;
    if (ncp[u] != -1) return ncp[u];
    if (nop[u] == 0) return ncp[u] = 0;
    int lc = ccp(nlc[u]);
    int rc = ccp(nrc[u]);
    return ncp[u] = ts[nop[u]] + max(lc, rc);
}

int csz(int u) {
    if (!u || !val[u]) return 0;
    if (sz[u] != -1) return sz[u];
    if (nop[u] == 0) return sz[u] = 0;
    return sz[u] = ts[nop[u]] + csz(nlc[u]) + csz(nrc[u]);
}

void ddt(int u, int p) {
    if (!u || !val[u] || nop[u] == 0) return;
    int cd = p + ts[nop[u]];
    if (cd > dtr[u]) {
        dtr[u] = cd;
        ddt(nlc[u], cd);
        ddt(nrc[u], cd);
    }
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int i, l = 0;
    char c;

    read(ts[1]); read(ts[2]); read(ts[3]); read(ts[4]);

    c = getchar();
    while (c <= ' ') c = getchar();
    while (c > ' ' && c != EOF) {
        s[l++] = c;
        c = getchar();
    }
    s[l] = '\0';

    for (i = 0; i < l; ++i) {
        if (s[i] >= 'A' && s[i] <= 'Z') hs[s[i] - 'A'] = 1;
    }
    for (i = 0; i < 26; ++i) {
        if (hs[i]) va[i] = nx++;
    }

    for (i = 0; i < l; ++i) {
        c = s[i];
        if (c >= 'A' && c <= 'Z') {
            ++nct;
            nop[nct] = 0;
            nad[nct] = va[c - 'A'];
            nst[ntp++] = nct;
        } else if (c == '(') {
            ops[opt++] = c;
        } else if (c == ')') {
            while (opt > 0 && ops[opt - 1] != '(') mknd();
            opt--;
        } else {
            while (opt > 0 && pr(ops[opt - 1]) >= pr(c)) mknd();
            ops[opt++] = c;
        }
    }
    while (opt > 0) mknd();

    int rto = nst[0];
    bkup();

    int bct = 2e9, bac = 0, brt = 0;
    Ev bans[1005], cans[1005];
    int cst[1005], fn[1005], rd[1005];

    double stm = clock();
    while ((clock() - stm) / CLOCKS_PER_SEC < 0.85) {
        rstr();
        int rt = rto;

        for (i = 0; i <= nct; ++i) ncp[i] = 0;
        gtcp(rt);
        rt = rbld(rt);

        for (i = 0; i <= nct; ++i) val[i] = 0;
        rt = ddp(rt);

        for (i = 0; i <= nct; ++i) fpct[i] = 0;
        for (i = 1; i <= nct; ++i) {
            if (val[i] && nop[i]) {
                fpa[nlc[i]][fpct[nlc[i]]++] = i;
                fpa[nrc[i]][fpct[nrc[i]]++] = i;
            }
        }

        for (i = 0; i <= nct; ++i) ncp[i] = -1;
        ccp(rt);

        for (i = 0; i <= nct; ++i) sz[i] = -1;
        csz(rt);

        for (i = 0; i <= nct; ++i) dtr[i] = -1;
        ddt(rt, 0);

        if (nop[rt] == 0) {
            bct = 0; bac = 0; brt = nad[rt];
            break;
        }

        for (int iter = 0; iter < 100; ++iter) {
            for (i = 1; i <= nct; ++i) {
                if (!val[i]) { cst[i] = 3; continue; }
                cst[i] = (nop[i] == 0) ? 3 : 0;
                fn[i] = 0;
            }

            int ctm = 0, t1 = 0, t2 = 0, r1 = 0, r2 = 0, act = 0, rct = 0;

            for (i = 1; i <= nct; ++i) {
                if (val[i] && nop[i] != 0 && cst[nlc[i]] == 3 && cst[nrc[i]] == 3) {
                    cst[i] = 1;
                    rd[rct++] = i;
                }
            }

            while (1) {
                if (r1 && t1 <= ctm) { 
                    cst[r1] = 3; fn[r1] = 1;
                    for (int k = 0; k < fpct[r1]; ++k) {
                        int p = fpa[r1][k];
                        if (val[p] && cst[nlc[p]] == 3 && cst[nrc[p]] == 3 && cst[p] == 0) {
                            cst[p] = 1; rd[rct++] = p;
                        }
                    }
                    r1 = 0; 
                }
                if (r2 && t2 <= ctm) { 
                    cst[r2] = 3; fn[r2] = 1;
                    for (int k = 0; k < fpct[r2]; ++k) {
                        int p = fpa[r2][k];
                        if (val[p] && cst[nlc[p]] == 3 && cst[nrc[p]] == 3 && cst[p] == 0) {
                            cst[p] = 1; rd[rct++] = p;
                        }
                    }
                    r2 = 0; 
                }

                if (fn[rt]) break;

                while (!r1 || !r2) {
                    int cnd = 0;
                    double mxp = -1.0;
                    for (i = 0; i < rct; ++i) {
                        int u = rd[i];
                        if (cst[u] == 1) {
                            double pri = 0;
                            if (iter == 0) pri = dtr[u] * 1e6 + ncp[u];
                            else if (iter == 1) pri = ncp[u] * 1e6 + dtr[u];
                            else if (iter == 2) pri = sz[u] * 1e6 + dtr[u];
                            else {
                                int rs = rnd() % 3;
                                double no = ((int)(rnd() % 10000) - 5000) * 1e-4 * 0.2;
                                if (rs == 0) pri = dtr[u] * (1.0 + no) + (rnd() % 10000) * 1e-2;
                                else if (rs == 1) pri = ncp[u] * (1.0 + no) + (rnd() % 10000) * 1e-2;
                                else pri = sz[u] * (1.0 + no) + (rnd() % 10000) * 1e-2;
                            }

                            if (pri > mxp) {
                                mxp = pri;
                                cnd = u;
                            }
                        }
                    }
                    if (!cnd) break;

                    cst[cnd] = 2;
                    int calu = (!r1) ? 1 : 2;
                    if (calu == 1) { r1 = cnd; t1 = ctm + ts[nop[cnd]]; }
                    else { r2 = cnd; t2 = ctm + ts[nop[cnd]]; }

                    cans[act].t = ctm;
                    cans[act].alu = calu;
                    cans[act].op = nop[cnd];
                    cans[act].a1 = nad[nlc[cnd]];
                    cans[act].a2 = nad[nrc[cnd]];
                    cans[act].a3 = nad[cnd];
                    act++;
                }

                int ntm = 2e9;
                if (r1 && t1 < ntm) ntm = t1;
                if (r2 && t2 < ntm) ntm = t2;
                if (ntm != 2e9) ctm = ntm;
            }

            if (ctm < bct) {
                bct = ctm;
                bac = act;
                for (i = 0; i < act; ++i) bans[i] = cans[i];
                brt = nad[rt];
            }
        }
    }

    for (i = 0; i < bac; ++i) {
        putchar('O'); putchar('P'); putchar(' ');
        write(bans[i].t, ' ');
        write(bans[i].alu, ' ');
        write(bans[i].op, ' ');
        write(bans[i].a1, ' ');
        write(bans[i].a2, ' ');
        write(bans[i].a3, '\n');
    }
    putchar('E'); putchar('N'); putchar('D'); putchar(' ');
    write(bct, ' ');
    write(brt, '\n');

    return 0;
}
```
