记多余的 $m$ 条边的边构成边集为 $G$，损坏 $(i,i+1)$ 的贡献为 $s_i=2i(n-i)$，考虑跨越 $i$ 的边集 $E_i=\{(u,v) \mid u \le i<v\}$，有以下三种损坏方式：

+ 断掉 $E_i=E_j=\varnothing$，即 $(i,i+1)$ 和 $(j,j+1)$ 均为桥，此时剩下三段 $[1,i],(i,j],(j,n]$，这样的贡献是 $s_i+s_j$。
+ 断掉 $E_i=E_j \ne \varnothing$，即跨越 $i$ 和 $j$ 的边集相同，此时断掉之后剩下中间的一段 $(i,j]$ 和两边连通的两段（即一段）$[1,i] \cup (j,n]$，贡献是 $s_{j-i}$。
+ 以上都是断掉两条链的情况，考虑断掉一条链边和一条普通边，这样只能断掉 $|E_i|=1$ 的链边和跨越这条链边的普通边，此时贡献为 $s_i$。

以上三种情况 $i<j$。

第一三种情况维护 $|E_i|$ 是简单的，具体的地，每一条边 $(u,v)$ 会对连续的一段 $|E_i|$ 产生贡献，而这一段就是 $i \in [\min(u,v),\max(u,v)]$ 的 $|E_i|$，维护区间 $+1$ 差分即可。

第二种情况可以给每条边扔随机值异或哈希维护 $E_i=E_j$，注意到在 $i=\frac n2$ 的时候 $s_i$ 取最大值，直接二分出最接近 $\frac n2$ 的 $j-i$ 即可，可以做到 $\mathcal O(n \log n)$。

```cpp
int diff[N], c[N];
u64 h[N], dxor[N];
std::mt19937_64 rng(std::chrono::steady_clock::now().time_since_epoch().count());

std::vector <i64> bri, ex;
std::vector <std::pair<u64, int>> hs;

i64 calc(int x, int n){ return 2ll * x * (n - x); } // 在 (i,i+1) 设置收费站的贡献

i64 findEdges(int n, std::vector <int> a, std::vector <int> b){
  int m = a.size(); i64 ans = 0;

  for (int i = 0; i < m; i++){ // 差分维护
    int u = a[i], v = b[i];
    int l = std::min(u, v), r = std::max(u, v);
    diff[l]++, diff[r]--;

    u64 w = rng();
    dxor[l] ^= w, dxor[r] ^= w; 
  }
  int siz = 0; u64 hsh = 0;
  for (int i = 1; i < n; i++){ 
    siz += diff[i], c[i] = siz;
    hsh ^= dxor[i], h[i] = hsh;
  }

  for (int i = 1; i < n; i++)
    if (!c[i]) bri.emplace_back(calc(i, n));
  std::sort (bri.begin(), bri.end(), [&](i64 u, i64 v){
    return u < v;
  });
  if (bri.size() >= 2) ans = std::max(ans, bri[bri.size() - 1] + bri[bri.size() - 2]);
  else if (bri.size() == 1) ans = std::max(ans, bri[bri.size() - 1]); // 第一种情况

  for (int i = 1; i < n; i++)
    if (c[i] == 1) ex.emplace_back(calc(i, n));
  std::sort (ex.begin(), ex.end(), [&](i64 u, i64 v){
    return u < v; 
  });
  if (!ex.empty()) ans = std::max(ans, ex.back()); // 第二种情况

  for (int i = 1; i < n; i++)
    if (c[i]) hs.emplace_back(h[i], i);
  std::sort (hs.begin(), hs.end());
  for (int l = 0, r; l < (int) hs.size(); l = r){ // 第三种情况
    r = l;
    while (r < (int) hs.size() && hs[r].first == hs[l].first) ++r;

    for (int idx = l; idx < r; idx++){
      int i = hs[idx].second, tar = n / 2, l_ = idx + 1, r_ = r - 1, pos = -1;
      while (l_ <= r_){ // 二分出最接近 i+n/2 的 j
        int mid = (l_ + r_) >> 1;
        if (hs[mid].second - i >= tar) pos = mid, r_ = mid - 1;
        else l_ = mid + 1;
      }

      if (~pos) ans = std::max(ans, calc(hs[pos].second - i, n));
      if (~pos && pos != (idx + 1)) ans = std::max(ans, calc(hs[pos - 1].second - i, n));
      if (!~pos && hs[r - 1].second > i) ans = std::max(ans, calc(hs[r - 1].second - i, n));
    }
  }

  return ans;
}
```
