这题结论很散但是很好推。所以我会以一个一个性质作为题解主线。

下文中我们定义序列 $a$ 为从小到大排序过后的询问序列，$b$ 为从小到大排序过后的原序列。

## 性质一

> $a_1=b_1+b_2$，且 $a_2=b_1+b_3$。

最小的两个数相加肯定最小，对于 $b_1+b_3$，发现除了把这个数变为 $b_1+b_2$ 外，都会把两数之和变大。所以它为第二小。

## 性质二

> 若 $b_1+b_3$ 和为 $x$，则可求出 $b_1,b_2,b_3$。

如果知道了 $b_1 + b_3$，那么实际上三个等式可以构成三元一次方程组。直接解即可。

## 性质三

> 将 $b$ 的前 $i$ 个数两两之和从 $a$ 中删除后，$a$ 中最小值为 $b_1+b_{i+1}$。

仿照性质一后半证法，对于 $b_1+b_{i+1}$，我们不能将 $b_{i+1}$ 变成更小的数，因为我们已经将 $b$ 中前 $i$ 个数两两之和从 $a$ 中删除了。我们也不能将 $b_1$ 变成更小的数，因为它是 $b$ 序列中最小的数。所以得证。

其实性质一后半部分就是性质三的一个特殊情况。

## 解法

通过以上三个推导，其实我们已经有一个解法了。

根据性质一与性质二，我们可以枚举 $b_1+b_3$ 的值，然后解出 $b_1,b_2,b_3$，接着根据性质三，递推后面的 $b$ 序列即可。

由于这个方程结构特殊，我们不需要高斯消元。而对于删除操作，哈希表精细实现可以达到 $O(n)$，但是我摆了，用了一点代码技巧，时间复杂度多了一些，总体是 $O(n^2\log n)$ ~~但还跑挺快~~。具体看代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N = 305;
int read(int t = 0, bool f = 1, char c = 0) {
	while(!isdigit(c = getchar())) f = c^45;
	while(isdigit(c)) t = (t << 1) + (t << 3) + (c ^ 48), c = getchar();
	return f ? t: -t;
}
int n;
array<int, N * (N - 1) / 2> a;
vector<vector<int>> ans;
struct hash {
  multiset<int> s;//谁正经写哈希啊
  void ins(int u) { s.insert(u); }
  void del(int u) { s.erase(s.lower_bound(u)); }
  int count(int u) { return *s.lower_bound(u) == u ? 1 : 0; }
  void clear() { s.clear(); }
  int mn() { return *s.begin(); }
}h;
void solve(int u, int v = a[1], int w = a[2]) {
  if ((u + v + w) % 2 == 1) return ;
  h.clear();
  vector<int> p;int sum = (u + v + w) >> 1, x = sum - u;
  for (int i = 1; i <= n * (n - 1) / 2; ++i) h.ins(a[i]);
  p.push_back(sum - u), p.push_back(sum - w), p.push_back(sum - v); 
  h.del(u), h.del(w), h.del(v); 
  for (int i = 4; i <= n; ++i) {
    int mn = h.mn(), d = mn - x;
    for (auto v : p) {
      if (h.count(v + d) == 0) return ;
      h.del(v + d);
    }
    p.push_back(d);
  }
  sort(p.begin(), p.end());
  ans.push_back(p);
}
signed main() {
  n = read();
  for (int i = 1; i <= n * (n - 1) / 2; ++i) a[i] = read();
  sort(a.begin() + 1, a.begin() + (n * (n - 1) / 2) + 1);
  for (int i = 3; i <= n; ++i) if (i == 3 || a[i] != a[i - 1]) solve(a[i]);// 注意相同解要删除
  printf("%ld\n", ans.size());
  for (auto p : ans) {
    for (auto v : p) printf("%d ", v);
    puts("");
  }
  return 0;
}
```
