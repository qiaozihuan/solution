## P10690 题解

### 前言
我真傻，真的，看到这道题，这不很显然是通过前缀异或和转化成 01trie 问题吗？
诶？竟然是整个区间询问，那这复杂度不就是 $O(NM\log _2N)$ 了吗？
然后一算，大概要做 $7\times 10^8$ 次运算，应该能过。。。

交了十几次，怎么过不了？卡卡常数试试？？？

沉思良久，我发现这道题只给一秒就说明有更好的办法。。。

### 解题思路

首先一段连续区间的最大值，可以转化为异或前缀和后取两个点的最大值。
这个可以用 01trie 维护，然而询问很耗时，因为需要枚举某一边的端点。

这种询问很费时的题目，大抵都和预处理有点关系。

但是全部预处理显然不太行，所以考虑分块。。。
~~建议管理员添加“分块”标签。。。~~

$ma_{i,j}$ 表示从第 $j$ 个数到第 $i$ 个块中间的最大答案。

为了不必要的麻烦，到第 $i$ 个块的距离表示为到第 $i$ 个块的开头的距离。

~~把表示右端点的 $i$ 放在数组的第一维，是因为一些玄学原因，不喜勿喷。。。~~

那么 $ma_{i, j}$ 就可以由 $ma_{i,j+1}$ 以及一边拿 $a_{j-1}$ 时整个区间（注意不是 $a_j$）的最大值推出。

在询问的时候找到 $r$ 的左端点（这里就可以看出取块的起点而不是终点的好处了），$O(1)$ 得到已处理的最大值，然后再在这个块里暴力枚举其他未处理的右端点。  
当然，$l, r$ 在一个块内就直接暴力。

现在推一下复杂度，设块长为 $B$，则有 $\frac{N}{B}$ 个块。

预处理是 $O(\frac{N^2\log _2N}{B})$ 的。询问是 $O(M\times B)$ 的。

由于预处理的复杂度带了一个小于 $1$ 的常数，所以取 $B$ 等于 $\sqrt N$ 是比较优的。

最后复杂度 $O(N^{1.5}\log _2N)$。

所以就可以写出代码了，还有一些小细节在注释里呈现。。。

### AC 代码
```cpp
#include <iostream>
#include <cstring>
#include <algorithm>
#include <vector>
#include <cassert>

using namespace std;

typedef long long LL;

constexpr int N = 12010;
constexpr int K = 30; // K = 30 最大可以表示 2147483647
constexpr int M = 120; // 块长

int n, T, lstans, rt[N], tot(1), cnt(0), a[N];

int st[M], ed[M], pos[N], ma[M][N];
int block, t;
void pre()
{
  block = __builtin_sqrt(n); // 预处理块长
  t = n / block + bool(n % block);
  for (int i = 1; i <= t; i++)
    st[i] = ed[i - 1] + 1,
    ed[i] = st[i] + block - 1;
  ed[t] = n;
  
  for (int i = 1; i <= t; i++)
    for (int j = st[i]; j <= ed[i]; j++)
      pos[j] = i;

  return;
}

struct trie{
  int nums[N * 31 * 2];
  int child[2][N * 31 * 2];
  
  void insert(const int x) // 01trie 可持久化
  {
    int lp = rt[cnt];
    rt[++cnt] = ++tot;
    int p = rt[cnt];

    for (int i = K; ~i; i--)
    {
      const int bit = x >> i & 1;
      
      if (!child[bit][p]) 
        child[bit][p] = ++tot;
      child[!bit][p] = child[!bit][lp];
      
      p = child[bit][p]; lp = child[bit][lp];
      nums[p] = nums[lp] + 1; // 值放在儿子上，就是说根节点不存值
    }

    return;
  }

  int ask(const int l, const int r, const int val) // 询问
  {
    int p = rt[r + 1], lp = rt[l]; // 最开始插入了一个 0
    // 所以是 p = rt[r + 1], lp = rt[l]
    // lp 指的是左端点代表的子树
    int res = 0;

    for (int i = K; ~i; i--)
    {
      const int bit = val >> i & 1;

      if (nums[child[!bit][p]] - nums[child[!bit][lp]] > 0)
      {
        res |= 1 << i; // 异或，贪心
        p = child[!bit][p];
        lp = child[!bit][lp];
      }
      else 
      {
        p = child[bit][p];
        lp = child[bit][lp];
      }
    }

    return res;
  }

} bt;

void bl()
{
  for (int i = 1; i <= t; i++)
  {
    ma[i][st[i]] = a[st[i]] ^ a[st[i] - 1]; // 预处理
    for (int j = st[i] - 1; j >= 1; j--)
      ma[i][j] = max(ma[i][j + 1], bt.ask(j - 1, st[i], a[j - 1])); // a[j - 1] 而不是 a[j]
//    assert(!lstans);
  }
  
  return;
}

int main()
{
  
  ios::sync_with_stdio(false);
  cin.tie(nullptr); cout.tie(nullptr);

  cin >> n >> T; pre();

  bt.insert(0); // a[0]

  for (int i = 1; i <= n; i++)  
    cin >> a[i];

  for (int i = 1; i <= n; i++)
  {
    a[i] ^= a[i - 1]; // 异或前缀和
    bt.insert(a[i]); // 插入
  }

  bl(); // 预处理
  
  while (T--)
  {
    int l, r;

    LL x, y; // 开了 long long 避免麻烦
    
    cin >> x >> y;

    l = min(((x + lstans) % n + n) % n + 1, ((y + lstans) % n + n) % n + 1); // 我觉得 x, y 可能是 2147483647 或 -2147483648, 不知道出题人有没有这么干
    r = max(((x + lstans) % n + n) % n + 1, ((y + lstans) % n + n) % n + 1);

    int res = 0;
    
    if (pos[r] > pos[l]) // 在不同的块
    { 
      res = ma[pos[r]][l];
      for (int i = r; i >= st[pos[r]]; i--)
        res = max(res, bt.ask(l - 1, i, a[i]));
    }
    else // 暴力
    {
      for (int i = r; i >= l; i--)
        res = max(res, bt.ask(l - 1, i, a[i]));
    }

    cout << (lstans = res) << '\n';
  }

  return 0;
}
```
