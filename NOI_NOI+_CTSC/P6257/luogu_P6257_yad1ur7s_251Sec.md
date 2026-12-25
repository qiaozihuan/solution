首先把所有串翻转过来，那么题目直接给的就是一棵字典树，这明示了我们建一个广义 SAM，然后我们得到了一个 Parent Tree。考虑一个人的名字对答案的贡献，容易发现它会将 Parent Tree 上对应节点的所有祖先的答案加 $1$，于是直接树上差分最后一遍 DFS 统计。

预处理完之后每个询问直接在 SAM 上找到对应节点输出答案即可。记得翻转字符串。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
struct Node {
    int ch[26], prt, len;
    Node &operator=(const Node &o) {
        for (int i = 0; i < 26; i++) ch[i] = o.ch[i];
        prt = o.prt; len = o.len;
        return *this;
    }
} f[2000020];
int cnt = 1;
int Ins(int c, int las) {
    int s = ++cnt, p = las;
    f[s].len = f[las].len + 1;
    for (; p && !f[p].ch[c]; p = f[p].prt) f[p].ch[c] = s;
    if (!p) {
        f[s].prt = 1;
        return s;
    }
    int q = f[p].ch[c];
    if (f[q].len == f[p].len + 1) {
        f[s].prt = q;
        return s;
    }
    int r = ++cnt;
    f[r] = f[q]; f[r].len = f[p].len + 1;
    int t = p;
    while (t && f[t].ch[c] == q) {
        f[t].ch[c] = r;
        t = f[t].prt;
    }
    f[q].prt = f[s].prt = r;
    return s;
}
int w[2000020];
int id[1000005];
struct Edge {
    int to, next;
    Edge() {}
    Edge(int to, int next) : to(to), next(next) {}
} e[2000020];
int head[2000020], len;
void InsE(int u, int v) {
    e[++len] = Edge(v, head[u]);
    head[u] = len;
}
int n, k;
void DFS(int u) {
    for (int i = head[u]; i; i = e[i].next) {
        int v = e[i].to;
        DFS(v);
        w[u] += w[v];
    }
}
int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr); cout.tie(nullptr);
    cin >> n >> k;
    id[0] = 1;
    for (int i = 1; i <= n; i++) {
        char c; int p;
        cin >> c >> p;
        id[i] = Ins(c - 'A', id[p]);
        w[id[i]]++;
    }
    for (int i = 2; i <= cnt; i++) InsE(f[i].prt, i);
    DFS(1);
    while (k--) {
        string s;
        cin >> s;
        reverse(s.begin(), s.end());
        int p = 1;
        for (char c : s) p = f[p].ch[c - 'A'];
        cout << w[p] << '\n';
    }
	return 0;
}
```
