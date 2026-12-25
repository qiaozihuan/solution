**所以这道题为什么要删除线段。**

观察题目，我们不难发现对于一个时间点，每个机器人有且仅有一个对应位置，所以最后会画出一些折线，折点为时间修改处。因此我们套用李超线段树的模版那道题，直接上一些线段，就可以不用删除，进而转换为坐标系为时间轴和距离的一道李超线段树模版题。

code：
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define ls tr[p].lc
#define rs tr[p].rc
const int maxn = 1e5 + 10; int maxt;
int n, m, tot = 0, lastans = 0;
int k[maxn << 1], b[maxn << 1];
struct Node {
    int lc, rc, nd;
}tr[maxn<<5]; int cnt = 0, rt = 0;

int cal(int x, int id) {return abs(k[id] * x + b[id]);}

void update(int &p, int l, int r, int x) {
    if(!p) p = ++ cnt;
    int mid = (l + r) >> 1;
    int &v = tr[p].nd;
    if(cal(mid, x) > cal(mid, v)) swap(v, x);
    if(cal(l, x) > cal(l, v)) update(ls, l, mid, x);
    if(cal(r, x) > cal(r, v)) update(rs, mid + 1, r, x);
}

void insert(int &p, int l, int r, int ql, int qr, int x) {
    if(!p) p = ++ cnt;
    if(ql <= l && r <= qr) {update(p, l, r, x); return;}
    int mid = (l + r) >> 1;
    if(ql <= mid) insert(ls, l, mid, ql, qr, x);
    if(mid < qr) insert(rs, mid + 1, r, ql, qr, x);
}

int query(int p, int l, int r, int x) {
    if(!p || x < l || r < x) return 0;
    int mid = (l + r) >> 1;
    int now = cal(x, tr[p].nd);
    if(l == r) return now;
    return max({now, query(ls, l, mid, x), query(rs, mid + 1, r, x)});
}

vector<pair<int, int>>tim[maxn];
vector<int>q;
int a[maxn];
signed main() {
    ios :: sync_with_stdio(false); cin.tie(NULL); cout.tie(NULL);
    cin >> n >> m;
    for(int i = 1; i <= n; ++ i) cin >> a[i], tim[i].push_back({0, 0});
    int t, l, r;
    string s;
    for(int i = 1; i <= m; ++ i) {
        cin >> t >> s; maxt = max(maxt, t);
        if(s[0] == 'c') cin >> l >> r, tim[l].push_back({t, r});
        else q.push_back(t);
    }
    for(int i = 1; i <= n; ++ i) {
        tim[i].push_back({maxt + 1, 0});
        for(int j = 0; j < tim[i].size() - 1; ++ j) {
            if(tim[i][j].first == tim[i][j + 1].first) continue;
            //cerr << i << " " << tim[i][j].first << " " << a[i] << "\n";
            k[++ tot] = tim[i][j].second; b[tot] = a[i] - tim[i][j].first * k[tot]; a[i] += (tim[i][j + 1].first - tim[i][j].first) * k[tot];
            insert(rt, 0, maxt, tim[i][j].first, tim[i][j + 1].first - 1, tot);            
        }   
    }
    for(auto i : q) cout << query(rt, 0, maxt + 1, i) << "\n";
}
```
