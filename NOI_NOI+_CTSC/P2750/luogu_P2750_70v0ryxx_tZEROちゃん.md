> 把 `A` 到 `Y` 放进 $5 \times 5$ 的矩阵，每行从左到右递增，每列从上到下递增。把矩阵按行连成一个字符串，再按字典序给这些字符串编号。完成两类询问：给编号求字符串、给字符串求编号。


大早上起来写了依托出来，没忍住重构了一下变成了更大的依托，感觉过了今天就看不懂自己在写什么东西了，所以写一个题解。这题目名字听起来像在骂人，有被冒犯到。

我们先考虑一下能有多少合法矩阵。如果直接按照顺序填你会发现这个并不好数，所以我们换种方法，按照从 `A` 到 `Y` 的顺序往这个矩阵里填，题目要求小的字母一定在大的字母左边或上边，所以先把小字母放进去，再放大字母，自然就符合这个题目的要求。

举个例子，我们先把 `A` 放进去，它只可能被放在 $(1,1)$ 的位置，此时再放 `B`，只有两种选择，`A` 的下面 $(2,1)$ 和右边 $(1,2)$，然后再放 `C`，以此类推，你发现每个新字母的左边和上边都已经有字母，所以在放了若干个字母之后，就会形成一种类似这种形状：

```cpp
#####
####
##
```

也就是每一行都从最左边开始填，中间不能有空缺，而且上面一行已经填的格子数不能少于下面一行。

你发现这个状态是很方便记录的啊！我们直接设 $dp_{a,b,c,d,e}$ 表示从第一排填了 $a$ 个字母、第二排 $b$ 个、第三排 $c$ 个、第四排 $d$ 个、第五排 $e$ 个的局面出发，把剩余字母全部放完的完整方案数。

这个东西怎么算呢？考虑记搜。如果当前已经放的字母数是 $t=a+b+c+d+e$，下一个要放的就是第 $t+1$ 个字母，我们尝试把这个字母放到某一行末尾，放了之后要满足上面所说的那个形态，每尝试一种放法，就继续递归下去，把所有分支的方案数加起来。此外，把算过的形状记录下来，下次再遇到同样的形状就直接取结果。注意到这个形态数很少所以搜起来也是非常快的。

这时候你就会计算接下来合法矩阵的数量了，接下来我们考虑排名和字符串之间怎么转换。

先看这个操作 `N`，将排名转换成字符串。我们可以从前往后填字母，对于每个格子，按 `A` 到 `Y` 枚举还没用过的字母，每试一个字母就把它临时按上当前格子，清空 $dp$，跑一次搜索，就得出如果这一位放这个字母，后面还有的合法补全数量，记这个数量是 $j$。

设前面已经跳过的单词数为 $now$，如果 $now+j$ 已经达到目标排名，说明答案就在这部分，所以这个字母就是这一位上的要填的字母，否则我们就跳过这一部分，令 $now \leftarrow now+j$，那就把当前字母扔走，继续试下一个。

而对于 `W` 操作，我们按位置扫描给定字符串，对每个位置枚举所有比它的字母小且还没用过的字母，把它临时按到当前格子，清空 $dp$ 跑搜索，把方案数累加到排名里，然后扔走，在处理完所有更小的字母后，再把当前格子正式按成给定字符串的真实字母，继续下一格。最后再加上给定单词自己，就是它的排名。

你发现这个 dfs 和上面我们说的 dfs 又有不同了，所以还是说一下具体怎么实现吧。我们先算当前已经放了多少个字母，也就是 $t=a+b+c+d+e$，如果 $t=25$，说明已经填满，直接返回 $1$；如果这个五元组之前算过，就直接取记录下来的结果。然后看第 $t+1$ 个字母有没有被按在某个格子上，如果已经按住了，这一步就只能放它按住的那个格子，如果没有按住，也要考虑这个位置有没有字母已经占用了。接着枚举行，只有在这一行没满、并且不是第一行时长度小于上一行的情况下，才能在这一行末尾加一格；加完之后递归，把所有分支的结果相加，最后记下当前五元组的答案。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define rep(a, b, c) for (auto a = b; a <= c; ++a)
#define per(a, b, c) for (auto a = b; a >= c; --a)

#define int long long
int dp[6][6][6][6][6];
int pos[26], cur[25];
bool v[200];

int dfs(int a, int b, int c, int d, int e) {
  int t = a + b + c + d + e;
  if (t == 25) return dp[a][b][c][d][e] = 1;
  if (dp[a][b][c][d][e] != -1) return dp[a][b][c][d][e];
  int ans = 0, len[5] = {a, b, c, d, e};
  int must = pos[t + 1];
  rep (r, 0, 4) {
    if (len[r] >= 5 || (r && len[r] >= len[r - 1])) continue;
    int col = len[r], id = r * 5 + col;
    if (must != -1) {
      if (id != must) continue;
    } else if (cur[id]) continue;
    int nl[5] = {a, b, c, d, e}; ++nl[r];
    ans += dfs(nl[0], nl[1], nl[2], nl[3], nl[4]);
  }
  dp[a][b][c][d][e] = ans;
  return ans;
}

void solve1() {
  int rk; cin >> rk;
  string ans;
  memset(pos, -1, sizeof pos);
  memset(cur, 0, sizeof cur);
  int now = 0;
  rep (i, 1, 25) {
    int r = (i - 1) / 5 + 1, c = (i - 1) % 5 + 1;
    rep (x, 'A', 'Y') {
      if (v[x]) continue;
      if ((c > 1 && x <= ans[i - 2]) || r > 1 && x <= ans[i - 6]) continue;
      int id = (r - 1) * 5 + (c - 1), num = x - 'A' + 1;
      pos[num] = id; cur[id] = num;
      memset(dp, -1, sizeof dp);
      int j = dfs(0, 0, 0, 0, 0);
      if (now + j >= rk) {
        ans += x; v[x] = 1; break;
      }
      now += j;
      pos[num] = -1; cur[id] = 0;
    }
  }
  cout << ans << '\n';
}

void solve2() {
  string s; cin >> s; s = '$' + s;
  memset(pos, -1, sizeof pos);
  memset(cur, 0, sizeof cur);
  int rk = 0;
  rep (i, 1, 25) {
    int r = (i - 1) / 5 + 1, c = (i - 1) % 5 + 1;
    rep (x, 'A', s[i] - 1) {
      if (v[x]) continue;
      if ((c > 1 && x <= s[i - 1]) || r > 1 && x <= s[i - 5]) continue;
      int id = (r - 1) * 5 + (c - 1), num = x - 'A' + 1;
      pos[num] = id; cur[id] = num;
      memset(dp, -1, sizeof dp);
      rk += dfs(0, 0, 0, 0, 0);
      pos[num] = -1; cur[id] = 0;
    }
    int id = (r - 1) * 5 + (c - 1), num = s[i] - 'A' + 1;
    pos[num] = id; cur[id] = num; v[s[i]] = 1;
  }
  cout << rk + 1 << '\n';
}

signed main() {
  char op; cin >> op;
  if (op == 'N') solve1();
  else solve2();
}
```
