这道题询问 $n$ 个点中离给出的点的距离第 $k$ 大的点的标号。   
想这类问题可以想到 K-D Tree 解决。  
但是题目要求第 $k$ 大的点的标号，考虑使用一个小根堆来维护前 $k$ 大点的信息。   
如果当前求出来的答案比小根堆堆顶的答案更优，那么就把旧的堆顶弹出并插入更优的答案，   
那么遍历完成后堆顶就是第 $k$ 大值。  
在计算过程中，因为需要求点的编号，所以需要在记录点和答案是需要同时记录点的编号信息。   
```cpp
const int N = 2e5 + 5;
int n, q, d[N], lc[N], rc[N];
ll ans = 2e18;
struct node {
    ll dis;
    int id;
};
bool operator < (node x, node y) {
    if(x.dis == y.dis) return x.id < y.id;
    return x.dis > y.dis;
}
priority_queue<node> pq;
struct Point {
    ll x, y;
    int id;
} s[N];
ll L[N], R[N], D[N], U[N];
ll sq(ll x) {
    return x * x;
}
ll dist(int x, int y) {
    return max(sq(s[x].x - L[y]), sq(s[x].x - R[y])) +
    max(sq(s[x].y - D[y]), sq(s[x].y - U[y]));
} 
bool cmp1(Point x, Point y) {
    return x.x < y.x;
}
bool cmp2(Point x, Point y) {
    return x.y < y.y;
}
void maintain(int x) {
    L[x] = R[x] = s[x].x;
    D[x] = U[x] = s[x].y;
    if(lc[x]) {
        chmin(L[x], L[lc[x]]);
        chmax(R[x], R[lc[x]]);
        chmin(D[x], D[lc[x]]);
        chmax(U[x], U[lc[x]]);
    }
    if(rc[x]) {
        chmin(L[x], L[rc[x]]);
        chmax(R[x], R[rc[x]]);
        chmin(D[x], D[rc[x]]);
        chmax(U[x], U[rc[x]]);
    }
}
int build(int l, int r) {
    if(l > r) return 0;
    if(l == r) {
        maintain(l);
        return l;
    }
    int mid = (l + r) >> 1;
    double avx = 0, avy = 0, vax = 0, vay = 0;
    FOR(i, l, r) {
        avx += s[i].x;
        avy += s[i].y;
    }
    avx /= (double)(r - l + 1);
    avy /= (double)(r - l + 1);
    FOR(i, l, r) {
        vax += (s[i].x - avx) * (s[i].x - avx);
        vay += (s[i].y - avy) * (s[i].y - avy);
    }
    if(vax >= vay) {
        d[mid] = 1;
        nth_element(s + l, s + mid, s + r + 1, cmp1);
    }
    else {
        d[mid] = 2;
        nth_element(s + l, s + mid, s + r + 1, cmp2);
    }
    lc[mid] = build(l, mid - 1);
    rc[mid] = build(mid + 1, r);
    maintain(mid);
    return mid;
}
void query(int l, int r) {
    if(l > r) return;
    int mid = (l + r) >> 1;
    ll res = sq(s[mid].x - s[n + 1].x) + sq(s[mid].y - s[n + 1].y);
    if(res > pq.top().dis) {
        pq.pop();
        pq.push({res, s[mid].id});
    }
    else if(res == pq.top().dis && s[mid].id < pq.top().id){
        pq.pop();
        pq.push({res, s[mid].id});
    }
    ll dl = dist(n + 1, lc[mid]);
    ll dr = dist(n + 1, rc[mid]);
    if(dl >= pq.top().dis && dr >= pq.top().dis) {
        if(dl > dr) {
            query(l, mid - 1);
            if(dr >= pq.top().dis) query(mid + 1, r);
        }
        else {
            query(mid + 1, r);
            if(dl >= pq.top().dis) query(l, mid - 1);
        }
    }
    else {
        if(dl >= pq.top().dis) query(l, mid - 1);
        if(dr >= pq.top().dis) query(mid + 1, r);
    }
}
void solve() {
    cin >> n;
    FOR(i, 1, n) {
        cin >> s[i].x >> s[i].y;
        s[i].id = i;
    }
    build(1, n);
    cin >> q;
    REP(i, q) {
        int k;
        cin >> s[n + 1].x >> s[n + 1].y >> k;
        while(!pq.empty()) pq.pop();
        REP(j, k) pq.push({0, INF});
        query(1, n);
        cout << pq.top().id << endl;
    }
}
```
