首先 $p_i$ 的具体值并不重要，因此直接做离散化，把 $k$ 降到与 $n$ 同阶，下文的 $k$ 是离散化后的 $k$。

考虑一个简单的贪心策略：从小到大扫描时间 $t$，然后这个时间**能空就尽量空着**。具体地，我们每扫描到某个 $r_i$ 时，就必须把这个人加入到健身房（否则不合法）；同时，对于其他那些已经被扫到 $l$ 但还没到 $r$ 的人，如果 $p$ 不同，则也要加入健身房（反正这个时间不是空的，那就能来全来）。具体地，我们扫描所有关键时间点（即 $l_i$、$r_i$），然后使用 $k$ 个 `set` 维护每种 $p$ 的**候选人**（即满足 $l < t$ 的人）。每次遇到一个 $r_i$ 且这个人还没健身时，对应的时间点 $t$ 必然非空（无法贡献），于是去每个 `set` 里面把 $r_i$ 最小的找出来即可，时间复杂度为 $\mathcal{O}(n \log n)$。

但这样显然是错的，因为如果两个人的 $r$ 和 $p$ 一致，则上述做法会出现冲突。不过解决方法也很简单，直接把 $l$ 靠左的那位（记为 $x$，对方记为 $y$）的 $r$ 减 $1$ 即可。这样做的原因是 $x$ 的时间区间一定包含 $y$，因此如果最优解实际山 $x$ 的时间是 $r$，那么把 $x$ 和 $y$ 做一次 swap 一定也是最优解。具体地，我们开 $k$ 个桶，对于 $p$ 一样的人按照 $r$ 为第一关键字，$l$ 为第二关键字排序，然后顺序扫一遍即可。注意如果某个人的 $r$ 在不断减小的过程中出现 $l > r$ 的情况，可以直接输出 `NIE`。

总时间复杂度为 $\mathcal{O}(n \log n)$。

:::info[Code]{open}

提交记录（QOJ）：<https://qoj.ac/submission/2373166>。

```cpp
#include<bits/stdc++.h>
// #define int long long
#define fo(i, l, r) for(decltype((l) + (r)) i = (l); i <= (r); ++i)
#define fd(i, l, r) for(decltype((l) + (r)) i = (l); i >= (r); --i)
#define fu(i, l, r) for(decltype((l) + (r)) i = (l); i <  (r); ++i)
#define y1 zhang_kevin
#define pii pair<int, int>
#define fi first
#define se second
#define vec vector
#define pb push_back
#define eb emplace_back
#define all(v) v.begin(), v.end()
#define ll long long
#define ull unsigned long long
#define flush() (fwrite(obuf, 1, p3 - obuf, stdout), p3 = obuf)
using namespace std;
bool ST;
char ibuf[1 << 20], *p1 = ibuf, *p2 = ibuf, obuf[1 << 20], *p3 = obuf;
inline char gc(){
    if(p1 == p2){
        p1 = ibuf, p2 = ibuf + fread(ibuf, 1, 1 << 20, stdin);
        if(p1 == p2) return EOF;
        return *p1++;
    }
    return *p1++;
}
inline char pc(char ch){
    if(p3 == obuf + (1 << 20)) flush();
    *p3 = ch;
    return *p3++;
}
template<typename type>
inline int rd(type &x){
    x = 0; bool f = 0; char ch = gc();
    while(!isdigit(ch)) f |= ch == '-', ch = gc();
    while(isdigit(ch)) x = (x << 1) + (x << 3) + (ch ^ 48), ch = gc();
    return f ? x = -x : 0;
}
template<typename type, typename ...T>
inline void rd(type &x, T &...y){rd(x), rd(y...);}
inline void gs(string &s){
    s.clear(); char c = gc();
    while(c == ' ' || c == '\n' || c == '\t' || c == '\r') c = gc();
    while(c != ' ' && c != '\n' && c != '\t' && c != '\r' && c != EOF) s += c, c = gc();
    return;
}
class Flush{public: ~Flush(){flush();}}___;
template<typename type>
inline void wr(type x){
    if(x < 0) pc('-'), x = -x;
    if(x > 9) wr(x / 10);
    pc(x % 10 + '0');
    return;
}
inline void wrs(const string& s){for(auto ch : s) pc(ch);}
namespace Solution{
    int n, k, b[1000005], V, b2[1000005], T, L[1000005], R[1000005], ans[1000005];
    struct Node{int l, r, p, id;} a[1000005];
    vec<int> box[1000005];
    struct Time{int t, lsh, type, id;};
    inline bool cmp(Time x, Time y){
        if(x.t != y.t) return x.t < y.t;
        return x.type < y.type;
    }
    inline bool cmp1(int x, int y){
        if(a[x].r != a[y].r) return a[x].r > a[y].r;
        return a[x].l > a[y].l;
    }
    struct cmp2{bool operator()(Node a, Node b){return a.r < b.r;}};
    set<Node, cmp2> ready[1000005];
    inline void Solve(){
        rd(n, k); fo(i, 1, n) rd(a[i].l, a[i].r, a[i].p), a[i].id = i, b[++V] = a[i].p;
        sort(b + 1, b + 1 + V); V = unique(b + 1, b + 1 + V) - b - 1;
        fo(i, 1, n) a[i].p = upper_bound(b + 1, b + 1 + V, a[i].p) - b - 1;
        fo(i, 1, n) box[a[i].p].pb(i); fo(col, 1, V) sort(all(box[col]), cmp1);
        fo(col, 1, V){
            auto &v = box[col];
            fu(i, 1, v.size()) a[v[i]].r = min(a[v[i]].r, a[v[i - 1]].r - 1);
        }
        // fo(i, 1, n) cerr << a[i].l << ' ' << a[i].r << ' ' << a[i].p << '\n';
        fo(i, 1, n){
            if(a[i].l > a[i].r){
                wrs("NIE"), pc('\n');
                return;
            }
        }
        fo(i, 1, n) b2[++T] = a[i].l, b2[++T] = a[i].r;
        sort(b2 + 1, b2 + 1 + T), T = unique(b2 + 1, b2 + 1 + T) - b2 - 1;
        fo(i, 1, n) L[i] = upper_bound(b2 + 1, b2 + 1 + T, a[i].l) - b2 - 1;
        fo(i, 1, n) R[i] = upper_bound(b2 + 1, b2 + 1 + T, a[i].r) - b2 - 1;
        vec<Time> v; fo(i, 1, n) v.pb({a[i].l, L[i], 1, i}), v.pb({a[i].r, R[i], 2, i});
        sort(all(v), cmp); int idx = 0; set<int> vis;
        fo(t, 1, T){
            bool flag = false; int realt = -1;
            while(idx < v.size() && v[idx].lsh <= t){
                realt = v[idx].t;
                if(v[idx].type == 1){
                    ready[a[v[idx].id].p].insert(a[v[idx].id]);
                    vis.insert(a[v[idx].id].p);
                }else{
                    if(!ans[v[idx].id]){
                        flag = true;
                    }
                }
                idx++;
            }
            if(flag){
                vec<int> v; for(auto col : vis) v.pb(col);
                for(auto col : v){
                    auto ban = ready[col].begin();
                    assert(ans[(*ban).id] == 0);
                    ans[(*ban).id] = realt;
                    ready[col].erase(ban);
                    if(ready[col].empty()){
                        vis.erase(col);
                    }
                }
            }
        }
        set<int> s; fo(i, 1, n) s.insert(ans[i]); wr(s.size()), pc('\n');
        fo(i, 1, n) wr(ans[i]), pc('\n');
        return;
    }
}
bool ED;
signed main(){
    clock_t START = clock();
    // freopen("input.in", "r", stdin), freopen("output.out", "w", stdout);
    Solution::Solve();
    cerr << (double)(clock() - START) / CLOCKS_PER_SEC << " s" << '\n';
    cerr << 1.0 * abs(&ED - &ST) / 1024 / 1024 << " MB" << '\n';
    return 0;
}
```

:::
