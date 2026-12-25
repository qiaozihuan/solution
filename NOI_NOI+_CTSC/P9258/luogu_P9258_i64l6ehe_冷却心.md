以下令串长和 $n$ 同阶。

极佳的序列满足 `L` 和 `P` 个数相等并且任意前缀中前者个数不少于后者，显然这就是合法括号串。问题变为给定一个括号序列 $S$，问有多少个本质不同的合法括号序列满足是他的子序列。

如果只要求选取子序列的方案不同，那么是 naive 的，设 $f_{i,j}$ 表示在前缀 $i$ 中选取完子序列，贪心匹配后剩余 $j$ 个左括号，转移枚举当前左右括号是否填入，填入左括号那么 $j$ 自增，填入右括号 $j$ 自减。答案为 $f_{|S|,0}$。

然而需要求出的是得到结果序列本质不同的方案数。对于一些左括号 `(..(..(..(..(`，容易发现子序列内连续出现其中第一个第二个，和连续出现第三个第四个是本质相同的，都是两个连续的左括号，所以我们钦定出现的是一段前缀，换句话说，我们依然考虑往子序列后面加括号的方式，如果当前一个左括号未填入，那么后面填入的左括号可以用当前的替换，所以重复统计了，不能计入答案。因此如果上一个位置的左括号没有填入，那么应当要求后面只能填入一个右括号。当前右括号同理。设计状态 $f_{i,j,0/1/2}$ 表示前缀 $i$ 内选取子序列，当前子序列贪心匹配后剩余 $j$ 个左括号，`0/1/2` 状态分别表示后一个位置可以任意加入左右括号，后一个位置不填右括号且碰到左括号必加入，后一个位置不填左括号且碰到右括号必加入。转移就分讨一下当前的状态以及当前括号是否填入。以当前是左括号为例：

- 当前括号填入序列：$f_{i+1,j+1,0}\gets f_{i,j,0},f_{i+1,j+1,0}\gets f_{i,j,1}$。
- 当前括号不填入序列：$f_{i+1,j,2}\gets f_{i,j,0},f_{i+1,j,2}\gets f_{i,j,2}$。

最终答案为 $\sum f_{i,0,0}$。计算一个串 $S$ 的答案复杂度 $O(n^2)$。

然后考虑拼接左右字符串。枚举两个串，暴力计算答案总复杂度 $O(n^4)$。考虑优化，首先 trivial 的优化是记录下每个串 $s_i$ 作为前缀做完的 dp 值 $f_{|s_i|,j,0/1/2}$，这样拼接的时候不用重新跑一遍，不妨记他为 $p_{i,j,0/1/2}$。对于后缀，我们也能做类似的优化，让我们不用每次拼接重新跑一遍 dp。求出 $q_{i,j,0/1/2}$ 表示把 $s_i$ 接在后缀时，上一个串的结尾的 $f_{|S|,j,0/1/2}$ 对答案的贡献系数，那么答案即为 $\sum_{i=0}\sum_{j=0}^2 p_{a,i,j}q_{b,i,j}$ 加上前缀串自身本来拥有的贡献 $\sum f_{i,0,0}$，其中 $a,b$ 是拼接的两个串的下标。关于 $q$ 的求法，直接把上述 dp 的转移反向即可，每个 $f_{i,0,0}$ 会贡献一次答案，所以初值设为 $1$。这样预处理 $p,q$ 复杂度 $O(n^3)$，求答案总复杂度 $O(n^3)$。

```cpp
#include <bits/stdc++.h>
#define LL long long
#define ull unsigned long long
#define uint unsigned int
using namespace std;
const int N = 610;
const ull MOD = 1e9 + 7;
int n;
string S[N];

ull F[N][N][3];
void SolveL(string T) {
    int len = T.size();
    for (int i = 0; i <= len + 1; i ++)
        for (int j = 0; j <= len + 1; j ++)
            F[i][j][0] = F[i][j][1] = F[i][j][2] = 0;
    F[0][0][1] = 1;
    for (int i = 0; i < len; i ++) {
        if (T[i] == 'L') {
            for (int j = 0; j <= len; j ++) {
                F[i + 1][j + 1][0] += F[i][j][0];
                F[i + 1][j][2] += F[i][j][0];
                F[i + 1][j][2] += F[i][j][2];
                F[i + 1][j + 1][0] += F[i][j][1];
            }
            for (int j = 0; j <= len; j ++)
                F[i + 1][j][0] %= MOD, F[i + 1][j][1] %= MOD, F[i + 1][j][2] %= MOD;
        } else {
            for (int j = 0; j <= len; j ++) {
                if (j)
                    F[i + 1][j - 1][0] += F[i][j][0];
                F[i + 1][j][1] += F[i][j][0];
                F[i + 1][j][1] += F[i][j][1];
                if (j)
                    F[i + 1][j - 1][0] += F[i][j][2];
            }
            for (int j = 0; j <= len; j ++)
                F[i + 1][j][0] %= MOD, F[i + 1][j][1] %= MOD, F[i + 1][j][2] %= MOD;
        }
    }
}

void SolveR(string T) {
    int len = T.size();
    for (int i = 0; i <= len + 1; i ++)
        for (int j = 0; j <= len + 1; j ++)
            F[i][j][0] = F[i][j][1] = F[i][j][2] = 0;
    for (int i = len - 1; i >= 0; i --) {
        F[i + 1][0][0] ++;
        if (T[i] == 'L') {
            for (int j = 0; j <= len; j ++) {
                F[i][j][0] += F[i + 1][j + 1][0];
                F[i][j][0] += F[i + 1][j][2];
                F[i][j][2] += F[i + 1][j][2];
                F[i][j][1] += F[i + 1][j + 1][0];
            }
            for (int j = 0; j <= len; j ++)
                F[i][j][0] %= MOD, F[i][j][1] %= MOD, F[i][j][2] %= MOD;
        } else {
            for (int j = 0; j <= len; j ++) {
                if (j)
                    F[i][j][0] += F[i + 1][j - 1][0];
                F[i][j][0] += F[i + 1][j][1];
                F[i][j][1] += F[i + 1][j][1];
                if (j)
                    F[i][j][2] += F[i + 1][j - 1][0];
            }
            for (int j = 0; j <= len; j ++)
                F[i][j][0] %= MOD, F[i][j][1] %= MOD, F[i][j][2] %= MOD;
        }
    }
}

ull pre[N][N][3], suf[N][N][3], res[N];

int main() {
    ios::sync_with_stdio(false);
    cin.tie(0), cout.tie(0);
    cin >> n;

    for (int i = 1; i <= n; i ++) {
        cin >> S[i];
        int len = S[i].size();
        SolveL(S[i]);
        for (int j = 0; j <= len; j ++)
            for (int p = 0; p < 3; p ++)
                pre[i][j][p] = F[len][j][p];
        for (int j = 0; j <= len; j ++)
            res[i] += F[j][0][0];
        SolveR(S[i]);
        for (int j = 0; j <= len; j ++)
            for (int p = 0; p < 3; p ++)
                suf[i][j][p] = F[0][j][p];
    }

    for (int i = 1; i <= n; i ++)
        for (int j = 1; j <= n; j ++) {
            ull Ans = 0;
            for (int k = 0; k <= (int)S[i].size(); k ++)
                for (int p = 0; p < 3; p ++)
                    Ans += pre[i][k][p] * suf[j][k][p] % MOD;
            cout << (Ans + res[i]) % MOD << " \n"[j == n];
        }

    return 0;
}
```
