分块被卡了，呜呜。

留下 `bessie` 的步骤肯定使用的贪心，但发现不好扩展。

但可以用类似的思路，设 $f_{i,j}$ 为第 $i$ 个，匹配到了第 $j$ 个的数量。

转移十分的简单，可以用矩阵乘法优化，那么带修就可以直接套个线段树即可。

代码：
```cpp
#include <bits/stdc++.h>

const int N = 2e5 + 5;
typedef long long ll;
int n;
std::string s;
struct matrix {
  ll a[9][9];
};
inline matrix mul(const matrix &x, const matrix &y) {
  matrix z;
  memset(z.a, 0, sizeof(z.a));
  for (int i = 0; i < 9; ++i)
    for (int j = 0; j < 9; ++j)
      if (x.a[i][j])
        for (int k = 0; k < 9; ++k)
          z.a[i][k] += x.a[i][j] * y.a[j][k];
  return z;
}
inline matrix make_matrix(char c) {
  matrix res;
  memset(res.a, 0, sizeof(res.a));
  res.a[7][1] = 1, res.a[0][8] = 1, res.a[8][8] = 1;
 if (c == 'b') {
res.a[0][0] = 1, res.a[1][2] = 1, res.a[2][2] = 1, res.a[3][3] = 1,
res.a[4][4] = 1, res.a[5][5] = 1, res.a[6][6] = 1, res.a[7][7] = 1;
return res;
  }
  if (c == 'e') {
res.a[0][0] = 1, res.a[1][1] = 1, res.a[2][3] = 1, res.a[3][3] = 1,
res.a[4][4] = 1, res.a[5][5] = 1, res.a[6][0] = 1, res.a[6][8] = 1,
res.a[6][1] = 1, res.a[7][7] = 1;
return res;
  }
  if (c == 's') {
res.a[0][0] = 1, res.a[1][1] = 1, res.a[2][2] = 1, res.a[3][4] = 1,
res.a[4][5] = 1, res.a[5][5] = 1, res.a[6][6] = 1, res.a[7][7] = 1;
return res;
  }
  if (c == 'i') {
res.a[0][0] = 1, res.a[1][1] = 1, res.a[2][2] = 1, res.a[3][3] = 1,
res.a[4][4] = 1, res.a[5][6] = 1, res.a[6][6] = 1, res.a[7][7] = 1;
return res;
  }
  res.a[0][0] = 1, res.a[1][1] = 1, res.a[2][2] = 1, res.a[3][3] = 1,
  res.a[4][4] = 1, res.a[5][5] = 1, res.a[6][6] = 1, res.a[7][7] = 1;
  return res;
}
matrix a[N], m[N << 2], res;
inline void solve() {

  memset(res.a, 0, sizeof(res.a));
  res.a[0][1] = res.a[0][7] = 1;
  // for (int i = 1; i <= bl[n]; ++i)
  // res = mul(res, p[i]);

  std::cout << mul(res, m[1]).a[0][8] << '\n';
}
void change(int p, int l, int r, int x) {
	if(l == r) return m[p] = a[l], void();
	int mid = (l + r) >> 1;
	if(x <= mid) change(p << 1, l, mid, x);
	else change(p << 1 | 1, mid + 1, r, x);
	m[p] = mul(m[p << 1], m[p << 1 | 1]);
}
int main() {
  std::ios_base::sync_with_stdio(false);
  std::cin.tie(0), std::cout.tie(0);
  std::cin >> s;
  n = s.size(), s = ' ' + s;
  for (int i = 1; i <= n; ++i) {
a[i] = make_matrix(s[i]);
change(1, 1, n, i);
    // std::cerr << i << '\n';
  }
  // return 0;
  int Q;
  std::cin >> Q;
  solve();
  while (Q--) {
    int id;
    char c;
    std::cin >> id >> c;
    a[id] = make_matrix(c);
    change(1, 1, n, id);
    solve();
  }
  return 0;
}
```
