好题。

观察到 $k \le n$ 很神秘，用 $a_{i,j}$ 表示格子 $(i,j)$ 的状态，$1$ 为亮 $0$ 为灭。分讨一下：

+ $k < n$，容易发现我们总有一行没有进行任何 $3$ 操作，枚举这一行 $i$。我们可以得到每列的翻转状态，就是第 $i$ 行的灯开关状态。用这个列操作对其余行做一遍，得到第 $j$ 行（$i \neq j$）的最新状态，此时行行之间没有关系了，设第 $j$ 行有 $c$ 个亮着，那么把第 $j$ 行关灭所需的 $3$ 操作数为 $\min(c,n-c)$。

+ $k=n$，仍然可以有一行没有操作，沿用 $k < n$ 的做法；否则每一行都恰有一个位置进行了 $3$ 操作。枚举第一行操作的位置 $(1,i)$，将其翻转后就变成了第一行没有操作的情况，同理 $k < n$ 计算即可。

使用 `bitset` 即可加速上述过程，时间复杂度 $O(\frac{n^3}{\omega})$。

:::info[code]
```cpp
#include<bits/stdc++.h>

using namespace std;

using ll = long long;
using pii = pair<int, int>;

const int MAXN = 1e3 + 5, INF = 1e9;

int n, k, ans;
bitset<MAXN> bs[MAXN];

int Calc(int i){
  int res = 0;
  for(int j = 1; j <= n; j++){
    int c = (bs[i] ^ bs[j]).count();
    res += min(c, n - c);
  }
  return res;
}

int main(){
  ios::sync_with_stdio(0), cin.tie(0), cout.tie(0);
  cin >> n >> k;
  char ch;
  for(int i = 1; i <= n; i++){
    for(int j = 1; j <= n; j++){
      cin >> ch;
      bs[i][j] = ch == 'o';
    }
  }
  for(int i = 1; i <= n; i++){
    ans |= Calc(i) <= k;
    if(k == n){
      bs[1].flip(i);
      ans |= Calc(1) <= k;
      bs[1].flip(i);
    }
  }
  cout << (ans ? "DA" : "NE");
  return 0;
}
``````
:::
