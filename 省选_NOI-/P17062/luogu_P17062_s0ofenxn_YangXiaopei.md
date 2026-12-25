纪念 VP 这场时差点写假写篇题解。

你发现有 $n$ 的骰子如果抽到 $n$ 必胜，于是为了其胜的概率为 $\frac{1}{k}$，令其有 $p_1$ 个面，则 $p_1 = k$。可以给其补上 $k - 1$ 个最小的数。而这个骰子在没抽到 $n$ 时则是必败，满足胜率为 $\frac{1}{k}$。

那么对于有 $n - 1$ 的骰子，令其有 $p_2$ 个面，其抽到 $n - 1$ 时胜的概率为 $\frac{1}{p_2} \times \frac{k - 1}{k} = \frac{1}{k}$。所以 $p_2 = k - 1$。可以给其补上余下中最小的 $k - 2$ 个数。

同理，对于有 $n - 2$ 的骰子，$\frac{1}{p_3} \times \frac{k - 2}{k - 1} \times \frac{k - 1}{k} = \frac{1}{k}$，所以 $p_3 = k - 2$。补上余下中最小的 $k - 3$ 个数。

那么一路下去，则至少要 $\sum_{i = 1} ^ {k} i = \frac{k(k + 1)}{2}$ 个数，于是无解条件为 $n < \frac{k(k + 1)}{2}$。

而选完前 $k - 1$ 个骰子后可以将剩余的数全部丢给最后一个。因为前面的 $k - 1$ 个骰子已经满足胜率为 $\frac{1}{k}$ 了，所以剩下这个也一定满足。

::::success[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int k, n, pos;
signed main(){
    cin >> k >> n;
    if(n < k * (k + 1) / 2){
        cout << "NO";
        return 0;
    }
    for(int i = 1, j = n, p = k; i <= k - 1; i++, j--, p--){
        cout << p << " ";//这个骰子里几个数
        for(int f = 1; f <= p - 1; f++){
            cout << ++pos << " ";//补最小的 pi - 1 个数
        }
        cout << j << "\n";//最大的那个
    }
    cout << n - k * (k + 1) / 2 + 1 << " ";//剩余的全丢给最后一个。
    for(int j = pos + 1; j <= n - k + 1; j++){
        cout << j << " ";
    }
    return 0;
}
```
::::
