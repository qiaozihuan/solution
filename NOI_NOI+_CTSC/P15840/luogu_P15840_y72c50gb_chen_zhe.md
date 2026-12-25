先考虑一个大正方形中套着一个小正方形的情况。大正方形内部的材料已经全部被切下，小正方形只会把这块材料继续分开，不会增加落料总面积。因此，我们需要求出各个封闭区域的并集。可以先求出每个连通块的外轮廓，再只累加没有被其他外轮廓包含的那些轮廓的面积。

为了找到这些区域的边界，先把线段变成平面图：枚举每对线段的交点，将每条线段上的端点和交点沿线段排序，然后在相邻点之间连边。这样，图中的边就只会在顶点处相交。接下来暂时单独看一个连通块。如果能沿着它的外轮廓走一圈，就可以直接计算整个连通块围住的面积，无须分别处理内部的每一小块。

沿轮廓行走的关键是每次到达顶点后如何选择下一条边。把每条无向边拆成两个方向，并将每个顶点的出边按极角逆时针排序。沿 $u\to v$ 到达 $v$ 后，先找到反向边 $v\to u$，再选择它在排序中的前一条边，也就是从反向边开始顺时针转动时遇到的第一条出边。这样选边，行走方向的左侧始终是同一个面。每条有向边的后继和前驱都唯一，因此所有有向边会被分成若干次闭合遍历；从尚未访问的有向边出发，就能依次找出这些遍历。

设一次遍历经过的顶点依次为 $P_0,P_1,\ldots,P_{k-1}$，并令 $P_k=P_0$，它的有向面积为 $S=\frac12\sum_{i=0}^{k-1}(x_i y_{i+1}-y_i x_{i+1})$。由于面始终位于左侧，绕单个连通块的内部面行走时，有向面积为正；绕这个连通块的外轮廓行走时，有向面积为负。因此，只保留 $S<0$ 的遍历，$-S$ 就是该连通块围住的总面积。这里的遍历可以重复经过顶点和边。例如，一条悬空边会被正反各走一次，两次叉积贡献恰好抵消，不会影响面积；完全没有环的连通块则只会得到零面积。

现在还需要去掉嵌套造成的重复计算。不同连通块之间没有交点，所以一个连通块不可能穿过另一个连通块的边界：它要么完全位于对方围住的区域内，要么完全位于区域外。于是，对每个外轮廓取一个顶点，用射线法判断这个点是否在其他外轮廓内部即可。具体来说，从查询点向右作水平射线，统计它与轮廓边相交的次数，奇数表示在内部，偶数表示在外部。查询点属于另一个连通块，不会落在被查询的边界上；轮廓中的往返边会贡献偶数次交点，也不影响判断。最后只累加没有被其他轮廓包含的面积。这些最外层区域互不重叠，又覆盖了所有被切下的部分，因此不会漏算，也不会重复计算。

实现时还要处理几何表示。原坐标都是整数，交点可以写成 $(X/D,Y/D)$；将 $D$ 统一为正，并用 $\gcd(|X|,|Y|,D)$ 约分后，就能用整数三元组 $(X,Y,D)$ 给同一个点统一编号。题目并没有排除两条线段共线重叠，遇到这种情况时，将重叠部分的端点加入分割点，建图时再去掉重复边。极角使用原线段的整数方向计算，避免两个交点距离过近时，坐标相减的误差影响方向。面积使用 `long double` 累计，最后统一保留两位小数。

每对线段只会产生 $O(1)$ 个分割点，因此平面图的顶点数、边数均为 $O(n^2)$。求交、统一编号、排序和建图共需要 $O(n^2\log n)$ 时间，遍历所有有向边需要 $O(n^2)$ 时间。连通块至多有 $n$ 个，所以外轮廓也至多有 $n$ 个。所有外轮廓的总长度为 $O(n^2)$，对每个轮廓的代表点检查其他全部轮廓，总时间为 $O(n^3)$。因此，总时间复杂度为 $O(n^3)$，空间复杂度为 $O(n^2)$，可以满足 $n\le300$ 的限制。

```cpp
#include <bits/stdc++.h>
using namespace std;

using ll = long long;
using ld = long double;

struct IPoint {
    ll x, y;
    IPoint operator-(const IPoint &b) const {
        return {x - b.x, y - b.y};
    }
};

ll cross(IPoint a, IPoint b) {
    return a.x * b.y - a.y * b.x;
}

struct Point {
    ld x, y;
};

struct Segment {
    IPoint a, b;
    vector<int> p;
};

struct Edge {
    int from, to, next;
    ld angle;
};

struct Boundary {
    vector<int> p;
    ld area;
};

vector<Point> pt;
map<array<ll, 3>, int> id;

// 用约分后的 (X, Y, D) 精确表示交点 (X / D, Y / D)。
int getId(ll x, ll y, ll d = 1) {
    if (d < 0) {
        x = -x;
        y = -y;
        d = -d;
    }
    ll g = gcd(gcd(abs(x), abs(y)), d);
    array<ll, 3> key = {x / g, y / g, d / g};
    auto it = id.find(key);
    if (it != id.end()) return it->second;
    int k = (int)pt.size();
    id[key] = k;
    pt.push_back({(ld)x / d, (ld)y / d});
    return k;
}

bool onSegment(IPoint p, const Segment &s) {
    return cross(p - s.a, s.b - s.a) == 0
        && min(s.a.x, s.b.x) <= p.x && p.x <= max(s.a.x, s.b.x)
        && min(s.a.y, s.b.y) <= p.y && p.y <= max(s.a.y, s.b.y);
}

// 不同连通块不相交，因此查询点不会落在被查询的边界上。
bool inside(Point q, const vector<int> &poly) {
    bool res = false;
    int m = (int)poly.size();
    for (int i = 0; i < m; ++i) {
        Point a = pt[poly[i]], b = pt[poly[(i + 1) % m]];
        // 一端严格高于射线、另一端不高于，避免重复计算顶点。
        if ((a.y > q.y) != (b.y > q.y)) {
            ld x = a.x + (b.x - a.x) * (q.y - a.y) / (b.y - a.y);
            if (x > q.x) res = !res;
        }
    }
    return res;
}

ld solve(const vector<array<ll, 4>> &input) {
    pt.clear();
    id.clear();
    int n = (int)input.size();
    vector<Segment> seg;
    for (int i = 0; i < n; ++i) {
        Segment s;
        s.a = {input[i][0], input[i][1]};
        s.b = {input[i][2], input[i][3]};
        if (s.a.x == s.b.x && s.a.y == s.b.y) continue;
        s.p.push_back(getId(s.a.x, s.a.y));
        s.p.push_back(getId(s.b.x, s.b.y));
        seg.push_back(s);
    }
    n = (int)seg.size();

    for (int i = 0; i < n; ++i) {
        for (int j = i + 1; j < n; ++j) {
            IPoint a = seg[i].a, b = seg[j].a;
            IPoint u = seg[i].b - a, v = seg[j].b - b;
            ll d = cross(u, v);
            if (d == 0) {
                if (cross(b - a, u) != 0) continue;
                // 共线重叠时，在双方的端点处分割，之后统一去重边。
                for (IPoint p : {seg[i].a, seg[i].b, seg[j].a, seg[j].b}) {
                    if (onSegment(p, seg[i]) && onSegment(p, seg[j])) {
                        int k = getId(p.x, p.y);
                        seg[i].p.push_back(k);
                        seg[j].p.push_back(k);
                    }
                }
                continue;
            }
            // 交点为 a + u * (t / d)，在另一条线段上的参数为 w / d。
            ll t = cross(b - a, v), w = cross(b - a, u);
            if (d < 0) {
                d = -d;
                t = -t;
                w = -w;
            }
            if (t < 0 || t > d || w < 0 || w > d) continue;
            int k = getId(a.x * d + u.x * t, a.y * d + u.y * t, d);
            seg[i].p.push_back(k);
            seg[j].p.push_back(k);
        }
    }

    vector<Edge> edge;
    vector<vector<int>> adj(pt.size());
    set<pair<int, int>> added;
    for (auto &s : seg) {
        IPoint dir = s.b - s.a;
        sort(s.p.begin(), s.p.end(), [&](int a, int b) {
            if (dir.x != 0) return pt[a].x < pt[b].x;
            return pt[a].y < pt[b].y;
        });
        s.p.erase(unique(s.p.begin(), s.p.end()), s.p.end());
        if (dir.x < 0 || (dir.x == 0 && dir.y < 0)) {
            dir.x = -dir.x;
            dir.y = -dir.y;
        }
        // 直接使用原线段的整数方向，避免相邻交点过近影响角度。
        ld angle = atan2l((ld)dir.y, (ld)dir.x);
        ld revAngle = atan2l((ld)-dir.y, (ld)-dir.x);
        for (int i = 1; i < (int)s.p.size(); ++i) {
            int a = s.p[i - 1], b = s.p[i];
            if (!added.insert({min(a, b), max(a, b)}).second) continue;
            int k = (int)edge.size();
            edge.push_back({a, b, -1, angle});
            edge.push_back({b, a, -1, revAngle});
            adj[a].push_back(k);
            adj[b].push_back(k ^ 1);
        }
    }

    for (auto &v : adj) {
        sort(v.begin(), v.end(), [&](int a, int b) {
            return edge[a].angle < edge[b].angle;
        });
        int m = (int)v.size();
        for (int i = 0; i < m; ++i) {
            // 到达顶点后，选择反向边在逆时针排序中的前一条边。
            edge[v[i] ^ 1].next = v[(i + m - 1) % m];
        }
    }

    vector<char> used(edge.size(), false);
    vector<Boundary> outer;
    for (int i = 0; i < (int)edge.size(); ++i) {
        if (used[i]) continue;
        vector<int> poly;
        ld sum = 0;
        Point o = pt[edge[i].from];
        int e = i;
        do {
            used[e] = true;
            poly.push_back(edge[e].from);
            Point a = pt[edge[e].from], b = pt[edge[e].to];
            // 平移原点不改变面积，可以减小叉积计算的数值误差。
            sum += (a.x - o.x) * (b.y - o.y)
                 - (a.y - o.y) * (b.x - o.x);
            e = edge[e].next;
        } while (e != i);
        // 左侧始终是当前面，外轮廓按顺时针方向遍历。
        if (sum < -1e-12L) outer.push_back({move(poly), -sum / 2});
    }

    ld ans = 0;
    for (int i = 0; i < (int)outer.size(); ++i) {
        // 原端点先编号，外轮廓必经过原端点，取最小编号作为代表。
        int k = *min_element(outer[i].p.begin(), outer[i].p.end());
        Point q = pt[k];
        bool covered = false;
        for (int j = 0; j < (int)outer.size(); ++j) {
            if (i != j && inside(q, outer[j].p)) {
                covered = true;
                break;
            }
        }
        if (!covered) ans += outer[i].area;
    }
    return ans;
}

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int n;
    cin >> n;
    vector<array<ll, 4>> input(n);
    for (auto &s : input) cin >> s[0] >> s[1] >> s[2] >> s[3];
    cout << fixed << setprecision(2) << solve(input) << '\n';
    return 0;
}
```
