### [P6257](https://www.luogu.com.cn/problem/P6257)

考虑题目给出的名字都是前面加一个字母，这非常不友好，所以我们考虑每次在后面加一个字母，然后将所有的询问串都翻转。这样题目就转化成了查找有多少个人名字后缀包含某个询问串。

这就比较好做了，我们可以对于所有翻转的查询串建立 AC 自动机，然后对于所有的名字建 Trie。显然根据题目给出的名字结构是非常好建 Trie 的。

接着我们考虑一个名字在 AC 自动机中出现的后缀肯定是一条 fail 链，所以我们不妨建出 fail 树。直接跳显然不对，但我们只要在最长的后缀的位置标记，最后用拓扑排序或者 dfs 计算答案即可。

```cpp
#include <bits/stdc++.h>
#define rep(i, a, b) for (int i = (a); i <= (b); i ++)
#define fro(i, a, b) for (int i = (a); i >= b; i --)
#define INF 0x3f3f3f3f
#define eps 1e-6
#define lowbit(x) (x & (-x))
#define initrand srand((unsigned)time(0))
#define random(x) ((LL)rand() * rand() % (x))
#define eb emplace_back
using namespace std;
typedef long long LL;
typedef pair<int, int> PII;
typedef pair<double, int> PDI;
inline int read() {
    int x = 0, f = 1;
    char ch = getchar();
    while (ch < '0' || ch > '9') { if (ch == '-') f = -1; ch = getchar(); }
    while (ch >= '0' && ch <= '9') { x = (x << 1) + (x << 3) + (ch ^ 48); ch = getchar(); }
    return x * f;
}

const int N = 1000010;
int n, m;
int tr[N][26], ed[N];
char s[N];

struct AC {
    int tr[N][26], tot, fail[N], cnt[N];
    int h[N], e[N], ne[N], idx;
    
    void add(int a, int b) {
        e[idx] = b, ne[idx] = h[a], h[a] = idx ++;
    }

    int insert(string s) {
        int p = 0;
        for (int i = s.size() - 1; i >= 0; i --) {
            int c = s[i] - 'A';
            if (!tr[p][c]) tr[p][c] = ++ tot;
            p = tr[p][c];
        }
        return p;
    }

    void build() {
        queue<int> q;
        for (int i = 0; i < 26; i ++)
            if (tr[0][i]) q.push(tr[0][i]);
        while (q.size()) {
            int u = q.front(); q.pop();
            for (int i = 0; i < 26; i ++) {
                int p = tr[u][i];
                if (!p) tr[u][i] = tr[fail[u]][i];
                else {
                    fail[p] = tr[fail[u]][i];
                    q.push(p);
                }
            }
        }
    }

    void build_graph() {
        memset(h, -1, sizeof h);
        for (int i = 1; i <= tot; i ++) add(fail[i], i);
    }

    void dfs(int u) {
        for (int i = h[u]; ~i; i = ne[i]) {
            int j = e[i];
            dfs(j);
            cnt[u] += cnt[j];   
        }
    }
} ac;

void dfs(int x, int y) {
    ac.cnt[y] ++;
    for (int i = 0; i < 26; i ++)
        if (tr[x][i])
            dfs(tr[x][i], ac.tr[y][i]); 
}

int main() {
    n = read(), m = read();
    for (int i = 1; i <= n; i ++) {
        scanf("%s", s);
        int c = *s - 'A', p = read();
        tr[p][c] = i;
    }

    for (int i = 1; i <= m; i ++) {
        string s; cin >> s;
        ed[i] = ac.insert(s);
    }

    ac.build(); dfs(0, 0); 
    ac.build_graph(); ac.dfs(0);

    for (int i = 1; i <= m; i ++) printf("%d\n", ac.cnt[ed[i]]);
    return 0;
}
```
