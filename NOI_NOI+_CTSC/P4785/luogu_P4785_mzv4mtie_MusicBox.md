一道非常小清新的思维题。

不难发现，我们每次可以选择交换 $x_i$ 和 $x_{i \times 2}$，以及 $x_i$ 和 $x_{i \times 2 + 1}$ ，请记住，这两个交换是有序的，即我们只能选择前操作后再选择后操作。

那么这个问题就转化到一个二叉树上，我们每次可以选择按照 bfs 序选择是否与左儿子交换，是否与右儿子交换。

我们接下来分析这个过程，我们设父亲，左儿子，右儿子分别为 $a, b, c$。

若 $a = \min(a, b, c)$，我们显然不会和左儿子和右儿子交换，所以显然是不变的。

若 $b = \min(a, b, c)$，我们显然会和左儿子交换，然后不会和右儿子交换。

若 $c = \min(a, b, c)$，我们显然会和右儿子交换，但是是否第一次与左儿子交换，我们并不知道。

我们设 $w = \min(a, b)$，我们假设将 $w$ 放入左子树，它最终会落到 $p1$ 位置，放入右子树，它最终会落到 $p2$ 位置，若 $p1 < p2$，我们会将 $w$ 放入左子树，否则放入右子树。

考虑正确性，若我们将较大数放入那一边，则 $\min(p1, p2)$ 的字符显然会变大，且我们从当前子树位置到 $\min(p1, p2) - 1$ 的字符是不受影响的。

我们设 $f_{i,j}$ 表示，将 $j$ 放置在 $i$ 位置最后会落到哪里。不难发现，我们对于每个 $i$ 查询的一定是它的祖先的节点，或者它祖先的左或右儿子，我们可以预处理出来，由于在一颗特殊二叉树上，层高是 $\log n$ 级别的，预处理复杂度 $\mathcal O(n\log n)$，贪心复杂度 $\mathcal O(n)$。

当然，我们也可以不预处理，使用 map 进行记忆化，复杂度 $\mathcal O(n\log^2 n)$。

code:

```cpp
#define mi(a, b, c) min(a, min(b, c))

int n, a[L];
vector<int> nums;
bool ban[L];

map<pii, int> tmp;

int check(int x, int f) {
    if(tmp[{x, f}]) return tmp[{x, f}];
    int l = (x << 1), r = (x << 1 | 1);
    if(l <= n && r <= n) {
        if(f == mi(a[l], a[r], f)) return tmp[{x, f}] = x;
        else if(a[l] == mi(a[l], a[r], f)) return tmp[{x, f}] = check(l, f);
        else { 
            int _x = a[l], _y = f; if(_x > _y) swap(_x, _y);
            int p1 = check(l, _x), p2 = check(r, _x);
            if(p1 < p2) 
                return tmp[{x, f}] = ((_x == f) ? p1 : check(r, f));
            else 
                return tmp[{x, f}] = ((_x == f) ? p2 : check(l, f));
        }
    } else if(l <= n) {
        if(f == min(a[l], f)) return tmp[{x, f}] = x;
        else return tmp[{x, f}] = check(l, f);
    } else {
        return tmp[{x, f}] = x;
    }
}

signed main() {
    rd(n); rep(i, 1, n) rd(a[i]);
    rep(i, 1, n) {
        int l = (i << 1), r = (i << 1 | 1);
        if(l <= n && r <= n) {
            if(a[i] == mi(a[i], a[l], a[r])) continue;
            else if(a[l] == mi(a[i], a[l], a[r])) swap(a[l], a[i]);
            else {
                int x = a[l], y = a[i]; if(x > y) swap(x, y); 
                int p1 = check(l, x), p2 = check(r, x);
                if(p1 < p2) a[i] = a[r], a[l] = x, a[r] = y;
                else a[i] = a[r], a[r] = x, a[l] = y;
            }
        } else if(l <= n) {
            if(a[i] == min(a[i], a[l])) continue;
            else if(a[l] == min(a[i], a[l])) swap(a[l], a[i]);
        }
    }
    rep(i, 1, n) printf("%d%c", a[i], i == n ? '\n' : ' ');
    return 0;
}
```
