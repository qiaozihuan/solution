T3，考场根本不会，考后贺了【数据删除】h 才贺懂。

题意不太好简述，大体就是给定若干箱子用唯一钥匙打开，打开后可以获得其中钥匙（可能没有），初始若干钥匙求打开所有箱子的最小字典序方案。

## 思路

考虑 DP 肯定是不行的，状态数太多了。

贪心呢？貌似是可以的，我们需要 check 打开一个箱子后全局的合法性，check 需要 $n^2$ 次，如果可以 $\mathcal{O}(n)$ check 就能在合理时间内解决这道题了。

这里有一个结论：

- 对于任意状态，其有解而且仅当可以获得的量 $\ge$ 需求量且每种需要的钥匙都可以被获得。

对于前者是好处理的，后者将钥匙视为点，将打开此箱子需要的钥匙向箱子内的钥匙连边并 bfs 判断即可。

现在问题重在证明这个结论，这也是本题的难点。

- 必要性显然，考虑证明充分性。

- 发现其可以转换为证明存在一个当前可以打开的箱子使得打开后不影响连通性，数量要求显然无影响。

- 首先选择一个当前有的任意钥匙 $a$，然后进行一个分的讨。

  - 若此钥匙拥有数量已经大于需求量，乱开箱子显然不影响。

  - 否则仍然进行一个分的讨：

    - $\forall$ 钥匙 $x$，我们需要证明钥匙 $x$ 仍然可以被获得（即在图上可达）。

    - 设 $t_{a, 1}, t_{a, 2}...t_{a, n}$ 为获得 $a$ 的一条合法路径，$t_{x, 1}, t_{x, 2}...t_{x, m}$ 为获得 $x$ 的一条合法路径（注意合法路径的定义，我们钦定 $t_{a, 1}, t_{s, 1}$ 是已拥有的钥匙），我们尝试消耗 $t_{a, 1}$ 获得 $t_{a, 2}$。

    - 若 $t_{a, 1} \ne a$：

      - 若这两条不存在路径交，肯定无影响，否则会形如下图：

        ![](https://cdn.luogu.com.cn/upload/image_hosting/m63cgckl.png)

      - 由上我们现在选择用 $1$ 开 $2$，是这样的：

      ![](https://cdn.luogu.com.cn/upload/image_hosting/iejhofcj.png)

      - 此时原本的路径肯定不合法了，如上例不难发现存在新路径 $2 \to 3 \to 9 \to 10 \to c$，因为我们虽然截断了路径 $c$，但是由于有路径交的存在于是可以从路径 $a$ 转到路径 $c$ 使其合法。

      - 形式化的，若 $t_{a, 1} \ne a$，则考虑获得 $t_{a, 2}$，有 $\forall c|t_c \cap t_a \ne \varnothing$ 时可以找到最大的 $j \in t_c \cap t_a$ 和其对应的在 $a$ 上的下标 $k$，并构造新路径 $t_{a, 2} \to t_{a, 3} \to ... \to t_{a, j} \to t_{c, k} \to...\to t_{c, m}$，不难发现 $t_{c, k + 1} \to t_{c, m}$ 这一段因为与 $t_a$ 无交所以是正确的。

    - 若 $t_{a, 1} = a$

      - 发现此时直接获取并令 $a = t_{a, 2}$ 就可以转换为上述情况。

- 证毕。

实现难度是不存在的，这里不多赘述。

总时间复杂度 $\mathcal{O}(n^3)$。

## code

```c++
#include <bits/stdc++.h>
#define pii pair<int, int>
#define st first
#define nd second
using namespace std;
const int N = 210;
int n, k, t[N], o[N], vis[N];
int wnt[N], num[N];//wnt[i]表示箱子i的需求,num[i]表示需要钥匙i的总数量
vector<int> key[N], ans;//key[i]存储第i个箱子内的钥匙
vector<pii> dr[N];
queue<int> q;

bool check() {//bfs判断所有需要钥匙是否可达
    for (int i = 1; i <= 200; i ++)
        o[i] = 0;
    for (int i = 1; i <= 200; i ++)
        if (t[i])
            o[i] = 1, q.push(i);
    while (!q.empty()) {
        int u = q.front();
        q.pop();
        for (pii i : dr[u]) {
            int v = i.st, id = i.nd;
            if (vis[id] || o[v])
                continue;
            o[v] = 1;
            q.push(v);
        }
    }
    for (int i = 1; i <= 200; i ++)
        if (num[i] && !o[i])
            return 0;
    return 1;
}
void init() {
    ans.clear();
    for (int i = 1; i <= 200; i ++) {
        key[i].clear(), dr[i].clear();
        vis[i] = o[i] = t[i] = wnt[i] = num[i] = 0;
    }
}
int main() {
    int T;
    cin >> T;
    for (int q = 1; q <= T; q ++) {
        init();
        cin >> k >> n;
        for (int i = 1, x; i <= k; i ++)
            cin >> x, t[x] ++;
        for (int i = 1, x, cnt, v; i <= n; i ++) {
            cin >> wnt[i] >> cnt;
            num[wnt[i]] ++;
            while (cnt --) {
                cin >> v;
                dr[wnt[i]].push_back({v, i});
                key[i].push_back(v);
            }
        }

        for (int id = 1; id <= n; id ++) {
            for (int i = 1; i <= n; i ++) {
                if (vis[i] || !t[wnt[i]])
                    continue;
                
                t[wnt[i]] --, num[wnt[i]] --;//假设打开i箱子判断是否有解
                vis[i] = 1;
                for (int v : key[i])
                    t[v] ++;
                if (check()) {
                    ans.push_back(i);
                    break;
                }
                t[wnt[i]] ++, num[wnt[i]] ++;//状态回溯
                vis[i] = 0;
                for (int v : key[i])
                    t[v] --;
            }
        }
        if (ans.size() != n) {
            cout << "Case #" << q << ": IMPOSSIBLE\n";
            continue;
        }
        cout << "Case #" << q << ": ";
        for (int i : ans)
            cout << i << ' ';
        cout << '\n';
    }
    return 0;
}//数量条件若不满足一定无法打开所有箱子，这里没有加特判
```

## 后记

woc 这应该是我目前写过最长的题解了，前前后后花了有 12h（也许）时间，好歹是肝出来了。

思维量不小，而且我大部分时间用在理解他上面了。

~~跟官解好像有细微差别，希望没锅。~~
