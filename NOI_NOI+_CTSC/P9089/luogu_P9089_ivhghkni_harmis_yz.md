## 分析

先考虑怎么判断一个字符串 $T$ 是否是有意义的。

一个简单的贪心是从前往后划分，当前划分完了 $T[:x-1]$。那么找到最小的 $y\ge x$，使得 $T[x:y]$ 是某个字符串的后缀，然后将 $T[x:y]$ 划分掉。

这个的正确性比较显然。因为如果存在某次划分 $T[x:y]$，且 $y$ 不是最小的那个。设最小的那个为 $z$，因为 $T[x:y]$ 是某个字符串后缀，所以 $T[z+1:y]$ 也一定是这个字符串后缀。而 $T[x:z]$ 又是合法的划分，所以可以划分成 $T[x:z]$ 和 $T[z+1:y]$。然后继续调整。

对于一个字符串 $S$，记 $pos_i$ 为最小的 $j$，使得 $S[i:j]$ 是某个字符串的后缀，没有则为 $|S|+1$。定义状态函数 $f_i$ 为子串的开头下标为 $i$ 且是有意义的子串数量。转移为 $f_{i}=f_{pos_i+1}+[pos_i\ne |S|+1]$。

问题变成求 $pos_i$。对所有字符串的反串建 ACAM 和 fail 树。先找到 $T[i:]$ 在 fail 树上的位置（到着走），记为 $x$。维护 $len_i$ 为 fail 树上点 $i$ 表示的字符串长度。那么相当于是查询 $x$ 到根路径中，除了根以外所有点 $len$ 的最小值。因为路径中每个点都是某个字符串后缀且是 $T[i:]$ 的一个前缀。DFS 一遍即可。

时间复杂度 $O((\sum |S_i|)|\sum|)$。

## 代码

```cpp
const int N = 1e6 + 10;
int n;
string s[N];
struct Trie{
	int ch[26];
	int fail;
	int len;
} tr[N];
int idx;
int q[N], hh, tt;
int f[N], pos[N];
vector<int> e[N];
int mn[N];

il void insert(string s){
	int u = 0;
	for(auto x: s){
		if(!tr[u].ch[x - 'a']) tr[u].ch[x - 'a'] = ++idx, tr[idx].len = tr[u].len + 1;
		u = tr[u].ch[x - 'a'];
	}
	return ;
}
il void build(){
	hh = 1, tt = 0;
	UU(i, 0, 26) if(tr[0].ch[i]) q[++ tt] = tr[0].ch[i];
	while(hh <= tt){
		int u = q[hh ++];
		UU(i, 0, 26){
			if(tr[u].ch[i]){
				tr[tr[u].ch[i]].fail = tr[tr[u].fail].ch[i];
				q[++ tt] = tr[u].ch[i];
			}
			else{
				tr[u].ch[i] = tr[tr[u].fail].ch[i];
			}
		}
	}
	tr[0].len = 1e9 + 7;
	U(i, 1, idx) e[tr[i].fail].emplace_back(i);
	return ;
}
il void dfs(int u){
	mn[u] = min(mn[u], tr[u].len);
	for(auto v: e[u]) mn[v] = mn[u], dfs(v);
	return ;
}

il void solve(){ 
	int res = 0;
	n = rd;
	U(i, 1, n){
		cin >> s[i];
		string t = s[i];
		reverse(t.begin(), t.end());
		insert(t);
	}
	build(), mn[0] = 1e9 + 7, dfs(0);
	U(i, 1, n){
		s[i] = '#' + s[i];
		int len = s[i].size() - 1;
		int u = 0;
		pos[len + 1] = len + 1, f[len + 1] = 0;
		D(j, len, 1){
			f[j] = 0;
			u = tr[u].ch[s[i][j] - 'a'];
			pos[j] = j + mn[u] - 1;
		}
		D(j, len, 1){
			if(pos[j] == len + 1);
			else{
				f[j] = f[pos[j] + 1] + 1;
				res += f[j];
			}
		}
	}
	cout << res << "\n";
	return ;
}
```
