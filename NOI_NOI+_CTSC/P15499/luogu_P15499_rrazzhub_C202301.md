好题。

考虑一下需要求解的东西能不能转化。运用一下注意力发现就是玫瑰的个数，详细推导来说就是记满足条件的位置为 $k$，那么记 $p_{l,r}$ 为 $[l,r]$ 百合的个数，$q_{l,r}$ 为 $[l,r]$ 中玫瑰的个数。那么 注意到 $p_{1,k}=q_{k+1,n}$，得到 $p_{1,k}=n-k-p_{k+1,n}$，移项得到 $k=n-p_{1,n}=q_{1,n}$。当然正推也不难。

***
考虑怎么求玫瑰的个数。发现对于相邻的一些数，如果询问这几个的乘法结果，则可以解出来玫瑰的个数。简单试一下可以发现说我们找到相邻的一对（玫瑰，百合），并设玫瑰的位置为 $p$，则询问 $p-1,p,p+1$ 则可以得到答案。一些边界情况假设询问的答案为 $0$ 即可。

具体如何找到相邻的一对我们可以采用二分的方式，这里的二分可能不是很传统，我们首先假设我们的两个端点 $l,r$ 一个是玫瑰（$l$ 位置）一个是百合（$r$ 位置）然后取 $mid=\dfrac{l+r}{2}$，如果是玫瑰 $l \to mid$，否则 $r \to mid$，这样当 $r=l+1$ 时即可找到。这个二分可以理解为对于区间长度的二分，每次折半。

次数 $\log n+3$。代码参考：
```cpp
#include<bits/stdc++.h>
using namespace std;
using ll = long long;
int t, n;
int ask(int p) {
  if(p < 0 || p > n) return 0;
  cout << "multi " << p << endl;
  ll x; cin >> x;
  return x;
}
int main() {
  cin >> t;
  while(t--) {
    cin >> n;
    int l = 0, r = n + 1, mid;
    bool flag = 0, op = 0;
    while(r - l > 1) {
      mid = l + r >> 1;
      cout << "type " << mid << endl;
      string s;
      cin >> s;
      if(s == "rose") l = mid, flag = 1;
      else r = mid, op = 1;
    }
    int z1 = ask(l - 1), z2 = ask(l), z3 = ask(l + 1);
    int y = z3 - z2, x = z1 - z2;
    cout << "answer " << y + l - x << endl;
  }
  return 0;
}
```
