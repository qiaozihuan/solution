该题解使用 ChatGPT 生成，已经通过测试数据评测验证。

# 题意简述

给定 $n\times n$ 草坪、滚筒起点和每格所需的草叶方向。滚筒沿上下左右方向移动，一次移动会把沿途所有格子和两端都涂成移动方向。要求涂遍草坪，得到给定图案，并使移动数严格小于 $10n^2$。

# 思路

一段移动能拆成同方向的单位步，草坪上留下的颜色与拆分前相同。先看整个方案的最后一步。如果终点为 $t$，最后一步只能从 $t$ 的目标方向的反方向邻格 $p$ 出发，而且这一步也会把 $p$ 涂成同一个方向。对任意格子 $v$，记 $f(v)$ 为从它沿目标方向走一步到达的位置，位置可能在草坪外。于是确定 $t$ 时，要检查前一个格子 $p$ 在草坪内并满足 $f(p)=t$。

其他格子的最后一次经过都是离开它的那一步。否则滚筒在到达后还得走出去，这次到达就不能算最后一次经过。由此，非终点 $v$ 的最后一步必须走到 $f(v)$。如果后者还不是终点，它的最后一次离开必然更晚。因此，从任意非终点沿着这些最后离开的边走，必须最终到达 $t$。这也刻画了找终点的条件，只要找到所有格子都能沿 $f$ 到达、且存在合法最后一步的格子，后面就能构造方案。

从起点一路沿 $f$ 走。若下一步出界，只有出界前的格子能作为终点。若走回已经见过的格子，则得到了一个有向环，终点必须在这个环上，否则环上的格子无法到达它。取出界前的格子或首次重复的格子为 $z$，沿边的反方向搜索一次。若有格子到不了 $z$，那么它也到不了任何候选终点，因为每个候选都能沿 $f$ 到达 $z$。若所有格子都能到达 $z$，则也都能到达任意候选。此时在候选中挑出一个满足最后一步条件的 $t$。当 $n=1$ 时，最后一步所需的邻格不存在，判为无解。

选好 $t$ 后丢弃它自己的出边，每个其他格子都能沿唯一出边到达它，这些边构成一棵以 $t$ 为根的树。先从起点沿树边走到根，再从根出发遍历整棵树。进入子树时逆着树边走，处理完子树后顺着树边走回父结点。以后不会再进入这棵子树，所以子树根结点最后留下的正是返回父结点时的方向。在根结点安排遍历顺序时，把孩子 $p$ 放到最后，最后一步就会从 $p$ 回到 $t$，涂出 $t$ 指定的方向。走到根至多用 $n^2-1$ 步，遍历时每条边走两次，共至多 $3(n^2-1)$ 步，全部输出为距离为 $1$ 的移动即可。

# 复杂度分析

每个格子至多连出一条边。找终点、反向搜索与构造路径的时间复杂度均为 $O(n^2)$，空间复杂度为 $O(n^2)$。

# 参考代码

```cpp
#include <bits/stdc++.h>
using namespace std;

const string dirs = "lrud";
const int dr[] = {0, 0, -1, 1};
const int dc[] = {-1, 1, 0, 0};

int n;
vector<int> dir, nxt, moves;
vector<vector<int>> pred;
int root, lastChild;

int step(int v, int d) {
    int r = v / n + dr[d], c = v % n + dc[d];
    if (r < 0 || r >= n || c < 0 || c >= n) return -1;
    return r * n + c;
}

// 进入子树后原路返回，使最后一次离开子结点的方向指向父亲。
void tour(int u) {
    auto visit = [&](int v) {
        moves.push_back(dir[v] ^ 1);
        tour(v);
        moves.push_back(dir[v]);
    };
    for (int v : pred[u]) {
        if (v == root || (u == root && v == lastChild)) continue;
        visit(v);
    }
    if (u == root) visit(lastChild);
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int r, c;
    cin >> n >> r >> c;
    int start = (r - 1) * n + c - 1, total = n * n;
    dir.resize(total);
    nxt.resize(total);
    pred.resize(total);
    for (int v = 0; v < total; ++v) {
        char ch;
        cin >> ch;
        dir[v] = dirs.find(ch);
        nxt[v] = step(v, dir[v]);
        if (nxt[v] != -1) pred[nxt[v]].push_back(v);
    }

    int z = start;
    vector<char> seen(total);
    while (!seen[z] && nxt[z] != -1) {
        seen[z] = true;
        z = nxt[z];
    }
    fill(seen.begin(), seen.end(), false);
    vector<int> reachable{z};
    seen[z] = true;
    for (int i = 0; i < int(reachable.size()); ++i) {
        for (int v : pred[reachable[i]]) {
            if (seen[v]) continue;
            seen[v] = true;
            reachable.push_back(v);
        }
    }
    if (int(reachable.size()) != total) {
        cout << "impossible\n";
        return 0;
    }

    root = -1;
    int u = z;
    do {
        int p = step(u, dir[u] ^ 1);
        if (p != -1 && nxt[p] == u) {
            root = u;
            lastChild = p;
            break;
        }
        u = nxt[u];
    } while (u != -1 && u != z);
    if (root == -1) {
        cout << "impossible\n";
        return 0;
    }

    for (int v = start; v != root; v = nxt[v]) moves.push_back(dir[v]);
    tour(root);
    cout << moves.size() << '\n';
    for (int d : moves) cout << 1 << ' ' << dirs[d] << '\n';
}
```
