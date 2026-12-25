异或粽子 Second Edition

考虑使用 01 trie 维护，从低位向高位建树，子树内维护异或和与数的个数，显然可以合并信息。

单点修改是好做的，删除一个数再插入一个数即可。

全局加一，首先考虑根节点的左右子节点应当互换，其次，被换到左子节点的子树也应当被全体加一，递归下去即可。

全局查询异或和就不用说了，输出根节点的子树内异或和即可。

时空复杂度均为 $O(n\log V)$，可以通过此题。

```cpp
#include <cstdio>
using namespace std;
const int N = 100005;
struct Node {
    int ch[2], dep, sum, cnt;
} node[65 * N];
int cnt, v[N];
void push_up(int p) {
    node[p].sum = node[node[p].ch[0]].sum ^ node[node[p].ch[1]].sum ^ ((node[node[p].ch[1]].cnt & 1) << node[p].dep);
	node[p].cnt = node[node[p].ch[0]].cnt + node[node[p].ch[1]].cnt;
}
void insert(int val, int delta = 1, int p = 1) {
    if (node[p].dep == 20) {
        node[p].sum = 0;
        node[p].cnt += delta;
    } else {
        int & ch = node[p].ch[(val >> node[p].dep) & 1];
        if (ch == 0) {
            cnt++;
            ch = cnt;
            node[ch].dep = node[p].dep + 1;
        }
        insert(val, delta, ch);
        push_up(p);
    }
}
void swap(int & a, int & b) {
    a ^= b ^= a ^= b;
}
void milthm(int p) {
    if (node[p].dep != 20 && p != 0) {
        swap(node[p].ch[0], node[p].ch[1]);
        milthm(node[p].ch[0]);
        push_up(p);
    }
}
int main() {
    // freopen("in.txt", "r", stdin);
    int n, q;
    scanf("%d %d", &n, &q);
    cnt = 1;
    for (int i = 1; i <= n; i++) {
        scanf("%d", &v[i]);
        insert(v[i]);
    }
    int total_add = 0;
    for (int op, x, p; q != 0; q--) {
        scanf("%d", &op);
        if (op == 0) {
            scanf("%d %d", &x, &p);
            insert(v[x] + total_add, -1);
            v[x] = p - total_add;
            insert(p);
        } else if (op == 1) {
            total_add++;
            milthm(1);
        } else {
            printf("%d\n", node[1].sum);
        }
    }
    return 0;
}
```
