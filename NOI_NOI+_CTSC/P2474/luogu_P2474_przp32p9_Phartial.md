相等关系可以简单的用并查集缩点，缩点后我们就得到了一个最长路 $\le 3$ 的 DAG。

考虑枚举放在右边的两个砝码 $C,D$，并枚举天平上的四个砝码的值 $v_A,v_B,v_C,v_D$。

对 DAG 上的每个点 $i$，我们维护它的可能最小值 $l_i$ 和可能最大值 $r_i$，那么就可以从 $A,B,C,D$ 出发进行 dfs，并在 dfs 的过程中根据大小关系更新 $l_i$ 与 $r_i$（如果是无效更新的话可以直接退出）。最后校验该方案是否矛盾，即可确定这组方案是否合法。若合法，更新 $v_A+v_B$ 和 $v_C+v_D$ 的大小关系，如果只存在一种大小关系，就可以将其累加进对应的答案。

总时间复杂度 $\mathcal{O}(n^3v^4)$，本题中 $v=3$。

```cpp
#include <iostream>
#include <numeric>

using namespace std;

const int kN = 51;

int n, d0, d1, f[kN], vl[kN], vr[kN], s[3];
char a[kN][kN], ra[kN][kN];
bool ir[kN];

int F(int x) { return x == f[x] ? x : (f[x] = F(f[x])); }
bool D(int x, int l, int r) {
  if (l <= vl[x] && vr[x] <= r) {
    return 1;
  }
  vl[x] = max(vl[x], l), vr[x] = min(vr[x], r);
  if (vl[x] > vr[x]) {  // 矛盾
    return 0;
  }
  for (int i = 1; i <= n; ++i) {
    if (ir[i] && (ra[x][i] == '+' && !D(i, 1, vr[x] - 1) || ra[x][i] == '-' && !D(i, vl[x] + 1, 3))) {
      return 0;
    }
  }
  return 1;
}

int main() {
  ios_base::sync_with_stdio(0), cin.tie(0);
  cin >> n >> d0 >> d1;
  for (int i = 1; i <= n; ++i) {
    for (int j = 1; j <= n; ++j) {
      cin >> a[i][j];
    }
  }
  iota(f + 1, f + n + 1, 1);
  for (int i = 1; i <= n; ++i) {
    for (int j = 1; j <= n; ++j) {
      if (a[i][j] == '=') {
        f[F(i)] = F(j);
      }
    }
  }
  for (int i = 1; i <= n; ++i) {
    for (int j = 1; j <= n; ++j) {
      ra[i][j] = '?';
    }
  }
  for (int i = 1; i <= n; ++i) {
    if (ir[i] = (i == F(i))) {
      for (int j = 1; j <= n; ++j) {
        if (F(j) == i) {
          for (int k = 1; k <= n; ++k) {
            if (F(k) != i && a[j][k] != '?') {
              ra[i][F(k)] = a[j][k];  // 缩点
            }
          }
        }
      }
    }
  }
  for (int d2 = 1; d2 <= n; ++d2) {
    if (d2 != d0 && d2 != d1) {
      for (int d3 = d2 + 1; d3 <= n; ++d3) {
        if (d3 != d0 && d3 != d1) {
          int p = -1;
          for (int v0 = 1; v0 <= 3 && p != -2; ++v0) {
            for (int v1 = 1; v1 <= 3 && p != -2; ++v1) {
              for (int v2 = 1; v2 <= 3 && p != -2; ++v2) {
                for (int v3 = 1; v3 <= 3 && p != -2; ++v3) {
                  for (int i = 1; i <= n; ++i) {
                    vl[i] = 1, vr[i] = 3;
                  }
                  if (D(F(d0), v0, v0) && D(F(d1), v1, v1) && D(F(d2), v2, v2) && D(F(d3), v3, v3)) {  // 校验方案是否合法
                    // 更新大小关系，-2 表示存在多种关系，此时可直接退出
                    if (v0 + v1 > v2 + v3) {
                      p = (p == -1 || p == 0 ? 0 : -2);
                    } else if (v0 + v1 == v2 + v3) {
                      p = (p == -1 || p == 1 ? 1 : -2);
                    } else {
                      p = (p == -1 || p == 2 ? 2 : -2);
                    }
                  }
                }
              }
            }
          }
          if (p >= 0) {  // 更新答案
            ++s[p];
          }
        }
      }
    }
  }
  cout << s[0] << ' ' << s[1] << ' ' << s[2];
  return 0;
}
```
