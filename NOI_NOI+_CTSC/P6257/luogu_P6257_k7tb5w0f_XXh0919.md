## 题意

给你一棵有根树，树的每个节点是一个大写字母。多次询问，每次询问统计树上从任意一个节点出发到根的路径字符串中，以给定字符串为前缀的路径数量。

## 解法

显然需要对模式串的反串建立 AC 自动机，把查询前缀变成查询后缀。然后你就把题目给出的树扔到 AC 自动机上匹配，每次遍历一个儿子就在自动机上转移到对应的状态，并将这个状态的计数器加上 $1$。最后在 fail 树上跑一个拓扑计算答案即可。

所以最终你可以发现这个题其实是 [P5357](https://www.luogu.com.cn/problem/P5357) 的树上版本。

:::success[Code]
```cpp
int n, q;
int trie[N][26], idx;
map <string, int> mp;
int id[N];
char s[N];
string str[N];
int fail[N];
vector <int> g[N];
i64 ans[N];
i64 deg[N], tag[N];

inline void insert (string s, int i) {
    int p = 0;
    for (char ch : s) {
        int c = ch - 'A';
        if (!trie[p][c]) trie[p][c] = ++ idx;
        p = trie[p][c];
    }
    id[p] = i;
}

inline void Success () {
    queue <int> q;
    for (int i = 0; i < 26; ++ i) {
        if (trie[0][i]) {
            fail[trie[0][i]] = 0;
            q.emplace (trie[0][i]);
        }
    }
    while (!q.empty ()) {
        int p = q.front ();
        q.pop ();
        for (int c = 0; c < 26; ++ c) {
            if (trie[p][c]) {
                fail[trie[p][c]] = trie[fail[p]][c];
                deg[fail[trie[p][c]]] ++;
                q.emplace (trie[p][c]);
            } else trie[p][c] = trie[fail[p]][c];
        }
    }
}

void dfs (int u, int fa, int p) {
    p = trie[p][s[u] - 'A'];
    ++ tag[p];
    for (int v : g[u]) {
        if (v == fa) continue;
        dfs (v, u, p);
    }
}

inline void topo () {
    queue <int> q;
    for (int i = 0; i <= idx; ++ i) {
        if (deg[i] == 0) q.push (i); 
	}
    while (!q.empty ()) {
        int u = q.front ();
        q.pop ();
        ans[id[u]] = tag[u];
        int v = fail[u];
        deg[v] --;
        tag[v] += tag[u];
        if (deg[v] == 0) q.push (v);
    }
}

int main () {
    cin >> n >> q;
    for (int i = 1; i <= n; ++ i) {
        int fa;
        cin >> s[i] >> fa;
        g[i].eb (fa), g[fa].eb (i);
    }
    for (int i = 1; i <= q; ++ i) {
        cin >> str[i];
        reverse (str[i].begin(), str[i].end());
        insert (str[i], i);
        mp[str[i]] = i;
    }
    Success ();
    dfs (1, 0, 0);
    topo ();
    for (int i = 1; i <= q; ++ i) cout << ans[mp[str[i]]] << endl;
    return 0;
}
```
:::
