设白格期望步数为 $E$，白格个数为 $B$，第 $i$ 个白格期望步数为 $e_i$，那么
$$
E=\frac{\sum_{i=1}^B e_i}{B}
$$

当我们被随机甩到一个白格时，有两种方法继续：
+ 移动到当前最近的白格，然后回去，设该移动距离为 $s_i$，有
  + 若有相邻白格，直接过去即可，$s_i=1$
  + 若无相邻白格，走到旁边的黑格再走回来，$s_i=2$
+ 不经过任何白格直接到达终点，设到达终点移动距离为 $S_i$

那么对于任意当前到达的白格，到达终点期望步数对应到上面两种便是 $E+s_i$ 和 $S_i$，于是
$$
e_i=\min(E+s_i,S_i)=\min(E,S_i-s_i)+s_i
$$

带回去有
$$
E=\frac{\sum_{i=1}^n \min(E,S_i-s_i)+s_i}{B}
$$

包含 $\min$ 的话不太好处理，考虑分成 $\min(E,S_i-s_i)=E$ 和 $\min(E,S_i-s_i)=S_i-s_i$，然而 $E$ 在遍历 $i \in [1,n]$ 的时候始终为定值，从而我们考虑将白点按 $S_i-s_i$ 从小到大排序，找到分界点 $p$，使得
+ $\forall\, i\in [1,p],\ S_i-s_i\le E$
+ $\forall\, i\in (p,n],\ S_i-s_i>E$

上式可变形为
$$
E=\frac{\sum_{i=1}^p (S_i-s_i)+(B-p+1)E+\sum_{i=1}^B s_i}{B}
$$

把 $E$ 移到一边有
$$
\frac{p-1}{B} \cdot E=\frac{\sum_{i=1}^p (S_i-s_i)+\sum_{i=1}^B s_i}{B}
$$

处理分母有
$$
E=\frac{\sum_{i=1}^p (S_i-s_i)+\sum_{i=1}^B s_i}{p-1}
$$

前缀和都是好维护的。

```cpp
#include <bits/stdc++.h>
using i64 = long long;
using i128 = __int128_t;
constexpr int maxn = 1e3 + 5;
constexpr i64 inf = 0x3f3f3f3f3f3f3f3f;
constexpr i64 infn = 1e15;
constexpr int dx[] = {1, -1, 0, 0};
constexpr int dy[] = {0, 0, -1, 1};

int n, m;
char s[maxn][maxn];

int idx(int x, int y){ return (x - 1) * m + (y - 1); }

std::vector <int> bfs(int sx, int sy){
  std::vector <int> dis((n + 1) * (m + 1), -1);
  std::queue <int> q;

  if (s[sx][sy] != 'C') return dis;

  int sid = idx(sx, sy);
  dis[sid] = 0; q.emplace(sid);

  while (!q.empty()){
    int u = q.front(); q.pop();
    int nx = u / m + 1, ny = u % m + 1;

    for (int k = 0; k < 4; k++){
      int ux = nx + dx[k], uy = ny + dy[k];

      if (ux < 1 || ux > n || uy < 1 || uy > m) continue;
      if (s[ux][uy] != 'C') continue;

      int cidx = idx(ux, uy);
      if (dis[cidx] == -1) dis[cidx] = dis[u] + 1, q.emplace(cidx);
    }
  } 

  return dis;
}

void solve(){
  std::cin >> n >> m;
  for (int i = 1; i <= n; i++)
    for (int j = 1; j <= m; j++) std::cin >> s[i][j];

  if (n == 1 && m == 1){
    std::cout << "0/1" << std::endl;
    return;
  }

  std::vector <std::pair<int, int>> white;
  for (int i = 1; i <= n; i++)
    for (int j = 1; j <= m; j++)
      if (s[i][j] == 'B')
        white.emplace_back(i, j);

  int B = (int)white.size();
  std::vector <int> dst = bfs(1, 1), dend = bfs(n, m);
  int dse = dst[idx(n, m)];

  if (!B){
    std::cout << dse << "/1" << std::endl;
    return;
  } 

  std::vector <i64> diff, dist;
  i64 sum = 0;

  for (auto [x, y] : white){
    int si = 2;
    for (int k = 0; k < 4; k++){
      int nx = x + dx[k], ny = y + dy[k];

      if (nx < 1 || nx > n || ny < 1 || ny > m) continue;

      if (s[nx][ny] == 'B'){ si = 1; break; }
    }

    i64 S = infn;
    for (int k = 0; k < 4; k++){
      int nx = x + dx[k], ny = y + dy[k];

      if (nx < 1 || nx > n || ny < 1 || ny > m) continue;
      if (s[nx][ny] != 'C') continue;

      int d = dend[idx(nx, ny)];
      if (~d) S = std::min(S, (i64)d + 1);
    }

    i64 acur = (S >= infn ? infn : S - si);
    diff.emplace_back(acur);
    sum += si;

    i64 dw = infn;
    for (int k = 0; k < 4; k++){
      int nx = x + dx[k], ny = y + dy[k];

      if (nx < 1 || nx > n || ny < 1 || ny > m) continue;
      if (s[nx][ny] != 'C') continue;

      int d = dst[idx(nx, ny)];
      if (~d) dw = std::min(dw, (i64)d + 1);
    }

    dist.emplace_back(dw);
  } 

  std::sort (diff.begin(), diff.end());

  i64 pre = 0, num = 0, den = 1;

  for (int i = 1; i <= B; i++){
    pre += diff[i - 1];
    i64 cur_num = pre + sum, cur_den = i;

    if ((i128)diff[i - 1] * cur_den > cur_num) continue;

    bool flag = true;
    if (i < B && (i128)diff[i] * cur_den <= cur_num) flag = false;

    if (flag){
      p = i;
      num = cur_num;
      den = cur_den;
      break;
    }
  }

  i64 ans_num = inf, ans_den = 1;

  auto Update = [&](i64 x, i64 y){
    if (x == inf) return;
    if ((i128)x * ans_den < (i128)ans_num * y) ans_num = x, ans_den = y;
  };

  if (~dse) Update(dse, 1);

  for (int i = 0; i < B; i++){
    if (dist[i] >= infn) continue;

    i64 cand_num = dist[i] * den + num, cand_den = den;
    Update(cand_num, cand_den);
  } 

  i64 g = std::gcd(ans_num, ans_den);
  ans_num /= g, ans_den /= g;

  std::cout << ans_num << '/' << ans_den << std::endl;
}

int main(){
  std::freopen("path.in", "r", stdin);
  std::freopen("path.out", "w", stdout);

  std::ios::sync_with_stdio(false), std::cin.tie(nullptr);
  int t; std::cin >> t;

  while (t--) solve();

  return 0;
}
```
