定义 $dp_{i,j}$ 表示前 $i$ 块巧克力，$b_{i+1}\times b_{i+2}\times \dots \times b_n\geq j$ 的前提下答案的最大值。

初始化 $f_{0,k}=1$。转移有 $f_{i,⌈ \frac{j}{x}⌉}=\max\{f_{i-1,j}\times ⌊\frac{a_i}{x}⌋\times \frac{1}{a_i}\}$。最终答案 $f_{n,1}$。

我们发现 $⌈ \frac{j}{x}⌉$ 很难处理，考虑转化成 $⌈ \frac{j}{x}⌉=⌊\frac{j-1}{x}⌋+1$。

同时满足相当好的性质：$⌈\frac{⌈ \frac{j}{x}⌉}{y}⌉=⌊\frac{j-1}{xy}⌋+1$。意味着状态第二位均是 $⌊\frac{j-1}{k}⌋$，其中 $1\leq k\leq j$。$⌊\frac{j-1}{k}⌋$ 不同种类的数只有 $\sqrt k$ 个，使用整除分块先存到一个数组中，然后遍历 $j$ 的时候直接遍历这个数组即可。

现在我们在 $O(n\sqrt k)$ 的时间内遍历了所有状态 $(i,j)$，现在需要对每个状态快速枚举 $x$。同理使用整除分块去寻找所有 $⌊\frac{j}{x}⌋$，对于相同的 $⌊\frac{j}{x}⌋$ 我们使用最小的 $x$，这样会使得 $⌊\frac{a_i}{x}⌋$ 更大。注意 $x$ 还可以等于 $j+1$。

哎 $⌈\frac{⌈ \frac{j}{x}⌉}{y}⌉=⌊\frac{j-1}{xy}⌋+1$ 后面不是还加了一个 $1$ 吗？因为全部存储到同一纬度 $j$，全部加 $1$ 相当于平移，等于没有。

时间复杂度：$O(n\times \sum \limits_{i=1}^{\sqrt k}(\sqrt i+\sqrt \frac{k}{i}))=O(nk^{0.75})$。

::::info[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;

#define PII pair<int, int>
#define _for(i, a, b) for (int i = (a); i <= (b); i++)
#define _pfor(i, a, b) for (int i = (a); i >= (b); i--)
//#define int long long

const int N = 1e5 + 5, M = 1e7 + 5;

int n, k, a[N], sta[N], tot, vis[M];
double f[105][N]; 

signed main() {
  cin >> n >> k;
  _for(i, 1, n) cin >> a[i];
  for (int l = 1, r = 0; l <= k - 1; l = r + 1) {
    r = (k - 1) / ((k - 1) / l);
    sta[++tot] = (k - 1) / l;
    vis[(k - 1) / l] = tot;
  }
  sta[++tot] = 0; vis[0] = tot;
  f[0][1] = 1.0;
  _for(i, 1, n) _for(j, 1, tot) {
    for (int l = 1, r = 0; l <= sta[j]; l = r + 1) {
      r = sta[j] / (sta[j] / l);
      f[i][vis[sta[j] / l]] = max(f[i][vis[sta[j] / l]], f[i - 1][j] * (a[i] / l) / a[i]);
    }
    f[i][tot] = max(f[i][tot], f[i - 1][j] * (a[i] / (sta[j] + 1)) / a[i]);
  }
  printf("%.20lf", f[n][tot] * k);
}
```
::::
