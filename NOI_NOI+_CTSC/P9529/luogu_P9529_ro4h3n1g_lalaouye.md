本题最优解来了！

我的做法有四胜：

1. 用时最短，仅需 $0.1$ 秒出头。
2. 操作次数最少，只有 $37000$ 次左右。
3. 只需要关心查询结果是否为 $0$。
4. 空间占用最少。

考虑只找出一个团子怎么做。发现可以枚举每个食品看是否能被删，即查询总集合删去它之后的集合。如果查询结果为 $0$ 则不能删，保留。否则直接删掉。

这样我们发现找出团子后可以进入下一个类似的问题，可惜这样得查询差不多 $125000$ 次。

于是我们可以考虑把 $B$ 个捆起来查，如果连着这 $B$ 个能够一起删掉就直接删，否则再在这 $B$ 个里面枚举。

理论上 $B=5$ 最坏情况最优，差不多要 $75000$ 次。最坏情况即需要的数分布与若干不同块中，即每轮最多有 $400$ 个块删去需枚举。

但是仔细想想这个最坏情况根本不可能存在。因为一个数字有多个，我们随机化之后删前面的块只有极小概率才会删完，所以所需操作数极少。当 $B$ 取 $15$ 或 $20$ 时，实际只有 $37000$ 左右，更大的没测了。


```cpp
#include "dango3.h"
#include <bits/stdc++.h>
#define rep(i, l, r) for (int i (l); i <= r; ++ i)
#define eb emplace_back
using namespace std;
constexpr int N = 1e4 + 5;
bool vis[N];
mt19937 rnd (20090421);
void Solve (int N, int M) {
  vector <int> vec;
  vec.resize (N * M);  
  rep (i, 0, N * M - 1) vec[i] = i + 1;
  rep (t, 1, M) {
    shuffle (vec.begin (), vec.end (), rnd);
    int ct (0);
    for (int i = 1; i <= N * (M - t + 1); i += 20) {
      vector <int> ask;
      int cnt (0);
      while (++ cnt <= 20 && vec.size ()) {
        ask.eb (vec.front ());
        vec.erase (vec.begin ());
      }
      if (Query (vec)) continue;
      ++ ct;
      while (ask.size ()) {
        int u = ask.back (); ask.pop_back ();
        for (auto v : ask) {
          vec.eb (v);
        }
        int ret = Query (vec);
        for (auto v : ask) {
          vec.pop_back ();
        }
        if (! ret) vec.eb (u);
      }
    }
    for (auto v : vec) vis[v] = 1;
    Answer (vec); vec.clear ();
    rep (i, 1, N * M) if (! vis[i]) vec.eb (i);
  }
}

```
