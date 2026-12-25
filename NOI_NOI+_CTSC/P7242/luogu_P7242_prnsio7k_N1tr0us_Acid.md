很有意思的启发式合并好题。


## $Solution$
令 $v_i$ 表示从点 $i$ 到 $1$ 的路径异或和。


查询操作即可转化为对于 $b$ 子树内所有点的 $v$，寻找与 $v_a$ 最大的异或和。这个显然是 Trie 去维护。把 $b$ 中所有节点的 $v$ 加入 Trie，再拿 $v_a$ 去匹配，可以看看[这个题](https://www.luogu.com.cn/problem/P4551)。


如果是先把树建好再查询，这个就很显然是[启发式合并](https://oi-wiki.org/graph/dsu-on-tree/)了。


那么这个题看起来特别像在线，咋办？


我们直接离线下来，先把整棵树建出来，然后考虑启发式合并。我们唯一需要考虑的问题就是在某些询问的时候一部分 $v$ 还不存在，那么直接在 Trie 的每个节点上维护建立该节点的最早时间戳即可，在查询的时候如果将要前往的 Trie 上的节点的时间戳大于当前查询的时间戳，那么就强制地不向这个点走即可。


我们考虑如何从 Trie 上删除一个数。我们注意到删除只会出现在一个点的轻儿子处，而删除就是把这个儿子子树内所有的 $v$，那么相当于清空这棵 Trie，记录加入 $v$ 的时候哪些树上节点被访问了，删除的时候直接删除他们即可。


## $Code$
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
#define endl '\n'
int n;
constexpr int N = 4e6 + 10;
struct trie {
	int tr[N][2];
	int tim[N << 1];
	int cnt = 1;
	vector <int> vec;
	void add(int tes, int v, int t) {
		bitset <32> bs(v);
		int now = 1;
		for (int i = 30; i >= 0; i --) {
			if(!tim[now]) tim[now] = t;
			else tim[now] = min(tim[now], t);
			if(!tr[now][bs[i]]) tr[now][bs[i]] = ++ cnt, vec.push_back(cnt);
			now = tr[now][bs[i]];
		}
		if(!tim[now]) tim[now] = t;
		else tim[now] = min(tim[now], t);
	}
	void del() {
		vec.push_back(1);
		for (auto u : vec) tr[u][0] = tr[u][1] = tim[u] = 0;
		vec.clear();
		cnt = 1;
	}
	int query(int v, int t) {
		int res = 0;
		bitset <32> bs(v);
		int now = 1;
		for (int i = 30; i >= 0; i --) {
			int nv = bs[i];
			if(tr[now][nv ^ 1]) {
				if(tim[tr[now][nv ^ 1]] > t) now = tr[now][nv];
				else now = tr[now][nv ^ 1], res ++;
			}
			else {
				if(tim[tr[now][nv]] > t) now = tr[now][nv ^ 1];
				else now = tr[now][nv];
			}
			if(!now) {
				res <<= (i + 1);
				break ;
			}
			res <<= 1;
		}
		res >>= 1;
		return res;
	}
} T;
int q;
int val[N], t[N], nt;
int ans[N];
int qcnt;
struct node {
	int st, tim, id;
};
vector <node> Q[N];
int hev[N];
int sz[N];
vector <int> G[N];
int in[N], out[N];
int mp[N];
int dfn;
void ADD(int x) {
	for (int i = in[x]; i <= out[x]; i ++) {
		T.add(mp[i], val[mp[i]], t[mp[i]]);
	}
}
void dpre(int now, int fa) {
	sz[now] = 1;
	in[now] = ++ dfn;
	mp[dfn] = now;
	for (auto u : G[now]) {
		if(u == fa) continue ;
		dpre(u, now);
		if(sz[u] > sz[hev[now]]) hev[now] = u;
		sz[now] += sz[u];
	}
	out[now] = dfn;
}
void dfs(int now, int fa) {
	for (auto u : G[now]) {
		if(u == fa || u == hev[now]) continue ;
		dfs(u, now);
		T.del();
	}
	if(hev[now]) dfs(hev[now], now);
	for (auto u : G[now]) {
		if(u == fa || u == hev[now]) continue ;
		ADD(u);
	}
	T.add(now, val[now], t[now]);
	for (auto U : Q[now]) {
		int a = U.st;
		int nt = U.tim;
		int nid = U.id;
		ans[nid] = T.query(val[a], nt);
	}
}
signed main(void) {
    ios :: sync_with_stdio(0);
    cin.tie(0);
    cout.tie(0);
    cin >> q;
    n = 1;
    t[1] = 1;
    nt = 1;
    for (int i = 1; i <= q; i ++) {
    	string s;
    	int x, y;
    	cin >> s >> x >> y;
    	if(s == "Add") {
    		val[++ n] = (val[x] ^ y);
    		t[n] = ++ nt;
    		G[x].push_back(n);
    		G[n].push_back(x);
    	}
    	else {
    		qcnt ++;
    		nt ++;
    		Q[y].push_back({x, nt, qcnt});
    	}
    }
    dpre(1, 0);
    dfs(1, 0);
    for (int i = 1; i <= qcnt; i ++) cout << ans[i] << endl;
    return 0;
}
```
