建议先做 [P4139 上帝与集合的正确用法](https://www.luogu.com.cn/problem/P4139) 再来做此题。

通过  [P4139 上帝与集合的正确用法](https://www.luogu.com.cn/problem/P4139) 可以知道，每一个元素顶多操作 $O(\log)$ 就会恒定不变，考虑把问题丢到线段树上，也就是说每个叶子顶多被到达  $O(\log)$ 次，记录下每个区间里被访问次数最少的元素即可 $O(\log^2)$ 实现修改查询。

然后考虑预处理出第 $i$ 个元素被操作 $j$ 次后得到的数 $a_{i,j}$，这部分和 [P4139 上帝与集合的正确用法](https://www.luogu.com.cn/problem/P4139) 基本相同，只是快速幂会导致复杂度多一个 $\log$，无法通过，考虑到不同的底数只有 $\log$ 个，可以把指数写成 $2^{15}$ 进制的形式，预处理出每一个底数每一位为多少时幂是多少，即可实现 $O(1)$ 快速幂，可以通过本题。


```cpp
#include <bits/stdc++.h>
using namespace std;
const int kMaxN = 50005, kMaxM = 1 << 15;
int qp[60][kMaxM + 1][2];
vector<int> v;
int qpow(int x, int p) {
 // cout << x << "?"<< p <<" "<<  qp[p][x % kMaxM][0] << " "<<  qp[p][x / kMaxM][1] <<" "<< x / kMaxM<<   '\n';
  return ((long long)qp[p][x % kMaxM][0] * qp[p][x / kMaxM][1] >= v[p] ? (long long)qp[p][x % kMaxM][0] * qp[p][x / kMaxM][1] % v[p] + v[p] : (long long)qp[p][x % kMaxM][0] * qp[p][x / kMaxM][1]);
}
int n, m, mod, c;
int getphi(int x) {
  int y = x, z = x;
  for (int i = 2; i * i <= x; ++i) {
    if (y % i == 0) {
      while (!(y % i)) {
        y /= i;
      }
      z = z / i * (i - 1);
    }
  }
  if (y > 1) {
    z = z / y * (y - 1);
  }
  return z;
}
int getpow(int x, int y, int z) {
 //  cout << x << " "<< y << " "<< z <<" "<< v[z]<<  '\n';
  if (y == 0) {
    //cout << (x < v[z] ? x : x % v[z] + v[z])<< '\n';
    return x < v[z] ? x : x % v[z] + v[z];
  }
  if (z == v.size() - 1) {
    return c;
  }
 //  cout << x << " "<< y << " "<< z << '\n';
  return qpow(getpow(x, y - 1, z + 1), z);
}
int a[kMaxN][60];
int tr[4 * kMaxN], trr[4 * kMaxN];
void build(int x, int l, int r) {
  if (l == r) {
    tr[x] = a[l][0];
    return;
  }
  int mid = (l + r) >> 1;
  build(x <<  1, l, mid), build(x<< 1 | 1, mid + 1, r);
  tr[x] = (tr[x << 1] + tr[x << 1 | 1]) % mod;
}
void change(int x, int l, int r, int ql, int qr) {
  if (trr[x] >= v.size()) {
    return;
  }
  if (l == r) {
    trr[x]++, tr[x] = a[l][trr[x]];
   // cout << tr[x]<< "!"<< l << " "<< r << '\n';
    return;
  }
  int mid = (l + r) / 2;
  if (ql <= mid) {
    change(x << 1, l, mid, ql, qr);
  }
  if (qr > mid) {
    change(x << 1 | 1, mid + 1, r, ql, qr);
  }
  tr[x] = (tr[x << 1] + tr[x <<1 | 1]) % mod;
  trr[x] = min(trr[x << 1], trr[x << 1 | 1]);
}
int query(int x, int l, int r, int ql, int qr) {
  if (ql <= l && r <= qr) {
    return tr[x];
  }
  int mid = (l + r) / 2, ans = 0;
  if (ql <= mid) {
    ans += query(x << 1, l, mid, ql, qr);
  }
  if (qr > mid) {
    ans += query(x << 1 | 1, mid + 1, r, ql, qr);
  }
  return ans % mod;
}
int main() {
  ios::sync_with_stdio(0);
  cin.tie(0),cout.tie(0);
  cin >> n >> m >> mod >> c;
  int modd = mod;
  while (1) {
    v.push_back(mod);
    if (mod <= 1) break;
    mod = getphi(mod);
  }
  mod = modd;
 //for(int i = 0;i < v.size();i++){
 //  cout << v[i]<< " ";
 //}
 //cout << '\n';
  for (int j = 0; j < v.size(); j++) {
    qp[j][0][0] = qp[j][0][1] = 1;
    for (int i = 1; i <= kMaxM; i++) {
      qp[j][i][0] = ((long long)qp[j][i - 1][0] * c >= v[j] ? (long long)qp[j][i - 1][0] * c % v[j] + v[j] : (long long)qp[j][i - 1][0] * c);
    }
    qp[j][1][1] = qp[j][kMaxM][0];
    // cout << qp[j][kMaxM][0] << '\n';
    for (int i = 2; i <= kMaxM; i++) {
    // if(i == 2){
    //   cout<< j << " "<< i  <<"!!!!!!!!!!"<<qp[j][i - 1][1] << " "<<  qp[j][1][1]<<" "<< ((long long)qp[j][i - 1][1] * qp[j][1][1])<<  '\n';
    // }
      qp[j][i][1] = ((long long)qp[j][i - 1][1] * qp[j][1][1] >= v[j]?(long long)qp[j][i - 1][1] * qp[j][1][1]  % v[j]+v[j]:(long long)qp[j][i - 1][1] * qp[j][1][1]);
    }
  }
  for (int i = 1; i <= n; i++) {
    cin >> a[i][0];
    for (int j = 1; j <= v.size(); j++) {
      a[i][j] = getpow(a[i][0], j, 0) % mod;
     // cout << i << " "<< j << ":"<< a[i][j]<< '\n';
    }
    a[i][0] %= mod;
  }
  build(1, 1, n);
  while (m--) {
    int p, l, r;
    cin >> p >> l >> r;
    if (!p) {
      change(1, 1, n, l, r);
    } else {
      cout << query(1, 1, n, l, r) << '\n';
    }
  }
  return 0;
}
```
