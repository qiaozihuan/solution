## 题意

云云。

## 题解

考虑将一些元素取相反数（取反），使得总贡献增大。

### 如何确定哪些元素取反？

先将矩阵拍到区间上（就是一行行接起来），再将所有元素升序排序。

总是一整行或一整列同时取反，于是，问题转变为：使用若干长为 $R$ 或 $C$ 的区间不重不漏地覆盖大区间的前缀，将覆盖部分取反，求最大总贡献。

跑一趟 DP，算出合法的右端点。

注意力惊人：产生最大总贡献的端点，一定是负数部分最后一个（如果存在），或正数部分第一个（如果存在）。~~证明显然。~~

### 如何较少次操作完成取反？

题目所给定的操作可以将任意合法元素移动到任意合法位置。

不妨将这些元素都移动到第 $1$ 行或第 $1$ 列，然后进行一次取反。

假如需移至第 $1$ 行，每一轮取反，待操作的元素序列为 $\{ mdf_{1 \sim cntMdf} \}$，要将第 $i$ 个元素移动到第 $1$ 行第 $i$ 列。

那么，每个元素最劣经过如下操作：

1. 从第 $1$ 行移出（若已经位于第 $1$ 行）；
2. 移动到对应列；
3. 移动回第 $1$ 行；
4. 后续至多 $2$ 次取反；

那么，总操作数 $\le 5 \cdot RC$。

## 代码

~~为什么这么像 std 捏？俺真是手搓的~~

注意，俺实现时下标是从 $0$ 开始滴。

```c++
#include <bits/stdc++.h>

namespace SLV {
#define dep(i, st, ed) for (int i = (st), _##i = (ed); i < _##i; ++i)
#define eb emplace_back
#define fi first
#define se second
#define gc() (p1 == p2 && (p2 = (p1 = buf) + fread(buf, 1, 1 << 19, stdin), p1 == p2) ? EOF : *(p1++))
using namespace std;
using pii = pair<int, int>;
namespace IO { char buf[1 << 19], *p1 = buf, *p2 = buf; template<typename T> void read(T &x) { x = 0; char c = gc(); bool f = false; while (!isdigit(c)) f = (c == '-'), c = gc(); while (isdigit(c)) x = (x << 1) + (x << 3) + (c ^ 48), c = gc(); if (f) x = -x; } template<typename T, typename ...Nxt> void read(T &x, Nxt &...pre) { read(x), read(pre...); } } using namespace IO;

constexpr int N = 110;

/*
mmp[]:  将 mat[] 拍到区间上
sum[]:  mmp[] 的前缀和
pre[]:  记录 DP 转移
mdf[]:  取反操作的左端点
*/
int n, m, mat[N][N], mmp[N * N], sum[N * N], tmp[N], ansSum;
int cntNeg, pre[N * N], mdf[N * N], cntMdf;
bitset<N> vis[N];
vector<pii> coor;
vector<string> ansOpt;
char tns[42];

int qSum(int l, int r) { return l <= r ? (sum[r] - (l ? sum[l - 1] : 0)) : 0; }

// [0, x) 取相反数后的矩阵和
int evaluate(int x) { return qSum(x, n * m - 1) - qSum(0, x - 1); }

pii find(int x) {
    dep(i, 0, n) dep(j, 0, m) if (!vis[i][j] && mat[i][j] == x)
        return vis[i][j] = true, make_pair(i, j);
    return {-1, -1};
}

void rotRow(int row, int k) {
    dep(j, 0, m) tmp[(j + k) % m] = mat[row][j];
    dep(j, 0, m) mat[row][j] = tmp[j];
    for (pii &p: coor) if (p.fi == row) (p.se += k) %= m;
    sprintf(tns, "rotR %d %d", row + 1, k);
    ansOpt.eb(tns);
}

void rotCol(int col, int k) {
    dep(i, 0, n) tmp[(i + k) % n] = mat[i][col];
    dep(i, 0, n) mat[i][col] = tmp[i];
    for (pii &p: coor) if (p.se == col) (p.fi += k) %= n;
    sprintf(tns, "rotS %d %d", col + 1, k);
    ansOpt.eb(tns);
}

void negRow(int row) {
    dep(j, 0, m) mat[row][j] = -mat[row][j];
    sprintf(tns, "negR %d", row + 1);
    ansOpt.eb(tns);
}

void negCol(int col) {
    dep(i, 0, n) mat[i][col] = -mat[i][col];
    sprintf(tns, "negS %d", col + 1);
    ansOpt.eb(tns);
}

void angRow() { // 将要取反的元素移到第一行
    dep(i, 0, coor.size()) {
        int dif = i - coor[i].se;
        if (dif < 0) dif += m;
        if (!coor[i].fi) rotCol(coor[i].se, 1); // 从第一行移出
        if (dif) rotRow(coor[i].fi, dif);       // 移动到对应列
        rotCol(coor[i].se, n - coor[i].fi);     // 移动回第一行
    }
}

void angCol() { // 大致同上
    dep(i, 0, coor.size()) {
        int dif = i - coor[i].fi;
        if (dif < 0) dif += n;
        if (!coor[i].se) rotRow(coor[i].fi, 1);
        if (dif) rotCol(coor[i].se, dif);
        rotRow(coor[i].fi, m - coor[i].se);
    }
}

int main() {
    read(n, m);
    dep(i, 0, n) dep(j, 0, m) read(mat[i][j]), mmp[m * i + j] = mat[i][j];

    sort(mmp, mmp + n * m);
    memset(pre, -1, sizeof(pre));
    pre[0] = 0;
    dep(i, 0, n * m) {
        cntNeg += (mmp[i] < 0);
        sum[i] = (i ? sum[i - 1] : 0) + mmp[i];
        if (!~pre[i]) continue;
        pre[i + n] = pre[i + m] = i;
    }

    int x, a = -1, b = -1;
    dep(i, 0, n * m) {
        if (!~pre[i]) continue;
        if (i <= cntNeg) a = i;
        if (i >= cntNeg && b == -1) b = i;
    }
    if (a == -1) x = b;
    else if (b == -1) x = a;
    else x = (evaluate(a) > evaluate(b) ? a : b);

    ansSum = evaluate(x);
    while (x) mdf[++cntMdf] = x, x = pre[x];
    mdf[++cntMdf] = 0;
    reverse(mdf + 1, mdf + 1 + cntMdf);

    dep(i, 1, cntMdf) {
        memset(vis, 0, sizeof(vis));
        coor.clear();
        dep(j, mdf[i], mdf[i + 1]) coor.eb(find(mmp[j]));
        if (mdf[i + 1] - mdf[i] == n)
            angCol(), negCol(0);    // 列取反
        else
            angRow(), negRow(0);    // 行取反
    }

    printf("%d %d\n", ansSum, ansOpt.size());
    for (const auto &i: ansOpt) puts(i.c_str());
    return 0;
}
} // namespace SLV

int main() { return SLV::main(); }
```
