首先注意到尽可能将同样的值放在同一个集合里是不劣的（只有一种值的情况除外，这个可以特判），所以实际上我们只关心不同的值。

然后你会发现一种看起来很优的方案是最大值放到一个集合，剩下的放到另一个集合，这样的答案至少为 $\max+1$。尝试一下调整法，假设 $f(A)=t_1\leq f(B)=t_2$，并且 $B$ 中有超过一种值，那么 $B$ 中肯定存在大于等于 $2\times t_2$ 的值，把这个值单独拎出来放到一个集合的方案答案至少为 $2\times t_2+1>t_1+t_2$。所以 $B$ 集合只可能有一种值，即我们只需要考虑将一种值放到一个集合中，其他值放到另外一个集合中的方案。

但是仅此而已的话要枚举的情况还是有点多，而且在修改值的情况下维护所有的 $\gcd(S-\{x\})$ 看起来不太可行。这时候又有一个人类智慧观察，你考虑存在三个值的情况，$x<y<z$，会发现让 $x$ 单独一个集合一定劣，因为此时剩下所有值的 $\gcd\leq \gcd(y,z)\leq z-y$，而 $x+z-y<z$，一定不如让 $z$ 单独一个集合的方案。因此只需要考虑最大值单独一个集合的方案和次大值单独一个集合的方案。

具体来说先离散化，然后用线段树维护一段下标区间的 $\gcd$ 和 $cnt$。这个删除和增加都是简单的（可以证明单次操作复杂度 $\log V+\log n$ 而不是乘），每次要求答案的时候用线段树二分取出前 $m-2$ 个值的 $\gcd$，最大值和次大值即可。

```cpp
#include <bits/stdc++.h>

int n, q, a[200005], b[300005], c[300005], c_cnt = 0;

struct query {
    int x, y;
}qry[100005];

struct segment_tree_node {
    int size, gcd; 
}nd[1200005];

int gcd(int x, int y) {
    if (x < y) {
        return gcd(y, x);
    }
    if (y == 0) {
        return x;
    }
    return gcd(y, x % y);
}

inline void push_up(int x) {
    nd[x].gcd = gcd(nd[x * 2].gcd, nd[x * 2 + 1].gcd);
    nd[x].size = nd[x * 2].size + nd[x * 2 + 1].size;
    return ;
}

void update(int x, int l, int r, int rank, int d) {
    if (l == r) {
        nd[x].size += d;
        if (nd[x].size == 0) {
            nd[x].gcd = 0;
        } else {
            nd[x].gcd = c[rank];
        }
        return ;
    }
    int mid = l + r >> 1;
    if (rank <= mid) {
        update(x * 2, l, mid, rank, d);
    } else {
        update(x * 2 + 1, mid + 1, r, rank, d);
    }
    push_up(x);
    return ;
}

int get_rank_k_value(int x, int l, int r, int rest_rank) {
    if (l == r) {
        return c[l];
    }
    int mid = l + r >> 1;
    if (rest_rank <= nd[x * 2].size) {
        return get_rank_k_value(x * 2, l, mid, rest_rank);
    } else {
        return get_rank_k_value(x * 2 + 1, mid + 1, r, rest_rank - nd[x * 2].size);
    }
}

int get_first_k_value_gcd(int x, int l, int r, int rest_rank) {
    if (l == r) {
        return c[l];
    }
    int mid = l + r >> 1;
    if (rest_rank <= nd[x * 2].size) {
        return get_first_k_value_gcd(x * 2, l, mid, rest_rank);
    } else {
        return gcd(nd[x * 2].gcd, get_first_k_value_gcd(x * 2 + 1, mid + 1, r, rest_rank - nd[x * 2].size));
    }
}

int calculate() {
    if (nd[1].size == 1) {
        return nd[1].gcd * 2;
    }
    int tot = nd[1].size, rest_gcd = tot > 2 ? get_first_k_value_gcd(1, 1, c_cnt, tot - 2) : 0;
    int max = get_rank_k_value(1, 1, c_cnt, tot), submax = get_rank_k_value(1, 1, c_cnt, tot - 1);
    return std::max(gcd(max, rest_gcd) + submax, gcd(submax, rest_gcd) + max);
}

std::map <int, int> val_cnt;

inline int get_rank(int val) {
    int l = 1, r = c_cnt;
    while (l < r) {
        int mid = l + r >> 1;
        if (c[mid] >= val) {
            r = mid;
        } else {
            l = mid + 1;
        }
    }
    assert(c[l] == val);
    return l;
}

int main() {
    scanf("%d", &n);
    for (int i = 1; i <= n; ++i) {
        scanf("%d", &a[i]);
        b[i] = a[i];
    }
    scanf("%d", &q);
    for (int i = 1; i <= q; ++i) {
        scanf("%d%d", &qry[i].x, &qry[i].y);
        b[n + i] = qry[i].y;
    }
    std::sort(b + 1, b + n + q + 1);
    for (int i = 1; i <= n + q; ++i) {
        if (b[i] ^ b[i - 1]) {
            c[++c_cnt] = b[i];
        }
    }
    for (int i = 1; i <= n; ++i) {
        ++val_cnt[a[i]];
        if (val_cnt[a[i]] == 1) {
            int rank = get_rank(a[i]);
            update(1, 1, c_cnt, rank, 1);
        }
    }
    printf("%d\n", calculate());
    for (int i = 1; i <= q; ++i) {
        --val_cnt[a[qry[i].x]];
        if (val_cnt[a[qry[i].x]] == 0) {
            int rank = get_rank(a[qry[i].x]);
            update(1, 1, c_cnt, rank, -1);
        }
        ++val_cnt[qry[i].y];
        if (val_cnt[qry[i].y] == 1) {
            int rank = get_rank(qry[i].y);
            update(1, 1, c_cnt, rank, 1);
        }
        a[qry[i].x] = qry[i].y;
        printf("%d\n", calculate());
    }
    return 0;
}
```
