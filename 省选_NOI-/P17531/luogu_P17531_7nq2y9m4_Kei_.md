### 思路

不难发现，合法的生成序列必定是原序列的一个子序列。且对于两端 $l,r$ 有一个硬性条件，如果其不是原序列的两端，则需满足 $O_{l-1}=O_r=|$，不然左右端点还可以继续延伸。

对于合法子序列中相邻的两个数 $x<y$，其需满足可以通过一系列运算使其相邻。那么要满足 $\exist i\in [x,y),O_i=+$，这样它们才能拼起来。

如果 $x+1=y$，那么必然 $O_x=+$。  
否则 $x+1<y$，只有 $O_x=O_{y-1}=+$ 的时候不合法，这时 $x,y$ 中间至少会存在一个数，然后其他情况都是合法的。

设 $dp_i$ 表示以 $i$ 结尾的合法序列数，那么对于每个 $O_i=|$，都可以作为终止状态，初始状态是 $dp_1=1$。

考虑转移，记：

$$pre_i=\sum_{1\le j\le i,O_j=+}dp_j\\prv_i=\sum_{1\le j\le i,O_j=|}dp_j\\t=\max(\{1\}\cup\{j\mid 1\le j<i, O_j=+\})$$


先分类讨论：

若 $O_{i-1}=+$，由先前结论，能转移到 $dp_i$ 的 $dp_j$，要么满足 $j=i-1$，要么满足 $O_j=|$。因此转移方程为：

$$dp_i=prv_{i-2}+dp_{i-1}$$

若 $O_{i-1}=|$，其能作为右端点，可以产生贡献。能转移到 $dp_i$ 的 $dp_j$，要么满足 $O_j=+$，要么满足 $O_j=|$ 且 $\exist k\in [j,i),O_k=+$，即 $j < t$。因此转移方程为：

$$dp_i=pre_{i-2}+prv_{t-1}+1$$

答案就是 $dp_n+prv_{n-1}$。

### 代码

```cpp
#include<bits/stdc++.h>
#define cin_fast ios::sync_with_stdio(false) , cin.tie(0) , cout.tie(0)
//#define int long long
#define in(a) a = read()
#define PII pair<int , int>
using namespace std;
typedef long long ll;
const int N = 1e6 + 5 , mod = 998244353 , inf = 0x3f3f3f3f;
const long long INF = 0x3f3f3f3f3f3f3f3f;
inline int read() {
    int x = 0 , ch = getchar() , f = 0;
    while('9' < ch || ch < '0') f |= ch == '-' , ch = getchar();
    while('0' <= ch && ch <= '9') x = (x << 3) + (x << 1) + ch - '0' , ch = getchar();
    return f ? -x : x;
}
int n;
string s;
ll dp[N] , pre[N] , prv[N];
signed main() {
    cin_fast;
    cin >> n >> s;
    s = ' ' + s;
    int j = 1;
    dp[1] = 1;
    if(s[1] == '+') pre[1] = 1;
    else prv[1] = 1;
    for(int i = 2 ; i < n ; i ++) {
        if(s[i - 1] == '+') dp[i] = (dp[i - 1] + prv[i - 2]) % mod;
        else dp[i] = (pre[i - 2] + prv[j - 1] + 1) % mod;
        if(s[i] == '+') pre[i] = (pre[i - 1] + dp[i]) % mod , j = i , prv[i] = prv[i - 1];
        else pre[i] = pre[i - 1] , prv[i] = (prv[i - 1] + dp[i]) % mod;
    }
    if(s[n - 1] == '+') cout << (dp[n - 1] + prv[n - 2] + prv[n - 1]) % mod;
    else cout << (pre[n - 2] + prv[j - 1] + 1 + prv[n - 1]) % mod;
    return 0;
}

```
