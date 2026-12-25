首先考虑对题目中的限制进行转化。显然，一个限制 $(x,y)$ 的意思是 $\max\limits_{i = x + 1}^{y - 1} a_i \leq \max\limits_{i = 1}^x a_i < a_y$。

那么，我们定义一个值域为 $\{0,1,2\}$ 的数组 $x$，其中 $x_i$ 表示 $a_i$ 和 $\max\limits_{j = 1}^{i - 1} a_j$ 的关系。具体地，当 $x_i = 0$ 时，表示未知大小关系；当 $x_i = 1$ 时，表示 $a_i$ 必须**不严格大于** $\max\limits_{j = 1}^{i - 1} a_j$；当 $x_i = 2$ 时，$a_i$ 必须**严格大于** $\max\limits_{j = 1}^{i - 1} a_j$。

此时，一个限制 $(x,y)$ 转化为了 $x_{x + 1 \sim y - 1} = 1$，且 $x_y = 2$。由于题目中保证了有解，所以不会出现 $x_i$ 既要等于 $1$，又要等于 $2$ 的情况。

现在就可以动态规划求解了！我们令 $dp_{i, j}$ 表示考虑到第 $i$ 个位置，且 $\max\limits_{k = 1}^i a_k = j$，的方案数。

显然，有如下转移：

$$
dp_{i,j} = 
\begin{cases}
dp_{i - 1,j} \times j + \sum\limits_{k = 1}^{j - 1} dp_{i - 1, k}, \qquad \texttt{if } x_i = 0\\
dp_{i - 1,j} \times j, \qquad \texttt{if } x_i = 1\\
\sum\limits_{k = 1}^{j - 1} dp_{i - 1, k}, \qquad \texttt{if } x_i = 2
\end{cases}
\tag{1}
$$

如果直接按照 $(1)$ 式去做，我们就得到了一份 $\mathcal{O}(nC^2)$ 的解法！

但注意到，$\sum\limits_{k = 1}^{j - 1} dp_{i - 1, k}$ 这个东西实际上可以用前缀和代替。

因此我们令 $s_{i,j}$ 表示 $\sum\limits_{k = 1}^{j} dp_{i, k}$，则可以得到：

$$
dp_{i,j} = 
\begin{cases}
dp_{i - 1,j} \times j + s_{i - 1, j - 1}, \qquad \texttt{if } x_i = 0\\
dp_{i - 1,j} \times j, \qquad \texttt{if } x_i = 1\\
s_{i - 1, j - 1}, \qquad \texttt{if } x_i = 2
\end{cases}
\tag{2}
$$

按照 $(2)$ 式，我们得到了 $\mathcal{O}(nC)$ 的解法，理论可以通过所有 $n,C \leq 5000$ 的测试点，能够获得 $75$ 分。

参考代码（时间复杂度 $\mathcal{O}(nC)$，获得 $75pts$）：

```cpp
#include<bits/stdc++.h>
#define ll long long //DON'T use #define int long long
using namespace std;
inline int read(){
    int x = 0, f = 1;
    char ch = getchar();
    while(!isdigit(ch)){
        if(ch == '-') f = -1;
        ch = getchar();
    }
    while(isdigit(ch)){
        x = (x << 1) + (x << 3) + (ch ^ 48);
        ch = getchar();
    }
    return x * f;
}
const int Mod = 1e9 + 7;
int n, q, C, x[5005], s[5005][5005], dp[5005][5005];
signed main(){
    n = read(), q = read(), C = read();
    while(q--){
        int a = read(), h = read();
        for(int i = a + 1; i <= h - 1; i++) x[i] = 1;
        x[h] = 2;
    }
    for(int j = 1; j <= C; j++) dp[1][j] = 1, s[1][j] = j % Mod;
    for(int i = 2; i <= n; i++){
        for(int j = 1; j <= C; j++){
            if(x[i] == 0){
                dp[i][j] = ((ll)dp[i - 1][j] * j % Mod + s[i - 1][j - 1]) % Mod;
            }else if(x[i] == 1){
                dp[i][j] = (ll)dp[i - 1][j] * j % Mod;
            }else{
                dp[i][j] = s[i - 1][j - 1] % Mod;
            }
            s[i][j] = (s[i][j - 1] + dp[i][j]) % Mod;
        }
    }
    int ans = 0;
    for(int i = 1; i <= C; i++) ans = (ans + dp[n][i]) % Mod;
    cout << ans << '\n';
    return 0;
}
```

P.S. 空间限制有点紧，不能写 `#define int long long`。

---

接下来考虑继续优化。显然复杂度里带个 $n$ 肯定是不行的。

注意到有很多 $x_i$ 是连续一样的，因此可以把连续一样的一段 $x_i$ 变成一个点。

我们记 $len_i$ 表示第 $i$ 段的长度，$x_i$ 表示第 $i$ 段的状态。

还是跟刚才一样做动态规划，但此时长度为 $len_i$，所以选择次数应该是 $len_i$ 次方的。

转移方程如下：

$$
dp_{i,j} = 
\begin{cases}
dp_{i - 1,j} \times j^{len_i} + (j^{len_i} - (j - 1)^{len_i})\times\sum\limits_{k = 1}^{j - 1} dp_{i - 1, k}, \qquad \texttt{if } x_i = 0\\
dp_{i - 1,j} \times j^{len_i}, \qquad \texttt{if } x_i = 1\\
\sum\limits_{k = 1}^{j - 1} dp_{i - 1, k}, \qquad \texttt{if } x_i = 2
\end{cases}
\tag{3}
$$

其中 $j^{len_i} - (j - 1)^{len_i}$ 的意义是填写 $len_i$ 个值域为 $[1,j]$ 的整数序列的方案数减去填写 $len_i$ 个值域为 $[1,j-1]$ 的整数序列的方案数，显然这等于填写 $len_i$ 个值域为 $[1,j]$ 的整数序列但必须存在至少一个 $j$ 的方案数。

同样的前缀和优化 $(3)$ 式，可以得到：

$$
dp_{i,j} = 
\begin{cases}
dp_{i - 1,j} \times j^{len_i} + (j^{len_i} - (j - 1)^{len_i}) \times s_{i - 1, j - 1}, \qquad \texttt{if } x_i = 0\\
dp_{i - 1,j} \times j^{len_i}, \qquad \texttt{if } x_i = 1\\
s_{i - 1, j - 1}, \qquad \texttt{if } x_i = 2
\end{cases}
\tag{4}
$$

此时 $(4)$ 式中的 $i$ 是 $\mathcal{O}(q)$ 级别的，于是结合快速幂就做完了。

参考代码（时间复杂度 $\mathcal{O}(qC\log n)$，获得 $100pts$）：

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
inline int read(){
    int x = 0, f = 1;
    char ch = getchar();
    while(!isdigit(ch)){
        if(ch == '-') f = -1;
        ch = getchar();
    }
    while(isdigit(ch)){
        x = (x << 1) + (x << 3) + (ch ^ 48);
        ch = getchar();
    }
    return x * f;
}
const int Mod = 1e9 + 7;
inline int fp(int a, int b){
    ll res = 1;
    while(b){
        if(b & 1) res = (ll)res * a % Mod;
        a = (ll)a * a % Mod;
        b >>= 1;
    }
    return res;
}
int n, q, C, len[5005], x[5005], dp[5005][10005], s[5005][10005];
struct Node{
    int l, r;
    int x;
};
inline bool cmp(Node x, Node y){
    // if(x.l <= x.r && y.l > y.r) return true;
    if(x.l == y.l) return x.r < y.r;
    return x.l < y.l;
}
vector<Node> state1, v;
signed main(){
    n = read(), q = read(), C = read();
    map<int, int> vis;
	bool flag = false;
    while(q--){
        int a = read(), h = read();
        state1.push_back({a + 1, h - 1, 1});
		if(a + 1 <= h - 1) flag = true;
        // _ _ _ _ _ _
        // [   ]
        //   [     ]
        //   [       ]
        if(!vis[h]){
            vis[h] = true;
            v.push_back({h, h, 2});
        }
    }
    sort(state1.begin(), state1.end(), cmp);
	vector<Node> state;
	for(auto p : state1) if(p.l <= p.r) state.push_back(p);
	// for(auto p : state) cout << p.l << ' ' << p.r << '\n';
    if(flag){
        int lstl = state[0].l, lstr = state[0].l;
        for(auto p : state){
            int l = p.l, r = p.r;
            // cout << l << ' ' << r << '\n';
            if(l > r) continue;
            if(l <= lstr){
                lstr = max(lstr, r);
            }else{
                v.push_back({lstl, lstr, 1});
                lstl = l, lstr = r;
            }
        }
        v.push_back({lstl, lstr, 1});
    }
    sort(v.begin(), v.end(), cmp);
    int sz = v.size(), lst = 1;
    for(int i = 0; i < sz; i++){
        if(lst <= v[i].l - 1) v.push_back({lst, v[i].l - 1, 0});
        lst = v[i].r + 1;
    }
    if(lst <= n) v.push_back({lst, n, 0});
    sort(v.begin(), v.end(), cmp);
    // for(auto p : v) cout << p.l << ' ' << p.r << ' ' << p.x << '\n';
    int realn = 0;
    for(auto p : v){
        if(p.l > p.r) continue;
        realn++;
        len[realn] = p.r - p.l + 1, x[realn] = p.x;
    }
    // for(int i = 1; i <= realn; i++) cout << len[i] << ' ' << x[i] << '\n';
    dp[0][0] = 1;
    for(int j = 0; j <= C; j++) s[0][j] = 1;
    for(int i = 1; i <= realn; i++){
        for(int j = 1; j <= C; j++){
            if(x[i] == 0){
                dp[i][j] = ((ll)dp[i - 1][j] * fp(j, len[i]) % Mod + (ll)(fp(j, len[i]) - fp(j - 1, len[i]) + Mod) % Mod * s[i - 1][j - 1] % Mod) % Mod;
            }else if(x[i] == 1){
                dp[i][j] = (ll)dp[i - 1][j] * fp(j, len[i]) % Mod;
            }else{
                dp[i][j] = s[i - 1][j - 1] % Mod;
            }
            s[i][j] = (s[i][j - 1] + dp[i][j]) % Mod;
        }
    }
    int ans = 0;
    for(int i = 0; i <= C; i++) ans = (ans + dp[realn][i]) % Mod;
    cout << ans << '\n';
    return 0;
}
```
