梗概：一个蒟蒻不知道怎么想出来的一个愚蠢的算法，只用了 fhq treap 和简化版（我干的）的珂朵莉树

---

对于这个题，我们通过~~查看标签~~分析题目，可以大致猜到是要用平衡树解决问题，所以我们可以朝那个方向去思考这个问题。

首先，对于编号的修改，我们不难想到可以用 unordered_map 或 map 进行映射，将每次修改后的编号映射给最原始的编号，这样就方便我们后续的操作。

然后，我们注意到编号的总数量很大，数据范围是 $1 \le n \le 10^8$，如果直接按一般写法一个节点存一个点的信息绝对 MLE，但是我们又注意到操作数不多，最多只有 $10^5$，似乎整好是个用来建树的好数字，所以我们平衡树上的每个节点存的是一个区间的信息，每次对单个节点操作需要对节点进行分裂，这个后续再说。

还有一个问题，就是对于一个 treap（我只会 fhq treap），必须有一个 $key$ 值（好像大部分人喜欢叫 $val$，但是我就是爱叫他 $key$）使左儿子的 $key$ 小于父节点的 $key$ 小于右儿子的 $key$，这个在这道题里面稍微有些麻烦。但是如果我们先按开 $n$ 个点的方式思考，就简单很多。

我想到了这个思路：把一开始的第 $i$ 个点的 $key$ 赋值为 $i$，然后如果加到序列的前或后，就改成比序列最左侧的节点的 $key$ 值小的一个数，反之亦然。然后换成区间的思路，初始的平衡树只有一个节点，表示的是区间 $1 \to n$，然后对于每次需要查询或修改的序号 $x$ 我们先找到 $x$ 所在的区间所对应的节点 $u$，然后将区间分裂成最多 $3$ 段新的区间：中间区间的范围必定是 $x \to x$，$key$ 值又操作种类和当前序列的最左右节点 $key$ 值决定；$x$ 左边和右边区间的 $key$ 值为了满足平衡树的性质，可以选取原先树上比 $u$ 的 $key$ 值小的最大的 $key$ 值到比 $u$ 的 $key$ 值大的最小的 $key$ 值之间的两个数，当然要左边比右边小。为了方便我直接 $4$ 等分了来（所以为了防止掉精度我开了 `long double`）。

然后这个地方我们又遇到一个小问题，就是区间分裂和赋值，这个操作完美的体现了珂朵莉的优势，啊，不是，珂朵莉树的优势，珂朵莉树里面存的就是平衡树里面所有的区间（当然，为了方便，还是加了 $-INF$ 和 $INF$ 作为边界）。而且为了让平衡树和珂朵莉树同步修改，不得不省略了珂朵莉树的 `split` 操作，需要在修改平衡树的时候同步往珂朵莉树里面加区间。

顺便提一句，对于最后一个操作就普通的根据排名找值找到那个区间然后计算一下这个答案在区间内的位置就好了。

ps. 由于我平衡树学的不是很好，所以写的代码**比较**长，请谅解

```cpp
#include<bits/stdc++.h>
#include<ext/rope>
using namespace std;
using namespace __gnu_cxx;
typedef long long lol;
typedef long double dod;
typedef pair<int, int> pii;
typedef unsigned int uin;

struct element 
{
    int l, r; dod key;
    element (int l, int r = 0, dod key = 0) : l(l), r(r), key(key) {}
    bool operator < (const element &x) const { return l < x.l;}
};
typedef set<element>::iterator SIT;
set<element> sec;
// 珂朵莉树：找到对应某坐标所在的区间
SIT query (int x) 
{
    SIT it = sec.lower_bound (element (x));
    if (it != sec.end () && it -> l == x) return it;
    it -- ;
    return it;
}

const int N = 5e5 + 5;
const dod MAXN = 1e12, MINN = -1e12;
struct node 
{
    int l, r, ll, rr, len, sz, rnd_val;
    dod key;
} tr[N];
int root, idx;
mt19937 rnd(time(0));
int new_node (int l, int r, dod x) { tr[ ++ idx ] = {0, 0, l, r, r - l + 1, r - l + 1, rand(), x}; return idx; }
void push_up (int u) { tr[u].sz = tr[tr[u].l].sz + tr[tr[u].r].sz + tr[u].len; }

// 平衡树：按 key 只值分裂
void split (int u, dod x, int &lft, int &rht) 
{
    if (!u) lft = rht = 0;
    else if (tr[u].key < x) 
    {
        lft = u;
        split (tr[u].r, x, tr[u].r, rht);
        push_up (u);
    }
    else 
    {
        rht = u;
        split (tr[u].l, x, lft, tr[u].l);
        push_up (u);
    }
}

// 分裂出改树的最左边（key 值最小）的节点
void split_lft (int u, int &lft, int &rht) 
{
	if (!u) lft = rht = 0;
	if (tr[u].l) 
	{
		rht = u;
		split_lft (tr[u].l, lft, tr[u].l);
		push_up (u);
	}
	else
	{
		lft = u;
		rht = tr[u].r;
		tr[u].r = 0;
		push_up (u);
	}
}

// 平衡树：合并操作
int merge (int lft, int rht) 
{
    if (!lft || !rht) return lft | rht;
    if (tr[lft].rnd_val <= tr[rht].rnd_val) 
    {
        tr[lft].r = merge (tr[lft].r, rht);
        push_up (lft);
        return lft;
    }
    else 
    {
        tr[rht].l = merge (lft, tr[rht].l);
        push_up (rht);
        return rht;
    }
}

// 平衡树：按值找排名（操作 1）
int rank_of (int x) 
{
    SIT it = query (x);
    int lft = 0, rht = 0;
    split (root, it -> key, lft, rht);
    int t = tr[lft].sz + x - it -> l + 1;
    root = merge (lft, rht);

    return t;
}

// 平衡树：按排名找对应的节点
int key_of (int u, int k) 
{
    while (k) 
    {
        if (k <= tr[tr[u].l].sz) 
            u = tr[u].l;
        else if (k <= tr[tr[u].l].sz + tr[u].len) 
            break;
        else 
            k -= tr[tr[u].l].sz + tr[u].len, 
            u = tr[u].r;
    }
    return u;
}

// pull 是对节点进行排名的修改
// inv = true 表示移到最前面
// inv = false 表示移到最后面
int pull (int x, bool inv) 
{
    SIT it = query (x);
    int lft = 0, rht = 0, mid = 0;
    split (root, it -> key, lft, rht);
    int ret = tr[lft].sz + x - it -> l + 1;
    split_lft (rht, mid, rht);

    int l = it -> l, r = it -> r; dod val = it -> key;
    dod lval = MINN, rval = MAXN;
    sec.erase (it);
    if (tr[lft].sz) lval = tr[key_of (lft, tr[lft].sz)].key;
    if (tr[rht].sz) rval = tr[key_of (rht, 1)].key;
    lval = (lval + val) / 2, rval = (rval + val) / 2;
    
    if (l != x) 
        lft = merge (lft, new_node (l, x - 1, lval)), 
        sec.insert (element (l, x - 1, lval));
    if (r != x) 
        rht = merge (new_node (x + 1, r, rval), rht), 
        sec.insert (element (x + 1, r, rval));
    // 注意要在这个地方先合并一下，否则后面不好处理
    root = merge (lft, rht);
    
    if (inv) 
        val = tr[key_of (root, 1)].key - 100;
    else 
        val = tr[key_of (root, tr[root].sz)].key + 100;
    mid = new_node (x, x, val);
    sec.insert (element (x, x, val));

    if (inv) root = merge (mid, root);
    else root = merge (root, mid);

    return ret;
}

int n, T;
unordered_map<int, int> id, rev_id;

int main () {
    freopen ("in.txt", "r", stdin);
    freopen ("out.txt", "w", stdout);

    scanf ("%d%d", &n, &T);
    root = new_node (1, n, 0);
    sec.insert (element (0, 0, MINN));
    sec.insert (element (1, n, 0));
    sec.insert (element (n + 1, n + 1, MAXN));

    int lst = 0;
    while (T -- ) 
    {
        int opt, x;
        scanf ("%d%d", &opt, &x), x -= lst;
        // 这个地方在映射编号的时候要注意存不存在
        if (opt == 1) 
        {
            int y; scanf ("%d", &y), y -= lst;
            if (rev_id.find (x) != rev_id.end ()) 
            {
                int t = x;
                x = rev_id[x];
                rev_id.erase (t);
            }
            id[x] = y; rev_id[y] = x;
            lst = rank_of (x);
        }
        else if (opt == 2) 
        {
            if (rev_id.find (x) != rev_id.end()) x = rev_id[x];
            lst = pull (x, true);
        }
        else if (opt == 3) 
        {
            if (rev_id.find (x) != rev_id.end()) x = rev_id[x];
            lst = pull (x, false);
        }
        else 
        {
            int u = key_of (root, x), lft = 0, rht = 0;
            split (root, tr[u].key, lft, rht);
            lst = tr[u].ll + x - tr[lft].sz - 1;
            if (id.find (lst) != id.end()) lst = id [lst];
            root = merge (lft, rht);
        }
        printf ("%d\n", lst);
    }

    return 0;
}
```
