赛时花两个多小时写完了，调半天发现没插入重心。

树，求点对数，这不是点分治是什么。对于一个子树重心，我们可以分成两部分维护：一种是两个点都是重心子树内的，它们的最近公共祖先就是是重心；一种是有一个点重心子树外的（不可能两个点都在子树外，那样路径就不经过重心了），它们的最近公共祖先是子树外的点与重心的最近公共祖先。这里注意，若最近公共祖先就是子树外的点，则不符合要求。不能算在答案里。对于第二种情况，最近公共祖先可以在遍历途中记录，就是遍历到的深度最小的节点。

考虑如何维护，将遍历过的节点存下来，遍历到一个节点就查询有多少个节点满足题目要求。我用的是开许多个权值动态开点线段树维护，将距离存进对应点权的线段树里。

时间复杂度 $O(n\log^{2}{n})$。

注意第一种情况不能包括重心，那样重心就成为了另一节点的祖先；第二种情况是可以包含重心的，因为公共祖先不再是重心。所以要插入重心的值，我因为忘了这个调了好久。

#### Code:

```cpp
#include <bits/stdc++.h>
using namespace std;

#define rep(i, a, b) for(int i = (a); i <= (b); ++i)
#define repb(i, a, b) for(int i = (a); i >= (b); --i)

typedef long long ll;
const int N = 1e5 + 5;
const int M = 2e5 + 5;
const int INf = 1e9 + 7;

int n, k, val[N];
int dp[N]; 
struct Edge{
	int u, v, nxt;
}e[M];
int h[N], idx;
void add_edge(int u, int v){
	e[++idx] = {u, v, h[u]}, h[u] = idx;
}

bool del[N];
int tot, sz[N];
int get_size(int u, int f){
	if(!dp[u]) dp[u] = dp[f] + 1;
	sz[u] = 1;
	for(int id = h[u]; id; id = e[id].nxt){
		int v = e[id].v;
		if(v == f || del[v]) continue;
		sz[u] += get_size(v, u);
	}
	return sz[u];
}

int root, mx[N];
void get_root(int u, int f){
	sz[u] = 1;
	mx[u] = 0;
	for(int id = h[u]; id; id = e[id].nxt){
		int v = e[id].v;
		if(v == f || del[v]) continue;
		get_root(v, u);
		sz[u] += sz[v];
		mx[u] = max(mx[u], sz[v]); 
	}
	mx[u] = max(mx[u], tot - sz[u]);
	if(mx[u] < mx[root]) root = u;
}

struct DynSegTree {
    vector<int> ls, rs;
    vector<long long> sum;
    int tot = 0, root = 0;
    long long L = -1000000000LL, R = 1000000000LL;
    
    DynSegTree(){}

    DynSegTree(long long l, long long r, int maxNodes) : L(l), R(r) {
        ls.assign(maxNodes + 1, 0);
        rs.assign(maxNodes + 1, 0);
        sum.assign(maxNodes + 1, 0);
    }

    int newnode(){
	    if(ls.empty()){
	        ls.push_back(0);
	        rs.push_back(0);
	        sum.push_back(0);
	    }
	    ls.push_back(0);
	    rs.push_back(0);
	    sum.push_back(0);
	    return (int)ls.size() - 1;
	}

    int update(int p, long long l, long long r, long long pos, long long val) {
	    if (!p) p = newnode();
	    sum[p] += val;
	    if (l == r) return p;
	    long long mid = l + (r - l) / 2;
	    if (pos <= mid) {
	        int nxt = update(ls[p], l, mid, pos, val);
	        ls[p] = nxt;
	    } else {
	        int nxt = update(rs[p], mid + 1, r, pos, val);
	        rs[p] = nxt;
	    }
	    return p;
	}
	
    long long query(int p, long long l, long long r, long long ql, long long qr) {
        if (!p || qr < l || r < ql) return 0;
        if (ql <= l && r <= qr) return sum[p];
        long long mid = l + (r - l) / 2;
        return query(ls[p], l, mid, ql, qr) + query(rs[p], mid + 1, r, ql, qr);
    }

    long long kth(int p, long long l, long long r, long long k) {
        if (!p || k <= 0 || k > sum[p]) return LLONG_MAX;
        if (l == r) return l;
        long long mid = l + (r - l) / 2;
        long long leftSum = sum[ls[p]];
        if (k <= leftSum) return kth(ls[p], l, mid, k);
        return kth(rs[p], mid + 1, r, k - leftSum);
    }

	void insert(long long pos, long long cnt = 1) { root = update(root, L, R, pos, cnt); }
    void erase(long long pos, long long cnt = 1)  { update(root, L, R, pos, -cnt); }

    long long count_less(long long x) {
        if (x <= L) return 0;
        return query(root, L, R, L, x - 1);
    }

    long long count_le(long long x) {
        if (x < L) return 0;
        return query(root, L, R, L, x);
    }

    long long count_ge(long long x) { return size() - count_less(x); }
    long long size() { return root ? sum[root] : 0; }

    long long kth(long long k) { return kth(root, L, R, k); }

    void clear(){
	    ls.clear();
	    rs.clear();
	    sum.clear();
	    tot = 0;
	    root = 0;
	}
};
DynSegTree s[N + N];

int dis[N];
vector<int> t;
vector<int> vec;
void get_dis(int u, int f){
	t.emplace_back(u);
	for(int id = h[u]; id; id = e[id].nxt){
		int v = e[id].v;
		if(v == f || del[v]) continue;
		dis[v] = dis[u] + 1;
		get_dis(v, u);
	}
}

ll ans;

void get_fa_ans(int u, int f, int w){
	if(dp[w] < dp[u]){
		int p = val[w] * 2 - val[u];
		if(p >= 0 && s[p].size()) ans += 2 * s[p].count_le(k - dis[u]);
	}
	if(dp[u] < dp[w]){
		w = u;
	}
	for(int id = h[u]; id; id = e[id].nxt){
		int v = e[id].v;
		if(v == f || del[v]) continue;
		dis[v] = dis[u] + 1;
		get_fa_ans(v, u, w);
	}
}

void calc(int u){
	dis[u] = 0;
	int jl = -1;
	for(int id = h[u]; id; id = e[id].nxt){
		int v = e[id].v;
		if(del[v]) continue;
		dis[v] = 1 + dis[u];
		if(dp[u] > dp[v]){
			jl = v;
			continue;
		}
		get_dis(v, u);
		for(int x : t){
			int p = val[u] * 2 - val[x];
			if(p >= 0 && s[p].size()){
				ans += 2 * s[p].count_le(k - dis[x]);
			}
		}
		for(int x : t){
			s[val[x]].insert(dis[x]);
			vec.emplace_back(val[x]);
		}
		t.clear();
	}
	s[val[u]].insert(0);
	vec.emplace_back(val[u]);
	if(jl == -1){
		for(int i : vec) s[i].clear();
  		vec.clear();
		return;
	}
	dis[jl] = 1 + dis[u];
	get_fa_ans(jl, u, u);
	for(int i : vec) s[i].clear();
	vec.clear();
}

void solve(int u){
	tot = get_size(u, 0);
	
	root = 0;
	mx[0] = INf;
	get_root(u, 0);
	
	int rt = root;
	del[rt] = true;
	
	calc(rt);
	
	for(int id = h[rt]; id; id = e[id].nxt){
		int v = e[id].v;
		if(!del[v]){
			solve(v);
		}
	}
}

int main(){
	ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
	
	cin >> n >> k;
	rep(i, 1, n) cin >> val[i];
	rep(i, 2, n){
		int f;
		cin >> f;
		add_edge(f, i);
		add_edge(i, f);
	}
	
	solve(1);
	
	cout << ans << '\n';
	
	return 0;
}
```
