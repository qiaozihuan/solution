## P3769题解


### 分析
题目考察的是 cdq 分治优化 dp。

很模板的四维最长上升子序列，本题的动态规划转移为四维偏序，所以需要使用 cdq 套 cdq 来优化 dp。

需要注意，转移时多使用排序，需仔细分析回溯时，是否需要将数组返回原始状态，强烈推荐对所有排序使用 `stable_sort` 而非 `sort`。

### 代码

```cpp
#include <iostream>
#include <cstring>
#include <algorithm>
#include <vector>

#define lowbit(x) (x & -(x))

using namespace std;

constexpr int N = 100010;

int _dp[N], n, m, b[N], ln, ans, c[N];
inline void add(const int x, const int val) { for (int i = x; i <= n; i += lowbit(i)) c[i] = max(c[i], val); return; }
inline int ask(const int x) { int res = 0; for (int i = x; i; i &= i - 1) res = max(res, c[i]); return res; } // 树状数组维护最大前缀
inline void clear(const int x) { for (int i = x; i <= n; i += lowbit(i)) c[i] = 0; return; }

enum color { LEFT, RIGHT, NONE };

struct node {
  int a, b, c, d, id, val;
  enum color flag;

  inline bool operator == (const node &Q) const
  {
    return a == Q.a && b == Q.b && c == Q.c && d == Q.d;
  }
  bool operator < (const node &Q) const
  {
    return id < Q.id;
  }
  int& dp()
  {
    return _dp[id];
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
  }); // 按 b 排序

  cdq2(l, r);

  cdq1(mid + 1, r);
}

void cdq2(const int l, const int r)
{
  if (l == r) 
  {
    tmp[l].dp() = max(tmp[l].dp(), tmp[l].val);
    return;
  }

  const int mid = (l + r) >> 1;
  cdq2(l, mid);

  auto cmp = [&](const node &A, const node &B) {
    if (A.c != B.c) return A.c < B.c;
    return A.d < B.d;
  }; // 按 c 排序

  stable_sort(tmp + l, tmp + mid + 1, cmp);
  stable_sort(tmp + mid + 1, tmp + r + 1, cmp);

  int i = l, j = mid + 1;

  while (j <= r)
  {
    while (i <= mid && tmp[i].c <= tmp[j].c)
    {
      if (tmp[i].flag == LEFT)
        add(tmp[i].d, tmp[i].dp());
      i++;
    }
    if (tmp[j].flag == RIGHT)
      tmp[j].dp() = max(tmp[j].dp(), tmp[j].val + ask(tmp[j].d));
    ans = max(ans, tmp[j].dp());
    j++;
  }

  for (int p = l; p != i; p++) 
    if (tmp[p].flag == LEFT)
      clear(tmp[p].d);
  
  stable_sort(tmp + mid + 1, tmp + r + 1, [&](const node &A, const node &B) {
    if (A.b != B.b) return A.b < B.b;
    if (A.c != B.c) return A.c < B.c;
    return A.d < B.d;
  }); // 恢复初始状态

  cdq2(mid + 1, r);

  return;
}

int main()
{
  ios::sync_with_stdio(false);
  cin.tie(nullptr); cout.tie(nullptr);

  cin >> n; 

  for (int i = 1; i <= n; i++)
    cin >> tmp[i].a >> tmp[i].b >> tmp[i].c >> tmp[i].d, b[i] = tmp[i].d;

  stable_sort(b + 1, b + n + 1); ln = unique(b + 1, b + n + 1) - b - 1;
  for (int i = 1; i <= n; i++) tmp[i].d = lower_bound(b + 1, b + ln + 1, tmp[i].d) - b; // 第四位需要离散化

  stable_sort(tmp + 1, tmp + n + 1, [&](const node &A, const node &B) {
    if (A.a != B.a) return A.a < B.a;
    if (A.b != B.b) return A.b < B.b;
    if (A.c != B.c) return A.c < B.c;
    return A.d < B.d;
  }); // 初始按 a 排序

  int tot = 0;
  for (int i = 1; i <= n; i++)
  {
    tot++; 
    if (!(tmp[i] == tmp[i + 1])) // 去重操作
    {
      m++;
      a[m] = tmp[i];
      a[m].val = tot; 
      a[m].id = m;
      ans = max(ans, tot);
      tot = 0;
    }
  }

  cdq1(1, m);

  cout << ans << endl;

  return 0;
}

/*
begin: 2024年6月12日14:26:32
debug: 2024年6月12日14:50:44
finish: 2024年6月12日15:11:09
stable_sort 的重要性 ...
*/

```
