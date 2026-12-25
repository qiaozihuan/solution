# P3715 [BJOI2017] 魔法咒语 题解

## 题意回顾

对于长度为 $ L $ 的一句话，必须由 $ N $ 个构成词中的一些拼接而成（构成词**可以多次**出现），如果**拼接组成方式**不同但是内容一样算作不同。

有 $ M $ 个敏感词，如果敏感词在话中作为连续子段出现则这句话不合法。注意构成词之间不存在分隔，可以跨构成词触发敏感词。

求出合法话的数量对 $ 10^9+7 $ 取模。

$ 1 \le N,M \le 50 $，$ 1 \le L \le 10^8 $，构成词和敏感词总长度均不超过 $ 100 $，**对于 $ L>100 $ 的数据构成词长度不超过 $ 2 $。**

## 分析

模式串匹配的文本串计数问题考虑动态规划。

记 $ dp_{i,j} $ 表示由若干个**完整的构成词**组成的话长度为 $ i $，结尾匹配到 $ j $ 位置，且之前没有触发过敏感词的方案总数。

因为敏感词可能有多个所以我们对于敏感词建立 AC 自动机，标记所有敏感词结尾结点及 `fail` 指针直接或间接指向敏感词结尾结点的结点，处理出 $ i $ 位置后接上字符串 $ j $ 的新匹配位置 $ mat_{i,j} $，注意如果过程中触发敏感词及时判定。

考虑朴素 DP 转移，$ len_i $ 为 $ i $ 构成词长度，则有 $ dp_{i+len_i,mat_{j,k}}\leftarrow dp_{i,j} $，注意转移时判定 $ i+len_i<l $ 避免数组访问越界和状态合法性，可以拿到 $ 60 $ 分的好成绩。

$ l>100 $ 时构成串都很短，发现 $ dp_i $ 只和 $ dp_{i-1} $ 及 $ dp_{i-2} $ 有关，把 $ dp_i $ 与 $ dp_{i-1} $ 合成一个状态，状态转移形式可以矩阵快速幂优化，注意矩阵乘法常数（这里常数优化的小技巧是用 `long long` 存储，结尾再取模）即可拿到另外 $ 40 $ 分，本题通过。

## AC 代码

```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <queue>
using namespace std;
const int N = 105;
const int mod = 1e9 + 7;
int n, m, l;
string s[N];
string mgc[N];
int tot = 0;
int nxt[N][26];
int fw[N];
queue<int> que;
int mat[N][N];
int ed[N];
int dp[N][N];
struct matrix {
    int num[N * 2][N * 2];
} zero;
matrix operator*(matrix p1, matrix p2) {
    matrix p3 = zero;
    for(int i = 1; i <= 200; i++) {
        for(int j = 1; j <= 200; j++) {
            long long tx = 0;
            for(int k = 1; k <= 200; k++) tx += (long long)p1.num[i][k] * p2.num[k][j] % mod;
            p3.num[i][j] = tx % mod;
        }
    }
    return p3;
}
int main() {
    cin >> n >> m >> l;
    for(int i = 1; i <= n; i++) cin >> s[i];
    for(int i = 1; i <= m; i++) {
        cin >> mgc[i];
        int now = 0;
        for(int j = 0; j < mgc[i].size(); j++) {
            if(nxt[now][mgc[i][j] - 'a'] == 0) nxt[now][mgc[i][j] - 'a'] = ++tot;
            now = nxt[now][mgc[i][j] - 'a'];
        }
        ed[now]++;
    }
    for(int i = 0; i < 26; i++) {
        if(nxt[0][i] != 0) que.push(nxt[0][i]);
    }
    int u;
    while(!que.empty()) {
        u = que.front();
        que.pop();
        for(int i = 0; i < 26; i++) {
            if(nxt[u][i] == 0) {
                nxt[u][i] = nxt[fw[u]][i];
            } else {
                fw[nxt[u][i]] = nxt[fw[u]][i];
                que.push(nxt[u][i]);
            }
        }
    }
    for(int i = 0; i < tot; i++) {
        ed[i] += ed[fw[i]];
    }
    for(int i = 0; i < tot; i++) {
        if(ed[i]) continue;
        for(int j = 1; j <= n; j++) {
            int now = i;
            for(int k = 0; k < s[j].size(); k++) {
                now = nxt[now][s[j][k] - 'a'];
                if(ed[now]) break;
            }
            mat[i][j] = now;
        }
    }
    if(l <= 100) {
        dp[0][0] = 1;
        for(int i = 0; i < l; i++) {
            for(int j = 0; j < tot; j++) {
                if(ed[j]) continue;
                for(int k = 1; k <= n; k++) {
                    if(i + s[k].size() > l) continue;
                    if(ed[mat[j][k]]) continue;
                    dp[i + s[k].size()][mat[j][k]] = (dp[i][j] + dp[i + s[k].size()][mat[j][k]]) % mod;
                }
            }
        }
        int ans = 0;
        for(int i = 0; i < tot; i++) {
            if(!ed[i]) ans = (ans + dp[l][i]) % mod;
        }
        cout << ans << endl;
        return 0;
    }
    matrix zy = zero;
    for(int i = 0; i < tot; i++) {
        if(ed[i]) continue;
        for(int k = 1; k <= n; k++) {
            if(ed[mat[i][k]]) continue;
            if(s[k].size() == 1) zy.num[i + 1][mat[i][k] + 1]++;
            else zy.num[i + 101][mat[i][k] + 1]++;
        }
    }
    for(int i = 0; i < tot; i++) {
        if(ed[i]) continue;
        zy.num[i + 1][i + 101]++;
    }
    matrix ans = zero;
    ans.num[1][1] = 1;
    while(l) {
        if(l & 1) ans = ans * zy;
        zy = zy * zy, l >>= 1;
    }
    int sum = 0;
    for(int i = 0; i < tot; i++) {
        if(!ed[i]) sum = (sum + ans.num[1][i + 1]) % mod;
    }
    cout << sum << endl;
    return 0;
}
```
