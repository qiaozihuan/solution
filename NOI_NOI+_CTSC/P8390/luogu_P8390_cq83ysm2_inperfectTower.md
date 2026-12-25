双调排序太难写了。我宁愿写奇偶归并排序也不会写双调排序的。

【数据删除】T4。

# 简介

本题不管怎样都是一个论文题。但是由于比较器的限制，双调排序很难写。幸运的是，发明双调排序的字母哥还发明了一个排序——奇偶归并排序。

奇偶归并排序分两个部分：奇偶归并和排序。

# 流程

## 奇偶归并

显然的，奇偶归并排序作为归并排序，奇偶归并也会合并两个有序数列。

奇偶归并的大致流程如下：

1. 对奇数下标的数和偶数下标的数分别归并排序；
2. 对 $(l + 1, l + 2), (l + 3, l + 4), (l + 5, l + 6), \cdots, (r - 2, r - 1)$ 执行题目讲的 `CMPSWP`。

实现中为了方便，我使用了 $O(N)$ 的额外空间进行第一步的分隔。

### 正确性证明

显然的，只要证明奇偶归并能够处理任何满足上面要求的 $01$ 序列就可以了（$\le x$ 记为 $0$，$> x$ 记为 $1$）。

假设左边有 $c_l$ 个 $0$，右边有 $c_r$ 个 $0$，可以发现奇数位置上的 $0$ 有 $\lceil \frac{c_l}{2} \rceil + \lceil \frac{c_r}{2} \rceil$ 个，偶数位置上的 $0$ 有 $\lfloor \frac{c_l}{2} \rfloor + \lfloor \frac{c_r}{2} \rfloor$ 个。


经过分类讨论，发现奇数位置上的 $0$ 的个数必然大于偶数位置上的 $0$ 的个数且相差至多 $2$。

-----

情况 1. 相差 $0$

此时序列已经排序好了。

-----

情况 2. 相差 $1$

此时序列也已经排序好了。

-----

情况 3. 相差 $2$

此时在最后一步扫描的过程中，会发现一个 $10$，交换成为 $01$，刚好排序。

-----

综上所述，在任何情况下奇偶归并都可以合并两个有序序列。

## 整个排序

奇偶归并排序的大体流程与普通归并排序完全相同，除了普通归并变成了奇偶归并。所以，如果归并排序是正确的且奇偶归并也是正确的，奇偶归并排序就是正确的。

# 如何处理 $n \ne 2^k$

这个问题在双调排序里处理较难，但是奇偶归并排序没有这个问题——它可以自由的加 padding。padding 永远会在最后几个。

本题实现中遇到了要交换 padding 的时候就忽略。

# 实现

```cpp
#include <bits/stdc++.h>
using namespace std;

struct node {
  int a, b;
};

int n, m, cur, arr[222], od[222], oc, ev[222], ec;
vector<node> v[111];

void oemerge(int l, int r, int ly) {
  if(l == r) {
    return ;
  }
  if(r - l == 1) {
    v[ly].push_back({arr[l], arr[r]});
    return ;
  }
  oc = ec = 0;
  for(int i = l; i <= r; i++) {
    if(i & 1) {
      od[++oc] = arr[i];
    }else {
      ev[++ec] = arr[i];
    }
  }
  int cur = l;
  for(int i = 1; i <= oc; i++) {
    arr[cur] = od[i];
    cur++;
  }
  for(int i = 1; i <= ec; i++) {
    arr[cur] = ev[i];
    cur++;
  }
  int mid = (l + r) >> 1;
  oemerge(l, mid, ly - 1);
  oemerge(mid + 1, r, ly - 1);
  oc = ec = 0;
  for(int i = l; i <= mid; i++) {
    od[++oc] = arr[i];
  }
  for(int i = mid + 1; i <= r; i++) {
    ev[++ec] = arr[i];
  }
  cur = l;
  int a = 1, b = 1;
  for(int i = 1; cur <= r; cur++, i++) {
    if(i & 1) {
      arr[cur] = od[a];
      a++;
    }else {
      arr[cur] = ev[b];
      b++;
    }
  }
  //*
  for(int i = l + 1; i < r; i += 2) {
    v[ly].push_back({arr[i], arr[i + 1]});
  }
  //*/
}

int main() {
  //freopen("symphony.in", "r", stdin);
  //freopen("symphony.out", "w", stdout);
  cin >> n;
  for(m = n; __builtin_popcount(m) != 1; m++) {
  }
  iota(arr + 1, arr + m + 1, 1);
  cur = 1;
  for(int i = 1; i <= m; i += 2) {
    v[cur].push_back({arr[i], arr[i + 1]});
  }
  for(int i = 2; i <= __builtin_ctz(m); i++) {
    cur += i;
    for(int j = (1 << i); j <= m; j += (1 << i)) {
      oemerge(j - (1 << i) + 1, j, cur);
    }
    /*
    for(int i = 1; i <= n; i++) {
      cout << arr[i] << ' ';
    }
    cout << '\n';
    //*/
  }
  cout << cur << '\n';
  for(int i = 1; i <= cur; i++) {
    for(auto j : v[i]) {
      if(j.a <= n && j.b <= n) {
        cout << "CMPSWP R" << j.a << " R" << j.b << ' ';
      }
    }
    cout << '\n';
  }
  return 0;
}
```

# 操作次数

对两个长度为 $2^{k - 1}$ 的序列合并需要 $T(k) = T(k - 1) + 1 = k$ 层，当 $n = 2^k$， 总共使用了 $1 + 2 + ... + k = \frac{k(k + 1)}{2}$ 层，足以通过本题。
