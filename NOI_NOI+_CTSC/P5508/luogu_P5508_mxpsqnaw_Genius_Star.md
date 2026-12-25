宝宝码量题。

### 思路：

对于第一类边是区间 $[l_1, r_1]$ 与 $[l_2, r_2]$ 之间连 $w$ 边，显然是 [P6348 [PA 2011] Journeys](https://www.luogu.com.cn/problem/P6348)；考虑线段树优化建图；一棵往下的，一棵往上的，考虑增加虚点 $X_1$，建立 $[l_1, r_1] \to X_1$ 边权为 $w$ 的边，以及 $X_1 \to [l_2, r_2]$ 边权为 $0$ 的边，容易发现这只是建立了 $[l_1, r_1] \to [l_2, r_2]$ 的单向边，反着建一下 $[l_2, r_2] \to X_2$ 边权为 $w$ 和 $X_2 \to [l_1, r_1]$ 边权为 $0$ 的边即可。

第二类边是 $|i - j| v_i$，你发现不太好优化建边，真优化建边也是带斜率的不太好处理，但是注意到这是完全图，所以考虑在 dijkstra 的时候顺便处理。

具体的，设当前要松弛点 $i$，先把线段树优化建图相关的边松弛了，现在剩下 $|i - j| v_i + dis_i$ 松弛过去，考虑 $j < i$ 是 $-v_i \cdot j + (i \cdot v_i + dis_i)$ 这条直线取 $\min$，右边 $j > i$ 是 $v_i \cdot j + (dis_i - i \cdot v_i)$ 取 $\min$。

于是可以看作左右两边分别插入一条直线取 $\min$，于是想到用李超树维护 $dis$，需要支持单点取 $\min$，插入一条直线取 $\min$，查询全局最小值，然后把最小值删掉。

注意要支持删除，所以对于每个区间要维护一个左/右边分别存在的第一个点来更新答案。

第一类边有 $O(n \log n)$ 条，插入 $n$ 次直线复杂度 $O(n \log^2 n)$，总时间复杂度为 $O(n \log^2 n)$。

### 完整代码：

```cpp
#include<bits/stdc++.h>
#define lowbit(x) x & (-x)
#define pi pair<ll, ll>
#define ls(k) k << 1
#define rs(k) k << 1 | 1
#define fi first
#define se second
using namespace std;
typedef __int128 __;
typedef long double lb;
typedef double db;
typedef unsigned long long ull;
typedef long long ll;
const int N = 1e6 + 10, P = 2e5;
const ll inf = 1e18;
inline ll read(){
    ll x = 0, f = 1;
    char c = getchar();
    while(c < '0' || c > '9'){
        if(c == '-')
          f = -1;
        c = getchar();
    }
    while(c >= '0' && c <= '9'){
        x = (x << 1) + (x << 3) + (c ^ 48);
        c = getchar();
    }
    return x * f;
}
inline void write(ll x){
	if(x < 0){
		putchar('-');
		x = -x;
	}
	if(x > 9)
	  write(x / 10);
	putchar(x % 10 + '0');
}
int n, m, s, mx, l1, r1, l2, r2, w;
int id[N], isid[N], pre[N];
ll dis[N], v[N];
bool vis[N];
priority_queue<pair<ll, int>, vector<pair<ll, int>>, greater<pair<ll, int>>> Q;
vector<pair<int, int>> E[N];
inline void add(int u, int v, int w){
	mx = max({mx, u, v});
    // cerr << "edge: " << u << ' ' << v << ' ' << w << '\n';
	E[u].push_back({v, w});
}
inline void build(int k, int l, int r){
    // if(k == 3)
    //   cerr << "666: " << l << ' ' << r << '\n';
	if(l == r){
        // cerr << k << '\n';
		id[l] = k;
        isid[k] = l;
		add(k, k + P, 0);
		return ;
	}
	int mid = (l + r) >> 1;
	add(k, k << 1, 0);
	add(k, k << 1 | 1, 0);
	build(k << 1 | 1, mid + 1, r);
    build(k << 1, l, mid);
	add((k << 1) + P, k + P, 0);
	add((k << 1 | 1) + P, k + P, 0);
}
inline void link(int k, int l, int r, int ql, int qr, int u, bool f, int w){
//	cerr << k << ' ' << l << ' ' << r << ' ' << ql << ' ' << qr << '\n';
	if(l == ql && qr == r){
		if(!f)
		  add(u, k, w);
		else
		  add(k + P, u, w);
		return ;
	}
	int mid = (l + r) >> 1;
	if(qr <= mid)
	  link(k << 1, l, mid, ql, qr, u, f, w);
	else if(ql > mid)
	  link(k << 1 | 1, mid + 1, r, ql, qr, u, f, w);
	else{
		link(k << 1, l, mid, ql, mid, u, f, w);
		link(k << 1 | 1, mid + 1, r, mid + 1, qr, u, f, w);
	}
}
namespace LC{
    inline ll calc(ll k, ll b, ll x){
        return k * x + b;
    }
    struct Node{
        int L, R, id;
        ll k, b, mn;
        bool del;
    }X[N << 2];
    Node need;
    inline void pushup(int k){
        if(X[k].del)
          return ;
        if(X[k << 1].del && X[k << 1 | 1].del){
            X[k].del = 1;
            X[k].mn = inf;
            return ;
        }
        X[k].mn = min(X[k << 1].mn, X[k << 1 | 1].mn);
        X[k].L = (X[k << 1].del ? X[k << 1 | 1].L : X[k << 1].L);
        X[k].R = (X[k << 1 | 1].del ? X[k << 1].R : X[k << 1 | 1].R);
        if(X[k].id)
          X[k].mn = min({X[k].mn, calc(X[k].k, X[k].b, X[k].L), calc(X[k].k, X[k].b, X[k].R)});
    }
    inline void build(int k, int l, int r){
        X[k].L = l, X[k].R = r;
        if(l == r){
            X[k].mn = inf;
            return ;
        }
        int mid = (l + r) >> 1;
        build(k << 1, l, mid);
        build(k << 1 | 1, mid + 1, r);
        pushup(k);
    }
    inline void update(int k, int l, int r, int ql, int qr, ll K, ll B, int id);
    inline void push_down(int k, int l, int r){
        if(X[k].del || !X[k].id)
          return ;
        int mid = (l + r) >> 1;
        update(k << 1, l, mid, l, mid, X[k].k, X[k].b, X[k].id);
        update(k << 1 | 1, mid + 1, r, mid + 1, r, X[k].k, X[k].b, X[k].id);
        X[k].k = X[k].b = X[k].id = 0;
    }
    inline void update(int k, int l, int r, int ql, int qr, ll K, ll B, int id){
        if(X[k].del)
          return ;
        int mid = (l + r) >> 1;
        if(l == ql && qr == r){
            if(!X[k].id){
                // cerr << "Yes : " << l << ' ' << r << ' ' << id << '\n';
                X[k].k = K, X[k].b = B;
                X[k].mn = min(X[k].mn, calc(K, B, X[k].L));
                X[k].mn = min(X[k].mn, calc(K, B, X[k].R));
                X[k].id = id;
                return ;
            }
            // if(id == 5)
            //   cerr << "compare: " << l << ' ' << r << ' ' << id << ' ' << K << ' ' << B << ' ' << calc(K, B, mid) << ' ' << calc(X[k].k, X[k].b, mid) << '\n';
            if(calc(K, B, mid) < calc(X[k].k, X[k].b, mid))
              swap(K, X[k].k), swap(B, X[k].b), swap(id, X[k].id);
            if(l == r){
                X[k].mn = calc(X[k].k, X[k].b, X[k].L);
                return ;
            }
            if(calc(K, B, l) < calc(X[k].k, X[k].b, l))
              update(k << 1, l, mid, l, mid, K, B, id);
            else
              update(k << 1 | 1, mid + 1, r, mid + 1, r, K, B, id);
            pushup(k);
            return ;
        }
        push_down(k, l, r);
        if(qr <= mid)
          update(k << 1, l, mid, ql, qr, K, B, id);
        else if(ql > mid)
          update(k << 1 | 1, mid + 1, r, ql, qr, K, B, id);
        else{
            update(k << 1, l, mid, ql, mid, K, B, id);
            update(k << 1 | 1, mid + 1, r, mid + 1, qr, K, B, id);
        }
        pushup(k);
    }
    inline void getid(int k, int l, int r){
        if(l == r){
            need = X[k];
            X[k].del = 1;
            X[k].mn = inf;
            return ;
        }
        push_down(k, l, r);
        int mid = (l + r) >> 1;
        if(X[k << 1].del || X[k << 1].mn > X[k << 1 | 1].mn)
          getid(k << 1 | 1, mid + 1, r);
        else
          getid(k << 1, l, mid);
        pushup(k);
    }
}
inline void dijkstra(int s){
    for(int i = 1; i <= mx; ++i)
      dis[i] = inf;
	dis[s] = 0;
	Q.push({0, s});
	while(!Q.empty() || !LC::X[1].del){
        int u = 0;
        if(Q.empty() || (!LC::X[1].del && LC::X[1].mn < Q.top().fi)){
            // cerr << "Yes " << LC::X[1].mn << ' ' << Q.top().fi << '\n';
            LC::getid(1, 1, n);
            u = id[LC::need.L];
            // cerr << u << ' ' << LC::need.L << ' ' << LC::need.k << ' ' << LC::need.b << ' ' << LC::need.id << '\n';
            if(vis[u])
              continue;
            dis[u] = LC::need.mn;
            pre[u] = LC::need.id;
        }
        else{
		    u = Q.top().se;
		    Q.pop();
        }
        // cerr << "node: " << u << ' ' << dis[u] << '\n';
        if(vis[u])
          continue;
        vis[u] = 1;
        if(isid[u]){
            int i = isid[u];
            if(v[i]){
                // cerr << "upd: " << i << '\n';
                LC::update(1, 1, n, 1, i, -v[i], dis[u] + 1ll * i * v[i], u);
                // cerr << "ins: " << i << ' ' << n << ' ' << v[i] << ' ' << dis[u] - 1ll * i * v[i] << ' ' << u << '\n';
                LC::update(1, 1, n, i, n, v[i], dis[u] - 1ll * i * v[i], u);
                // cerr << LC::X[1].mn << ' ' << LC::X[1].id << '\n';
            }
        }
		for(auto t : E[u]){
			int v = t.fi, w = t.se;
            // cerr << v << ' ' << w << '\n';
			if(dis[v] > dis[u] + w){
				dis[v] = dis[u] + w;
                pre[v] = u;
				Q.push({dis[v], v});
			}
		}
	}
}
int main(){
	n = read(), m = read(), s = 1;
    for(int i = 1; i <= n; ++i)
      v[i] = read();
	build(1, 1, n);
	s = id[s];
	// cerr << "s: " << s << ' ' << s + P << ' ' << mx << '\n';
	while(m--){
		l1 = read(), r1 = read(), l2 = read(), r2 = read(), w = read();
		++mx;
		link(1, 1, n, l2, r2, mx, 0, 0);
		link(1, 1, n, l1, r1, mx, 1, w);
		// ++mx;
		// link(1, 1, n, l1, r1, mx, 0, 0);
		// link(1, 1, n, l2, r2, mx, 1, w);
	}
    LC::build(1, 1, n);
	dijkstra(s);
    if(dis[id[n]] == inf){
        puts("-1");
        return 0;
    }
    write(dis[id[n]]);
    putchar('\n');
    vector<int> V;
    int now = id[n];
    while(1){
        if(isid[now])
          V.push_back(isid[now]);
        if(now == s)
          break;
        now = pre[now];
    }
    reverse(V.begin(), V.end());
    write((int)V.size());
    putchar('\n');
    for(auto x : V){
        write(x);
        putchar(' ');
    }
	// for(int i = 1; i <= n; ++i){
	// 	write(dis[id[i]]);
	// 	putchar('\n');
    //     // cerr << i << ' ' << id[i] + P << ' ' << id[i] << '\n';
	// }
	return 0;
}
```
