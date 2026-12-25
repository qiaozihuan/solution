### 思路
一个非常简单的思路：一开始将整棵树染上某种代表空的颜色，然后将所有路径按长度由长到短排序，从前往后考虑。

如果这条路径上只有一种颜色，那么它肯定被某条路径完全包含或者它经过的点上没有其他路径，合法，将它经过的点都染上代表它的颜色。反之则它与某条其他路径有交集但却不被完全包含，输出 No，结束程序。
### 实现
对树进行树剖，建出一颗支持区间赋值与区间查询颜色（如果不是同样的颜色就返回某个特殊值）的线段树，然后就是树剖板子。
### 代码
```cpp
#include <bits/stdc++.h>

using namespace std;
int n, f;
array<int, 100005> fa, depth, top, son, rev, tree_size;
vector<int> dfn(1);

struct path {
    int u, v, length;

    bool operator<(path b) const {
        return length > b.length;
    }

    path(int u, int v, int length) : u(u), v(v), length(length) {}
};

vector<path> paths;
array<vector<int>, 100005> e;

struct node {
    int assign_tag, color;

    node() : assign_tag(-2), color(-1) {}
};

array<node, 400005> seg;

inline void apply_assign(int p, int x) {
    seg[p].color = x;
    seg[p].assign_tag = x;
}

void push_down(int p) {
    if (seg[p].assign_tag != -2) {
        apply_assign(p * 2, seg[p].assign_tag);
        apply_assign(p * 2 + 1, seg[p].assign_tag);

        seg[p].assign_tag = -2;
    }
}

int query(int l, int r, int s, int t, int p) {
    if (l <= s && r >= t) {
        return seg[p].color;
    } else {
        int mid = (s + t) >> 1, left = -1, right = -1;
        push_down(p);

        if (l <= mid) {
            left = query(l, r, s, mid, p * 2);
        }

        if (r > mid) {
            right = query(l, r, mid + 1, t, p * 2 + 1);
        }

        if (l <= mid && r > mid) {
        	if (left == right) {
            	return left;
        	} else {
        		//cerr << "range: " << s << " " << t << "\n";
        		//cerr << left << " " << right << "\n";
            	return -2;
        	}
        } else {
        	if (l <= mid) {
        		return left;
        	} else {
        		return right;
        	}
        }
    }
}

void assign(int l, int r, int c, int s, int t, int p) {
    if (l <= s && r >= t) {
        apply_assign(p, c);
    } else {
        int mid = (s + t) >> 1;
        push_down(p);

        if (l <= mid) {
            assign(l, r, c, s, mid, p * 2);
        }

        if (r > mid) {
            assign(l, r, c, mid + 1, t, p * 2 + 1);
        }

        if (seg[p * 2].color == seg[p * 2 + 1].color) {
            seg[p].color = seg[p * 2].color;
        } else {
            seg[p].color = -2;
        }
    }
}

void init(int p) {
    top[p] = p;
    tree_size[p] = 1;

    for (auto i: e[p]) {
        if (i != fa[p]) {
            fa[i] = p;
            depth[i] = depth[p] + 1;
            init(i);

            tree_size[p] += tree_size[i];

            if (tree_size[i] > tree_size[son[p]]) {
                son[p] = i;
            }
        }
    }
}

void cut_tree(int p) {
    rev[p] = dfn.size();
    dfn.push_back(p);

    if (son[p]) {
        top[son[p]] = top[p];
        cut_tree(son[p]);
    }

    for (auto i: e[p]) {
        if (i != fa[p] && i != son[p]) {
            cut_tree(i);
        }
    }
}

int lca(int u, int v) {
    while (top[u] != top[v]) {
        if (depth[top[u]] < depth[top[v]]) {
            swap(u, v);
        }

        u = fa[top[u]];
    }

    return (depth[u] < depth[v] ? u : v);
}

void path_query(int u, int v) {
    int last_color = query(rev[u], rev[u], 1, n, 1), now_color;

    while (top[u] != top[v]) {
        if (depth[top[u]] < depth[top[v]]) {
            swap(u, v);
        }

        now_color = query(rev[top[u]], rev[u], 1, n, 1);
        if (now_color != last_color) {
            cout << "No";
            exit(0);
        }

        u = fa[top[u]];
    }

    if (depth[u] > depth[v]) {
        swap(u, v);
    }

    now_color = query(rev[u], rev[v], 1, n, 1);

    if (last_color != now_color || last_color == -2) {
        cout << "No";
        exit(0);
    }
}

void path_assign(int u, int v, int w) {
    while (top[u] != top[v]) {
        if (depth[top[u]] < depth[top[v]]) {
            swap(u, v);
        }

        assign(rev[top[u]], rev[u], w, 1, n, 1);
        u = fa[top[u]];
    }

    if (depth[u] > depth[v]) {
        swap(u, v);
    }

    assign(rev[u], rev[v], w, 1, n, 1);
}

int main() {
    ios_base::sync_with_stdio(false);
    cin.tie(nullptr);
    cin >> n >> f;
    for (int i = 1; i < n; ++i) {
        int u, v;
        cin >> u >> v;
        e[u].push_back(v);
        e[v].push_back(u);
    }

    init(1);
    cut_tree(1);

    for (int i = 1; i <= f; ++i) {
        int u, v, w;
        cin >> u >> v;

        w = depth[u] + depth[v] - 2 * depth[lca(u, v)];

        paths.emplace_back(u, v, w);
    }

    sort(paths.begin(), paths.end());

    int cnt = 1;
    for (auto [u, v, w]: paths) {
        path_query(u, v);
        path_assign(u, v, cnt);
        cnt++;
    }

    cout << "Yes";
    return 0;
}
```
