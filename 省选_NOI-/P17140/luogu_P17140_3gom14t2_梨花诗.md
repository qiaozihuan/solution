呃呃呃。不知道考场上在干啥，一眼就会了 $O(nm^2k)$ 然后前缀和优化的 $O(nmk)$ 也想到了，但是时间比较紧，空间开不下，一直认为不是正解。反正没用滚动数组成功获得 40 分。还有人类吗。

说下考场思路吧。

首先按照左端点排个序，然后考虑他就是让你不能存在某个点被大于两次覆盖，然后相邻的线段必须有交，这就能直接 dp 了，具体来讲 $f_{i, l, r, k}$ 表示我们考虑到第 $i$ 个线段，下一个线段的左端点在 $[l, r]$ 范围内就是合法的，总共选了 $k$ 条的方案数。

不难发现是可以直接把 $i$ 扔掉的。然后我也意识到了可以前缀和优化，不过就是没有先枚举 $k$ 然后滚动一下。

然后放一个没有滚动也没有前缀和优化的代码吧。

```cpp
#include<bits/stdc++.h>
#define rep(i, a, b) for(int i = (a); i <= (b); i ++ )
#define repf(i, a, b) for(int i = (a); i >= (b); i -- )
using namespace std;
const int N = 3005;
const int M = 1005;
const int P = 998244353;
typedef long long ll;
void init(int c, int t)
{
    return;
}
struct node
{
    int l, r;
} a[N];
bool cmp(node A, node B) { return A.l < B.l; }
int f[1001][1001][201];
ll ans[222];
std::vector<int> segment(int n, int m, int k, std::vector<int> l, std::vector<int> r)
{
    memset(ans, 0, sizeof ans); memset(f, 0, sizeof f);
    rep(i, 1, n) a[i] = {l[i-1], r[i-1]}; sort(a + 1, a + 1 + n, cmp);
    if(k>=2)
    {
        int r = 0;
        rep(i, 1, n) rep(j, i + 1, n)
        {
            if(a[j].l <= a[i].r)
            {
                r ++; int x = min(a[i].r, a[j].r), y = max(a[i].r, a[j].r); x ++;
                if(x <= y) { f[x][y][2] ++; }
            }
        }
        ans[2] = r;
    }
    rep(K, 3, k)
    {
        rep(i, 1, n)
        {
            rep(l, 1, a[i].l) rep(r, a[i].l, m) if(f[l][r][K-1])
            {
                int nr = max(r, a[i].r), nl = min(r, a[i].r) + 1;
                ans[K] += f[l][r][K - 1];
                if(nl <= nr)
                {
                    f[nl][nr][K] = ((ll)f[nl][nr][K]+f[l][r][K-1])%P;
                }
            }
        }
        ans[K] %= P;
    }
    vector<int> res(k+1, 0); rep(i, 2, k) res[i] = ans[i]; res[1] = n;
    return res;
}
```

最后放个正解。

```cpp
#include<bits/stdc++.h>
#define rep(i, a, b) for(int i = (a); i <= (b); i ++ )
#define repf(i, a, b) for(int i = (a); i >= (b); i -- )
using namespace std;
const int N = 3005;
const int M = 1005;
const int P = 998244353;
typedef long long ll;
void init(int c, int t)
{
    return;
}
struct node
{
    int l, r;
} a[N];
bool cmp(node A, node B) { return A.l < B.l; }
int f[2][1001][1001];
ll ans[222], pre[1001][1001];
std::vector<int> segment(int n, int m, int k, std::vector<int> l, std::vector<int> r)
{
    memset(ans, 0, sizeof ans); memset(f, 0, sizeof f);
    rep(i, 1, n) a[i] = {l[i-1], r[i-1]}; sort(a + 1, a + 1 + n, cmp);
    if(k>=2)
    {
        int r = 0;
        rep(i, 1, n) rep(j, i + 1, n)
        {
            if(a[j].l <= a[i].r)
            {
                r ++; int x = min(a[i].r, a[j].r), y = max(a[i].r, a[j].r); x ++;
                if(x <= y) { f[0][x][y] ++; }
            }
        }
        ans[2] = r;
    }
    rep(K, 3, k)
    {
        memset(f[K&1], 0, sizeof(f[K&1]));
        rep(r, 1, m)
        {
            pre[0][r] = 0;
            rep(l, 1, r) pre[l][r] = pre[l-1][r] + f[(K-1)&1][l][r], pre[l][r]%=P;
        }
        rep(i, 1, n)
        {
            rep(r, a[i].l, m)
            {
                ll w = pre[a[i].l][r]; if(! w) continue; ans[K] += w;
                int nr = max(r, a[i].r), nl = min(r, a[i].r) + 1;
                if(nl <= nr)
                {
                    f[K&1][nl][nr] = ((ll)f[K&1][nl][nr]+w)%P;
                }
            }
        }
        ans[K] %= P;
    }
    vector<int> res(k+1, 0); rep(i, 2, k) res[i] = ans[i]; res[1] = n;
    return res;
}
```

说实话很不理解为什么数据范围这么给，至少 $O(nm^2k)$ 可以稍微多给一点点吧，让我一直认为不是正解。
