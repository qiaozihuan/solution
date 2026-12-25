$m$ 的范围非常小，所以考虑状压 dp。

先考虑到由于同行棋子可以相互攻击，所以我们需要预处理所有合法的、一行内的棋子排布（设这个集合为 $L$）。又由于相邻两行棋子可以相互攻击，我们还需要在状态中包含上一行的棋子排布情况。

于是设 $f(i, S)$ 为考虑前 $i$ 行，且第 $i$ 行棋子排布为 $S$ 的情况下的方案数。

$$
f(i, T) = [T\in L]\times \sum_{S\in L}[\operatorname{check}(S, T)]\times f(i - 1, S)
$$

其中 $\operatorname{check}(S, T)$ 表示 $S$ 下一行为 $T$ 排布时是否合法。

由于 $n$ 的范围非常大，需要优化。

不难发现这个转移方程的转移遵循着一种「模式」：也就是一个 $S$ 能否转移到 $T$ 是确定的，而 $S$ 对 $T$ 的贡献为上一行的确定状态。这提示我们这个式子可以进行矩阵乘法加速。

我们构造一个 $l$ 行的方阵 $M$（其中 $l$ 为 $L$ 的大小），并定义：

$$
M_{S,T} = [\operatorname{check}(S, T)]
$$

存在两行的情况下，用矩阵表示当前的状态即为 $M$。

存在三行的情况下，根据上面的转移方程，当前的状态为 $M\times M$。

存在 $n$ 行的情况下，最终状态为 $M^{n-1}$。答案即为矩阵内所有元素之和。

``` cpp
#include "hellolin/common.hpp"
#include "hellolin/utils.hpp"
#include "hellolin/io.hpp"
#include "hellolin/math/matrix.hpp"

namespace hellolin {
int n, m, p, k, full;
int attack[3];

bool checkSingleLine(int mask) {
  // check if chesses on a single line don't attack each other
  int atk = attack[1] << (m - p + k);
  for (int i = m - 1; i >= 0; --i) {
    int current = (mask >> i) & 1;
    if (current == 1 and (atk & mask) != 0) return false;
    atk >>= 1;
  }
  return true;
}

bool checkAdjacentTwoLines(int x, int y) {
  // check if chesses on two lines don't attack each other
  int atk = attack[2] << (m - p + k);
  for (int i = m - 1; i >= 0; --i) {
    int current = (x >> i) & 1;
    if (current == 1 and (atk & y) != 0) return false;
    atk >>= 1;
  }
  atk = attack[0] << (m - p + k);
  for (int i = m - 1; i >= 0; --i) {
    int current = (y >> i) & 1;
    if (current == 1 and (atk & x) != 0) return false;
    atk >>= 1;
  }
  return true;
}

void main() {
  read(n, m, p, k);
  full = 1 << m;

  for (int i = 0; i < 3; ++i) {
    for (int j = 0, x; j < p; ++j) {
      read(x);
      attack[i] = (attack[i] << 1) | x;
    }
  }

  // set the location (1, k) to 0
  // since we can't put 2 chesses in exactly 1 place
  attack[1] &= ~(1 << (p - k - 1));

  std::vector<int> masks;
  for (int i = 0; i < full; ++i) {
    if (checkSingleLine(i)) {
      masks.push_back(i);
    }
  }

  int cnt = masks.size();
  Matrix<u32> M(cnt);

  for (int i = 0; i < cnt; ++i) {
    for (int j = 0; j < cnt; ++j) {
      if (checkAdjacentTwoLines(masks[i], masks[j])) {
        M.set(i, j) = 1;
      }
    }
  }

  writeln(M.pow(n - 1).sum());
}
}

int main() { hellolin::main(); }
```
