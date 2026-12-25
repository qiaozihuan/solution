## 分析

因为 $\text{LCPS}(s_i,s_j)$ 不太好直接表示，考虑简化限制并通过容斥来得到它。

一个 $s_i$ 的前缀 $s_i[:x]$ 可能是 $\text{LCPS}(s_i,s_j)$，当且仅当 $s_i[:x]=s_j[|s_j|-x+1:]$。

对所有这样的 $x$ 的容斥系数求和，目标为 $C^{\text{LCPS}(s_i,s_j)} = \sum\limits_{x}^{}C^{c_x \times [s_{i}[:x]=s_j[|s_j|-x+1:]]}$。

 显然，将可能的 $x$ 从小到大排序后，前一个一定是后一个的 $\text{Border}$。对于一个字符串 $s_i$，定义 $c_x$ 为 $C^{x }-C^{\text{Border}(s[:x])}$。其中 $\text{Border}(s)$ 为字符串 $s$ 的 $\text{Border}$ 长度。

这样就满足等式 $C^{\text{LCPS}(s_i,s_j)} = \sum\limits_{x}^{}C^{c_x\times [s_{i}[:x]=s_j[|s_j|-x+1:]]}$ 了。

建 fail 树。

 枚举 $s_i$ 的所有前缀 $s_i[:x]$，记 $s_i[:x]$ 在 fail 树上的位置为 $pos_x$。那么在点 $pos_x$ 这里挂一个 $c_x$ 表示如果一个字符串的后缀等于它，就会得到 $c_x$ 的贡献。

再枚举 $s_j$，记 $pos$ 为 $s_j$ 在 fail 树上的位置。那么所有 $s_i$ 对 $s_j$ 的贡献和就是 $pos$ 到根路径中所有点的权值和。这个可以简单维护。

时间复杂度 $O(n|\sum|)$。


## 代码

```cpp
const int N = 3e6 + 10;
int n, C, mod;
string s[N];
int fail[N];
struct Trie{
	int ch[26];
	int fail;
	ll val;
} tr[N];
int idx;
vector<int> e[N];
int dfn[N], id[N], siz[N], cnt;
ll __[N], S[N];

il void insert(string s){
	int u = 0;
	for(auto x: s){
		if(!tr[u].ch[x - 'a']) tr[u].ch[x - 'a'] = ++idx;
		u = tr[u].ch[x - 'a'];
	}
	return ;
}
il void build(){
	queue<int> q;
	UU(i, 0, 26) if(tr[0].ch[i]) q.push(tr[0].ch[i]);
	while(!q.empty()){
		int u = q.front(); q.pop();
		UU(i, 0, 26){
			if(tr[u].ch[i]){
				tr[tr[u].ch[i]].fail = tr[tr[u].fail].ch[i];
				q.push(tr[u].ch[i]);
			}
			else{
				tr[u].ch[i] = tr[tr[u].fail].ch[i];
			}
		}
	}
	U(i, 1, idx) e[tr[i].fail].emplace_back(i);
	return ;
}
il void dfs(int u){
	dfn[u] = ++cnt, id[cnt] = u, siz[u] = 1;
	for(auto v: e[u]) dfs(v), siz[u] += siz[v];
	return ;
}

il void solve(){ 
	n = rd, C = rd, mod = rd;
	__[0] = 1;
	UU(i, 1, N) __[i] = 1ll * __[i - 1] * C % mod;
	U(i, 1, n){
		cin >> s[i];
		insert(s[i]);
	}
	build(), dfs(0);
	U(i, 1, n){
		s[i] = '#' + s[i];
		int len = s[i].size() - 1;
		U(j, 2, len){
			fail[j] = fail[j - 1];
			while(fail[j] && s[i][fail[j] + 1] != s[i][j]) fail[j] = fail[fail[j]];
			if(s[i][fail[j] + 1] == s[i][j]) ++fail[j];
		}
		int pos = 0;
		tr[0].val += 1;
		U(j, 1, len){
			pos = tr[pos].ch[s[i][j] - 'a'];
			tr[pos].val += __[j] - __[fail[j]];
		}
	}
	U(i, 0, idx){
		int l = dfn[i], r = dfn[i] + siz[i] - 1;
		tr[i].val %= mod;
		(S[l] += tr[i].val) %= mod;
		(S[r + 1] -= tr[i].val) %= mod;
	}
	U(i, 1, cnt) S[i] = (S[i] + S[i - 1] + mod) % mod;
	ll sum = 0;
	U(i, 1, n){
		int pos = 0;
		int len = s[i].size() - 1;
		U(j, 1, len) pos = tr[pos].ch[s[i][j] - 'a'];
		sum = (sum + S[dfn[pos]]) % mod;
	}
	cout << sum << "\n";
	return ;
}
```
