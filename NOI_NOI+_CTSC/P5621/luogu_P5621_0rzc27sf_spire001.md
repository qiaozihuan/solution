## P5621题解

### 分析
不难看出题目考察的是 cdq 分治优化 dp，首先对于常规的 cdq 分治优化 dp 的解决套路是：
1. 写出偏序关系（状态转移方程）。
2. 打出暴力（熟练的话可以忽略）。
3. 套用 cdq 分治模板。

对于这个题，我们分别记题目中的生命力、能量力、攻击力、防御力为 $a,b,c,d$。

那么就有偏序关系：
$$
a_i\ge a_j, b_i\ge b_j, c_i\ge c_j, d_i\ge d_j
$$

本题中大于还是小于对答案没有影响，为了方便树状数组实现，我们将其改为小于。

还有一个特殊之处是，本题的动态规划转移为四维偏序，所以需要使用 cdq 套 cdq 来优化 dp。

最后有一个需要注意的点，转移时多使用排序，需仔细分析回溯时，是否需要将数组返回原始状态，因此我强烈推荐对所有排序使用 `stable_sort` 而非 `sort`。

### 代码
```cpp
#include <iostream>
#include <cstring>
#include <algorithm>
#include <vector>
#define lowbit(x) (x & -(x))

using namespace std;

typedef long long LL;
constexpr int N = 100010;

int n, m, b[N], ln;
LL ans, c[N], _dp[N]; // 根据答案值域选择 long long

inline void add(const int x, const LL val) { for (int i = x; i <= n; i += lowbit(i)) c[i] = max(c[i], val); return; }
inline int ask(const int x) { LL res = 0; for (int i = x; i; i &= i - 1) res = max(res, c[i]); return res ? res : -N; }
inline void clear(const int x) { for (int i = x; i <= n; i += lowbit(i)) c[i] = 0; return; }

enum color { LEFT, RIGHT, NONE }; // 按照第一维标记

struct node {
  int a, b, c, d, id;
  LL val;
  enum color flag;

  inline bool operator == (const node &Q) const
  {
    return a == Q.a && b == Q.b && c == Q.c && d == Q.d;
  }
  bool operator < (const node &Q) const
  {
    return id < Q.id;
  }
  LL& dp()
  {
    return _dp[id]; // 巧妙的处理了排序后无法更新答案的难题
  }
} a[N], tmp[N];

void cdq2(const int, const int);
void cdq1(const int l, const int r)
{
  if (l == r) return;

  const int mid = (l + r) >> 1;
  cdq1(l, mid);

  for (int i = l; i <= mid; i++) tmp[i] = a[i], tmp[i].flag = LEFT;
  for (int i = mid + 1; i <= r; i++) tmp[i] = a[i], tmp[i].flag = RIGHT;

  stable_sort(tmp + l, tmp + r + 1, [&](const node &A, const node &B) {
    if (A.b != B.b) return A.b < B.b;
    if (A.c != B.c) return A.c < B.c;
    return A.d < B.d;
  }); // 按照第二维偏序关系排序

  cdq2(l, r);

  cdq1(mid + 1, r);
}

void cdq2(const int l, const int r)
{
  if (l == r) 
  {
    tmp[l].dp() = max(tmp[l].dp(), tmp[l].val);
    return;
  } // 初始化

  const int mid = (l + r) >> 1;
  cdq2(l, mid);

  auto cmp = [&](const node &A, const node &B) {
    if (A.c != B.c) return A.c < B.c;
    return A.d < B.d;
  }; // 按照第三维偏序关系排序

  stable_sort(tmp + l, tmp + mid + 1, cmp);
  stable_sort(tmp + mid + 1, tmp + r + 1, cmp);

  int i = l, j = mid + 1;

  while (j <= r) // 双指针转移 dp
  {
    while (i <= mid && tmp[i].c <= tmp[j].c)
    {
      if (tmp[i].flag == LEFT)
        add(tmp[i].d, tmp[i].dp());
      i++;
    }
    if (tmp[j].flag == RIGHT)
      tmp[j].dp() = max(tmp[j].dp(), tmp[j].val + ask(tmp[j].d));
    ans = max(ans, tmp[j].dp()); // 答案取最大值
    j++;
  }

  for (int p = l; p != i; p++) 
    if (tmp[p].flag == LEFT)
      clear(tmp[p].d);
  
  stable_sort(tmp + mid + 1, tmp + r + 1, [&](const node &A, const node &B) {
    if (A.b != B.b) return A.b < B.b;
    if (A.c != B.c) return A.c < B.c;
    return A.d < B.d;
  }); // 回复初始状态

  cdq2(mid + 1, r); // 优化 dp 需要后续遍历

  return;
}

int main()
{
  ios::sync_with_stdio(false);
  cin.tie(nullptr); cout.tie(nullptr);

  cin >> n; 

  for (int i = 1; i <= n; i++)
    cin >> tmp[i].a >> tmp[i].b >> tmp[i].c >> tmp[i].d >> tmp[i].val, b[i] = tmp[i].d, ans = max(ans, tmp[i].val); // 至少需要拿一个

  stable_sort(b + 1, b + n + 1); ln = unique(b + 1, b + n + 1) - b - 1;
  for (int i = 1; i <= n; i++) tmp[i].d = lower_bound(b + 1, b + ln + 1, tmp[i].d) - b; // 最后一位涉及到树状数组插入，需要离散化

  stable_sort(tmp + 1, tmp + n + 1, [&](const node &A, const node &B) {
    if (A.a != B.a) return A.a < B.a;
    if (A.b != B.b) return A.b < B.b;
    if (A.c != B.c) return A.c < B.c;
    return A.d < B.d;
  }); // 按第一维排序

  LL tot = 0;
  for (int i = 1; i <= n; i++)
  {
    tot += max(0ll, tmp[i].val); // 特别注意所有值相同的情况
    if (!(tmp[i] == tmp[i + 1]))
    {
      m++;
      a[m] = tmp[i];
      a[m].val = tot; 
      a[m].id = m;
      ans = max(ans, tot);
      tot = 0;
    }
  }

  if (m) cdq1(1, m); // 没有添加进去任何东西，就可以不同转移了

  cout << ans << endl; // 输出答案

  return 0;
}

/* 
这里展示了转移的进行，- 代表初始化, = 代表左区间转移右区间
1 2 3 4 5 6 7 8
-
= =
  -
= = = =
    -
    = =
      - 
= = = = = = = =
        -
        = =
          -
        = = = =
            -
            = =
              -
*/
```
