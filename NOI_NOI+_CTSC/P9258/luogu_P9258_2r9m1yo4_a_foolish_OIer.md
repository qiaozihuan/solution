把 $\texttt{L}$ 和 $\texttt{P}$ 分别看成左右括号。

考虑如何求出一个字符串 $s$ 左括号比右括号恰好多 $j$ 个的本质不同子序列个数 $f(j)$。把字符串看成 $\pm 1$ 序列，记第 $i$ 个字符最近的与它相同的位置是 $p_i$。

由本质不同子序列类似的转移得到 $f_{i,j}=f_{i-1,j}+f_{i-1,j-a_i}-f_{p_i-1,j-a_i}$，对 $O(n^2)$ 个可能的串暴力 dp 得到 $O(n^2|s|^2)$ 做法。

直接暴力算所有的太劣，一种想法就是直接把前后合并起来，具体地再反着跑出 $g(j)$ 表示倒着的串右括号比左括号多 $j$ 个的本质不同子序列个数，然后把 $f(j)\cdot g(j)$ 全部加起来，但是这样是有重复的。

类似于本质不同子序列的思考方式，找出左边的串最右边的左右括号位置和右边的串最左边的左右括号位置。算重的串一定这两个相同括号恰取了一个，于是把左右两边的方案数乘起来减掉得到答案。

但是这样空间 $O(n|s|^2)$，事实上一个串只用到了 $6$ 个位置，于是空间就 $O(|s|^2)$ 了。 

```cpp
#include <bits/stdc++.h>
using namespace std;
mt19937 Rand(665431);
#define LL long long
#define endl '\n'

const int N = 610;
const int mod = 1e9 + 7;

int n,m;
int b[N],ll[N],lr[N],rl[N],rr[N];
int dp[N][N][6];
int f[N][N],g[N][N];
string s[N];

void add (int &x,int y){ x += y; if (x >= mod) x -= mod; if (x < 0) x += mod; }
void solve(){
    cin >> n;
    for (int p = 1 ; p <= n ; p++){
        cin >> s[p]; b[p] = s[p].size();
        s[p] = " " + s[p];
        for (int i = 1 ; i <= b[p] ; i++) s[p][i] = (s[p][i] == 'L' ? '(' : ')');
        for (int i = 0 ; i <= b[p] + 5 ; i++)
            for (int j = 0 ; j <= b[p] + 5 ; j++)
                f[i][j] = g[i][j] = 0;
        f[0][0] = g[b[p] + 1][0] = 1;
        int pf = 0,pg = 0;
        for (int i = 1 ; i <= b[p] ; i++){
            for (int j = 0 ; j <= i ; j++){
                f[i][j] = f[i - 1][j];
                if (s[p][i] == '(' && j >= 1) add(f[i][j],f[i - 1][j - 1] - (pf ? f[pf - 1][j - 1] : 0));
                if (s[p][i] == ')' && j < i) add(f[i][j],f[i - 1][j + 1] - (pg ? f[pg - 1][j + 1] : 0));
            }
            if (s[p][i] == '(') pf = i;
            else pg = i;
        }
        pf = pg = 0;
        for (int i = b[p] ; i >= 1 ; i--){
            for (int j = 0 ; j <= b[p] - i + 1 ; j++){
                g[i][j] = g[i + 1][j];
                if (s[p][i] == ')' && j >= 1) add(g[i][j],g[i + 1][j - 1] - (pg ? g[pg + 1][j - 1] : 0));
                if (s[p][i] == '(' && j < b[p] - i + 1) add(g[i][j],g[i + 1][j + 1] - (pf ? g[pf + 1][j + 1] : 0));
            }
            if (s[p][i] == '(') pf = i;
            else pg = i;
        }
        ll[p] = lr[p] = b[p] + 1;
        for (int i = b[p] ; i >= 1 ; i--){
            if (s[p][i] == '(') ll[p] = i;
            else lr[p] = i;
        }
        rl[p] = rr[p] = 0;
        for (int i = 1 ; i <= b[p] ; i++){
            if (s[p][i] == '(') rl[p] = i;
            else rr[p] = i;
        }
        for (int i = 0 ; i <= b[p] ; i++) dp[p][i][0] = f[b[p]][i];
        for (int i = 0 ; i <= b[p] ; i++) dp[p][i][1] = g[1][i];
        if (rl[p]) for (int i = 0 ; i <= b[p] ; i++) dp[p][i][2] = f[rl[p] - 1][i];
        if (rr[p]) for (int i = 0 ; i <= b[p] ; i++) dp[p][i][3] = f[rr[p] - 1][i];
        if (ll[p] != b[p] + 1) for (int i = 0 ; i <= b[p] ; i++) dp[p][i][4] = g[ll[p] + 1][i];
        if (lr[p] != b[p] + 1) for (int i = 0 ; i <= b[p] ; i++) dp[p][i][5] = g[lr[p] + 1][i];
    }
    for (int x = 1 ; x <= n ; x++){
        for (int y = 1 ; y <= n ; y++){
            int res = 0;
            for (int k = 0 ; k <= min(b[x],b[y]) ; k++){
                add(res,(LL)dp[x][k][0] * dp[y][k][1] % mod);
                add(res,mod - (LL)dp[x][k][2] * dp[y][k + 1][4] % mod);
                add(res,mod - (LL)dp[x][k + 1][3] * dp[y][k][5] % mod);
            }
            cout << (res - 1 + mod) % mod << ' ';
        }
        cout << endl;
    }
}
int main(){
    #ifndef ONLINE_JUDGE
        freopen("test.in","r",stdin);
        freopen("test.out","w",stdout);
    #endif 
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    int T = 1; //cin >> T;
    while (T--) solve();
    return 0;
}
```
