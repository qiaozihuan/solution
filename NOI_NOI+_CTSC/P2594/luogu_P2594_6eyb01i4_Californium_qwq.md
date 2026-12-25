我是来口胡证明的（）
- - -
#### 结论 $1$
> 局面的 SG 值等于局面中所有反面朝上的硬币单独存在时的 SG 值的异或和 。

::::success[证明]
注：这个结论是由**结论 $2$** 得到的，我们证明完**结论 $2$** 后再证明这个。
- - -
设翻转连通块的最右下角的硬币为**顶部硬币**，其位置为 $(i,j)$。

由**结论 $2$** 可以得到：
> 只要你想让顶部硬币左上方那些硬币的 SG 值异或成某个数，就一定能找到一个合法的连通块帮你做到。

因为顶部硬币左上角的 SG 值在 $[1,2^{i+j-3}]$ 范围内，所以可以找到一个合法联通块使得 SG 值异或上 $[2^{i+j-2},2^{i+j-1}-1]$ 范围的任意整数。

又因为原 SG 值为 $2^{i+j-2}$，所以一次操作相当于把 SG 值变成更小的数字，这等同于**单堆石子的 Nim 游戏**。

所以**翻硬币与多堆石子 Nim 游戏等价**，而多堆石子 Nim 游戏有**结论 $1$** 形式的结论。

::::
#### 结论 $2$
$$\operatorname{SG}(i,j)=\begin{cases}\operatorname{lowbit}(\max(i,j))&\min(i,j)=1\\2^{i+j-2}&otherwise\end{cases} $$

::::success[证明]
对于 $\min(i,j)=1$ 的情况，等价与**一维翻硬币游戏**，SG 值为 $\text{lowbit}(max(i,j))$。

对于 $\min(i,j)=2$ 的情况，先考虑 $i=2$，显然我们先选择 $SG_{1,1}$ 到 $SG_{1,j}$，若要修改二进制第 $k$ 位，额外选择 $SG_{2,k}$ 即可。

对于 $\min(i,j)>2$ 的情况，我们可以选择 $SG_{1,1},SG_{2,1},SG_{2,2},SG_{2,3},SG_{2,4}…SG_{2,j}$ 这样子选满第二行，然后再选择 $SG_{3,j},SG_{4,j},SG_{5,j}…SG_{i-1,j}$。

这样可以得到的 SG 值为 $2^{i+j-2}-1$，若要修改二进制第 $k$ 位，分 $3$ 种情况：
* $k\le 2$ 直接在第一行选择。
* $2<k\le i$ 额外选择 $SG_{3,k - 1}$。
* $k>i$ 额外选择 $SG_{k-i+3,j - 1}$。

::::

然后通过**结论 $2$** 预处理 SG 函数（可以只存指数），用**结论 $1$** 处理初始状态的 SG 值这题就过了。
::::success[Code]
```cpp
#include<bits/stdc++.h>
#define int long long

using namespace std;

const int N = 1e2 + 10;
int n, m, SG[N][N], f[N], sum;

void init() {
    for(int i = 1; i <= 100; i++) 
        SG[1][i] = SG[i][1] = log2(i & (-i));
    for(int i = 2; i <= 100; i++)
        for(int j = 2; j <= 100; j++)
            SG[i][j] = i + j - 2;
}

signed main(void) {
    ios::sync_with_stdio(0);
    cin.tie(0), cout.tie(0);
    init(); int T; cin >> T;
    while(T--) {
        cin >> n >> m; sum = 0;
        memset(f, 0, sizeof f);
        for(int i = 1; i <= n; i++) 
            for(int j = 1; j <= m; j++) {
                char ch; cin >> ch;
                if(ch == 'H') continue;
                f[SG[i][j]] ^= 1;
                sum += f[SG[i][j]] * 2 - 1;
            }
        if(sum) cout << "-_-\n";
        else cout << "=_=\n";
    }
    return 0;
}
```
::::
