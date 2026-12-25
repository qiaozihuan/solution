## 前言

侧翻。

UPD on 26/8/31：修复证明部分中的 typo，添加了分讨部分的分点以免混淆。

## Solution

最优子序列问题，显然很能 DP，粗浅一想只能设计出形如 $f_{i,j}$ 表示子序列结尾为 $i$，字符序列结尾为 $s_j$ 时的最大子序列长度这样的状态。

但是这个 DP 由于状态数过多，是没有前途的，必须精简状态。

考虑只设一维的状态，$f_i$ 表示子序列结尾为 $i$ 时的最大子序列长度。

乍一看感觉很不对，最优解很有可能是从前面一个短一点的转移而来的，你这只记最大值会导致漏掉很多可能的子序列啊。

这里就有个反直觉的结论，以第 $i$ 个位置结尾的最长子序列，必然可以从结尾为第 $j(j\lt i)$ 个位置结尾的最长子序列转移而来。

:::info[证明]{open}
采用反证法。

设第一个不符合这个结论的子序列在 $x$ 结尾，其从 $y(y<x)$ 转移而来，记这个子序列为 $b_1,b_2,b_3,\dots,b_{f_x-1},b_{f_x}$，有 $b_{f_x-1}=y,b_{f_x}=x$。

记以 $y$ 结尾的最长合法子序列为 $c_1,c_2,c_3,\dots,c_{f_y}$，有 $c_{f_y}=y$。

由于 $b$ 序列没有从最长子序列转移而来，所以有 $f_x\le f_y$。

进行分讨：

1：若 $a_{b_{{f_x}-1}}=a_{b_{f_x}}$，即 $a_y=a_x$，即 $a_{c_{f_y}}=a_y=a_x$，那么显然 $c_1,c_2,c_3,\dots,c_{{f_y}-1},x$ 也是一个合法的子序列，长度 $f_y$，不劣。

2：若 $a_{b_{{f_x}-1}}<a_{b_{f_x}}$，即 $a_y<a_x$，即中间的符号是 $<$。

由于 $f_x \le f_y$，显然存在 $c_{f_x}$，且 $a_{c_{{f_x}-1}}<a_{c_{f_x}}$。

2.1：如果 $a_{c_{{f_x}-1}}<a_x$ 那么这里直接接上，长度 $f_x$，不劣。

2.2：如果 $a_{c_{{f_x}-1}} \ge a_x$ 那么有 $a_{c_{{f_x}-1}} \ge a_x > a_y$。

如果在子序列 $c$ 的第 $f_x$ 项到第 $f_y$ 项之间没有两个元素满足 $a_{c_i}>a_{c_{i+1}}$ 的话，那么 $a_{c_{{f_x}-1}} > a_y$ 显然就是不合法的，所以在 $f_y$ 之前一定有大于号。

考虑第一个出现 $a_{c_{w-1}}>a_{c_w}$ 的位置 $w(w>f_x)$，显然，由于是第一个出现的大于号，所以它前面的元素是单调不降的，所以 $a_{c_{f_x}}\le a_{c_{w-1}}$。且有 $a_x \le a_{c_{{f_x}-1}}<a_{c_{f_x}}$，所以 $a_{c_{w-1}}>a_x$，这里就可以接上，长度 $w$，更优。

3：对于 $a_{b_{{f_x}-1}}>a_{b_{f_x}}$，证明是相似的。

综上所述，不可能存在这样的 $x$，证毕。
:::

证明完了，数据结构优化 DP 转移是容易的，三个 DS 分别维护要求下一位更小/更大/等于的 DP 值并加速转移，前两个 DS 是线段树或者树状数组，等于的那个 DS 是数组。

## Code

```cpp
#include <bits/stdc++.h>
#define nmf(i, s, e) for (int i = s; i <= e; i++)
#define ref(i, s, e) for (int i = s; i >= e; i--)
using namespace std;
typedef long long LL;
typedef unsigned long long uLL;
int n, k;
int a[500005];
char b[500005];
struct info
{
    pair<int, int> mx;
    info operator+(const info &x)
    {
        return {max(mx, x.mx)};
    }
};

class Segment_Tree
{
private:
    info tree[4000006];
    void pushup(int id)
    {
        tree[id] = tree[id << 1] + tree[id << 1 | 1];
    }

public:
    void build(int id, int l, int r)
    {
        if (l == r)
        {
            tree[id].mx = make_pair(-1, -1);
            return;
        }
        int mid = (l + r) >> 1;
        build(id << 1, l, mid);
        build(id << 1 | 1, mid + 1, r);
        pushup(id);
    }
    void upd(int id, int l, int r, int pos, info val)
    {
        if (l == r)
        {
            tree[id] = val;
            return;
        }
        int mid = (l + r) >> 1;
        if (pos <= mid)
            upd(id << 1, l, mid, pos, val);
        else
            upd(id << 1 | 1, mid + 1, r, pos, val);
        pushup(id);
    }
    info query(int id, int l, int r, int ql, int qr)
    {
        if (ql > qr)
            return {{-1, -1}};
        if (ql <= l && r <= qr)
            return tree[id];
        int mid = (l + r) >> 1;
        info ret = {{-1, -1}};
        if (ql <= mid)
            ret = ret + query(id << 1, l, mid, ql, qr);
        if (qr > mid)
            ret = ret + query(id << 1 | 1, mid + 1, r, ql, qr);
        return ret;
    }
} tr[2];
pair<int, int> feq[1000006];
int f[500005];
int from[500005];
void upd(int i, pair<int, int> v)
{
    if (v.first + 1 > f[i])
    {
        f[i] = v.first + 1;
        from[i] = v.second;
    }
}

void print(int i)
{
    if (i == 0)
        return;
    print(from[i]);
    cout << a[i] << ' ';
}

void solve()
{
    cin >> n >> k;
    nmf(i, 1, n) cin >> a[i];
    nmf(i, 1, k) cin >> b[i];
    tr[0].build(1, 1, 1000000);
    tr[1].build(1, 1, 1000000);
    int ans = 0;
    nmf(i, 1, n)
    {
        upd(i, {0, 0});
        upd(i, tr[0].query(1, 1, 1000000, 1, a[i] - 1).mx);
        upd(i, tr[1].query(1, 1, 1000000, a[i] + 1, 1000000).mx);
        upd(i, feq[a[i]]);
        if (b[(f[i] - 1) % k + 1] == '<')
            tr[0].upd(1, 1, 1000000, a[i], {{f[i], i}});
        else if (b[(f[i] - 1) % k + 1] == '>')
            tr[1].upd(1, 1, 1000000, a[i], {{f[i], i}});
        else
            feq[a[i]] = max(feq[a[i]], {f[i], i});
        ans = max(ans, f[i]);
    }
    cout << ans << endl;
    nmf(i, 1, n) if (f[i] == ans)
    {
        return print(i);
    }
    return;
}
signed main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    solve();
    return 0;
}
```
