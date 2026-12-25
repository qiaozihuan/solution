ACAM 板子题。

容易想偏到把每个 step 压成一个字符来做多模匹配，这样的字符集大小是 $6\times8\times8\times2$，内存会炸。

实际上题目保证了每个 step 会且仅会在首字母出现 `KQBNPR` 中的一个，于是我们直接把定式和操作中的 step 连起来做匹配是对的。这样的字符集大小就是 $6 + 8 + 8 + 2$。后面就完全是 ACAM 板子了。

```cpp line-numbers
#include <iostream>
#include <string>
#include <vector>
#include <queue>

using namespace std;

const int N = 2e3 + 5, M = 2e6 + 5, K = 1e5 + 5;
int n, m; string qr;

struct Standerd {
    int k;
    string nam, str;
} st[N];
bool apr[N];

int id[130];
inline void init () {
    id['K'] = 1, id['Q'] = 2, id['B'] = 3, id['N'] = 4, id['R'] = 5, id['P'] = 6,
    id['a'] = 7, id['b'] = 8, id['c'] = 9, id['d'] = 10, id['e'] = 11, id['f'] = 12,
    id['g'] = 13, id['h'] = 14, id['1'] = 15, id['2'] = 16, id['3'] = 17, id['4'] = 18,
    id['5'] = 19, id['6'] = 20, id['7'] = 21, id['8'] = 22, id['x'] = 23;
}

const int Node = 8 * K;
struct ACAM {
    int nxt[Node][25], fail[Node], idx;
    bool pas[Node];
    vector <int> ord;
    vector <int> exst[Node];
    inline void insert (const string &x, int num) {
        int pos = 0;
        for (char ch : x) {
            int dir = id[ch];
            if (!nxt[pos][dir]) nxt[pos][dir] = ++ idx;
            pos = nxt[pos][dir];
        }
        exst[pos].push_back(num);
    }
    inline void getfail () {
        queue <int> que;
        for (int i = 1; i <= 23; ++ i)
            if (nxt[0][i]) que.push(nxt[0][i]), ord.push_back(nxt[0][i]);
        while (!que.empty()) {
            int x = que.front(); que.pop();
            for (int i = 1; i <= 23; ++ i) {
                if (nxt[x][i]) {
                    fail[nxt[x][i]] = nxt[fail[x]][i];
                    que.push(nxt[x][i]), ord.push_back(nxt[x][i]);
                } else {
                    nxt[x][i] = nxt[fail[x]][i];
                }
            }
        }
    }
    inline void query (const string &x) {
        int pos = 0;
        for (char ch : x) {
            int dir = id[ch];
            pos = nxt[pos][dir];
            pas[pos] = true;
        }
        for (int i = ord.size() - 1; ~i; -- i)
            pas[fail[ord[i]]] |= pas[ord[i]];
        for (int i = 1; i <= idx; ++ i) if (pas[i])
            for (int sta : exst[i]) apr[sta] = true;
    }
} ac;

int main () {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    init();
    cin >> n >> m;
    for (int i = 1; i <= n; ++ i) {
        cin >> st[i].k;
        getline(cin, st[i].nam), getline(cin, st[i].nam);
        for (int j = 1; j <= st[i].k; ++ j) {
            string inp; cin >> inp;
            st[i].str += inp;
        }
        ac.insert(st[i].str, i);
    }
    for (int i = 1; i <= m; ++ i) {
        string inp; cin >> inp;
        qr += inp;
    }
    ac.getfail();
    ac.query(qr);
    for (int i = 1; i <= n; ++ i)
        if (apr[i]) cout << st[i].nam << '\n';
    return 0;
}
```
