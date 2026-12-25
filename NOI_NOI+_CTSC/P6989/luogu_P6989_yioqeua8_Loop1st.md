记对手状态 $i$ 的动作为 $c_i$，能赢动作 $c$ 的动作为 $\text{win}(c)$，敌人的转移为 $\text{trans}(i,c)$。
由于对手的自动机已经知道了，如果知道了起始状态 $s$，那么我们就可以知道任意时刻对手的状态 $u$，然后就可以根据 $u$ 得出应该怎么走。

考虑构造一个自动机，状态 $i$ 只有一个转移 $(c_i,\text{trans}(i,c_i))$，然后状态 $i$ 对应的动作为 $\text{win}(c_i)$，。换句话说，状态 $i$ 可以打败敌人的状态 $i$，并且转移向可以再一次打败敌人下一次操作的状态。显然地，如果知道了起点，从这个自动机上的 $s$ 开始跑即可达到 $100\%$ 获胜。将这个自动机称为 $M$。

考虑枚举每个起点，每次默认 $M$ 从 $1$ 开始跑，如果某一次敌人的状态 $v$ 做出的决策和当前 $M$ 的状态 $u$ 所预期的不一样，就说明需要进行调整，那么考虑给 $u$ 
添加一个转移，$u$ 后面接一个新的 $M$，$\text{trans}(u,c_v)$ 转移向新的 $M$ 的状态 $v$。但是如果之前有一个 $c_v$ 的转移了，就只能继续往下试错。由于之前最多 $n-1$ 个 $c_v$，所以对于任意起点最多错 $n-1$ 次，错误率远小于 $1\%$。
```cpp
namespace Loop1st {
map<int, int> mp = {{'R', 0}, {'P', 1}, {'S', 2}};
int n, vis[N][210];
struct DFA {
    int tot, c[N], to[N][3];
    void print() {
        cout << tot << '\n';
        for (int i = 1; i <= tot; i++) {
            cout << (c[i] == 0 ? 'R' : (c[i] == 1 ? 'P' : 'S')) << ' ';
            cout << max(1, to[i][0]) << ' ' << max(1, to[i][1]) << ' ' << max(1, to[i][2]) << '\n';
        }
    }
} A, B;
void buildM() {
    for (int i = 1; i <= n; i++) {
        int u = ++A.tot;
        A.c[u] = (B.c[i] + 1) % 3;
        A.to[u][B.c[i]] = A.tot - i + B.to[i][A.c[u]];
    }
}
void build(int s) {
    int u = 1, v = s;
    while (!vis[u][v]) { // 出现环就说明赢了
        vis[u][v] = 1;
        int x = A.c[u], y = B.c[v]; 
        if (!A.to[u][y]) {
            buildM();
            A.to[u][y] = A.tot - n + B.to[v][x];
        }
        u = A.to[u][y];
        v = B.to[v][x];
    }
}
void Main(int tc) {
    cin >> n;
    for (int i = 1; i <= n; i++) {
        char ch; cin >> ch >> B.to[i][0] >> B.to[i][1] >> B.to[i][2];
        B.c[i] = mp[ch];
    }
    buildM();
    for (int i = 1; i <= n; i++) build(i);
    A.print();
}

}
```
