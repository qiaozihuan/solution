非分治做法。

考虑从前往后依次尝试填左右括号，然后判剩余部分是否合法。朴素方法是用栈暴力，复杂度 $O(n^2)$。

假设现在确定了前 $i$ 位，当前栈字符串为 $s'$，那么合法当且仅当存在一个 $s_{[i+1,n]}$ 的子序列为 $s'$，且每个不在子序列中的连续段都能独立消为空栈。

注意到只需考虑下标字典序最大的子序列，设 $\{ft_i\}$ 为可消空区间建出的树，$f_{i,j}$ 表示最大的 $p$，满足 $p<i,s_p=j$ 且 $s_{[p+1,i-1]}$ 可消为空。二者可交替递推。

然后用一些树上关系即可判定合法。

```cpp
const int N = 1e5 + 5;
int n, ts, ft[N], pl[N], pr[N], f[N][26];
string s;
vector<int> e[N];
void add(int x, int y) {
    e[x].pb(y);
}
void dfs(int x) {
    pl[x] = ++ts;
    for (auto y : e[x])
        dfs(y);
    pr[x] = ts;
}
bool check(int p, int t) {
    return p > t && pl[p - 1] >= pl[t] && pl[p - 1] <= pr[t];
}
int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> s, n = s.size(), s = ' ' + s, ft[0] = -1;
    for (int i = 1; i <= n + 1; i++) {
        for (int j = 0; j < 26; j++)
            f[i][j] = s[i - 1] == j + 'a' ? i - 1 : (~ft[i - 1] ? f[ft[i - 1] + 1][j] : 0);
        ft[i] = f[i][s[i] - 'a'] - 1;
    }
    int p = n;
    while (~ft[p])
        p = ft[p];
    if (p)
        return cout << "-1\n", 0;
    for (int i = 1; i <= n; i++)
        if (~ft[i])
            add(ft[i], i);
    dfs(0);
    stack<int> st;
    st.push(n + 1);
    string ans;
    for (int i = 1; i <= n; i++) {
        int p = f[st.top()][s[i] - 'a'];
        if (check(p, i))
            st.push(p), ans += '(';
        else
            st.pop(), ans += ')';
    }
    cout << ans << '\n';
    return 0;
}
```
