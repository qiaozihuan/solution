参考资料：<https://codeforc.es/blog/entry/115626>。代码实现上比文中示例更加精细，从而得到了更优的复杂度。

这是一个只需要 `std::map` 的低门槛单 $\log$ 代码不到 1k 的做法，作为代价，常数会~~略~~巨大。

我们考虑直接暴力维护这个二进制数，暴力加，暴力进位，查询就直接查，那么在加法不带负数的情况下实际上复杂度是很对的——为什么？我们考虑 $a$ 恒为 1 的情况，那么唯一复杂度可能出问题的点就是触发连续进位，但问题是每次连续进位的触发会恰消耗一个二进制位上的 1，而每次暴力加会恰增加一个二进制位上的 1。换而言之，连续进位的代价摊下来仅仅是常数而已。回到 $a$ 不一定等于 1，我们发现进位的过程其实可以看成是仅仅把 $a$ 拆成了 $\log$ 个不同位上的 1 加过去了而已。复杂度一个 $\log$，非常便捷。

那么我们回到原题，$a$ 可以是负数了。我们发现退位是可以批量产生二进制位上的 $1$ 的，而消耗同样可以批量产生的 0，这会破坏我们的时间复杂度。我们希望，不要有两个可以批量产出的对象可以互相转化，那我们的做法就对了。我们考虑到原来的做法，可能并不希望 0 成为消耗品。那么我们考虑把 0 减去 1 的时候，不要对整个数的结构产生过大的影响。于是我们可以扩展一下每一位的值，从 $\{0,1\}$ 扩展到 $\{0,1,-1\}$。这个时候，我们连续进位消耗 1，连续退位消耗 -1，而这两者都是不可以批量产出的。于是我们的时间复杂度已经没有问题（指低于平方）了。

至于求给定位上的值，这个事情是显而易见的，我们只需要关心一下给定位上的数码和他的低位中最高位的那一个非 0 数码就可以了。我们可以用 `std::map` 维护非 0 数码集合，这样就可以快速找到前驱了。

```cpp
#include <bits/stdc++.h>
using namespace std;
int n, t1, t2, t3;
map<int, int> mp;
void add(int v, int p) {
  mp[p] += v;
  while (true) {
    int d = mp[p] / 2;
    if (!(mp[p] %= 2)) mp.erase(p);
    if (!d) return;
    mp[++p] += d;
  }
}
int query(int p) {
  auto it = mp.lower_bound(p);
  int v = it != mp.end() && it->first == p ? it->second & 1 : 0;
  if (it != mp.begin()) v ^= !~prev(it)->second;
  return v;
}
signed main() {
  cin.tie(nullptr)->sync_with_stdio(false);
  cin >> n >> t1 >> t2 >> t3;
  for (int op, x, y; n; --n)
    if (cin >> op >> x, op == 1)
      cin >> y, add(x, y);
    else
      cout << query(x) << '\n';
  return cout << flush, 0;
}
```

现在我们发现查询的复杂度已经控制在了一个 $\log$，但修改依然是两个（或许写得好已经能过了，但我的实现太拉，搞不定）。我们注意到所有涉及到的迭代器一定都是连续的，那么我们使用迭代器的自增而不是每次重新查询来降低这一部分的复杂度（连续访问 $n$ 个迭代器的复杂度是 $O(n+\log)$ 的）。至于还涉及到可能插入原本不存在的迭代器，这个我们可以使用成员函数 `emplace_hint` 解决，单次插入的均摊复杂度是常数的。

于是我们的代码就优化到一个 $\log$ 了。

```cpp
#include <bits/stdc++.h>
using namespace std;
int n, t1, t2, t3;
map<int, int> mp;
void add(int v, int p) {
  auto it = mp.emplace(p, 0).first;
  it->second += v;
  while (true) {
    auto [d, f] = div(it->second, 2);
    auto nit = it;
    if (d) {
      it = mp.emplace_hint(it, ++p, 0);
      it->second += d;
    }
    if (!f)
      mp.erase(nit);
    else
      nit->second = f;
    if (!d) return;
  }
}
int query(int p) {
  auto it = mp.lower_bound(p);
  int v = it != mp.end() && it->first == p ? it->second & 1 : 0;
  if (it != mp.begin()) v ^= !~prev(it)->second;
  return v;
}
signed main() {
  cin.tie(nullptr)->sync_with_stdio(false);
  cin >> n >> t1 >> t2 >> t3;
  for (int op, x, y; n; --n)
    if (cin >> op >> x, op == 1)
      cin >> y, add(x, y);
    else
      cout << query(x) << '\n';
  return cout << flush, 0;
}
```

~~建议降蓝。~~
