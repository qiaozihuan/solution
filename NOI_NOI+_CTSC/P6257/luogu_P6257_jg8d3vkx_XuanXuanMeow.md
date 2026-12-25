## 题意简述
有从 $1$ 至 $n$ 编号的 $n$ 位皇室夫人，除了 $1$ 号夫人外，其余夫人的名字均为一个大写字母连接着她母亲的名字。而 $1$ 号夫人名字只有一个大写字母。

给定所有皇室夫人的姓名与关系，进行 $k$ 次询问，每次询问对于一个名字串 $s$ 求总共有多少位夫人的名字是以 $s$ 起始的。

$1\leq n\leq 10^6$，$1\leq k\leq 10^6$，$p_1=0$，特别地，对于 $1\lt i\leq n$，保证有 $1\leq p_i\lt i$。感兴趣的名字串总长不超过 $10^6$。
## 做法
首先容易发现，正着做在线查询是非常困难的，我们考虑转换一下思路。

容易发现，其实题目给出的是一颗类似 `Trie` 的树，因为其字符串是倒着的，所以我们可以把询问的字符串翻转，这样问题就变成了查询有多少个字符串的后缀是询问串。

容易发现此时询问串是模式串，而名字是文本串。本题并未强制在线，所以可以将所有询问离线下来，在名字树上遍历匹配所有是其后缀的询问串。

如果你没有写 `AC自动机` 的拓扑优化，就会发现超时了，直接写上拓扑优化记录，后更新答案即可。

此外还要注意，询问中可能存在相同的询问串，如果直接插入 `Trie` 树记录标记可能会导致后来的询问覆盖之前的询问，将会导致在 $3$ 号测试点错误。

代码如下：
```cpp
//code by xuanxuanmeow
#include <bits/stdc++.h>
using namespace std;
const int N = 4e6 + 5;
int n,m,trie[N][26],fail[N],cnt,c,tries[N][26],ids[N],top,cntword[N],r[N];
long long num[N],res[N];
string f;
char p;
unordered_map <string,int> fs;
inline void insert(string x,int id){
	int root = 0;
	for (int i = x.size() - 1;i >= 0;--i){
		int t = x[i] - 'A';
		if (!trie[root][t]) trie[root][t] = ++cnt;
		root = trie[root][t];
	}
    cntword[root] = id;
}
inline void getFail(){
	queue <int> q;
	for (int i = 0;i < 26;++i) if (trie[0][i]) q.push(trie[0][i]);
	while (!q.empty()){
		int now = q.front();
		q.pop();
		for (int i = 0;i < 26;++i){
			if (trie[now][i]) fail[trie[now][i]] = trie[fail[now]][i],q.push(trie[now][i]),++r[fail[trie[now][i]]];
			else trie[now][i] = trie[fail[now]][i];
		}
	}
}
inline void query(int u,int rt){
	++num[rt];
    for (int i = 0;i < 26;++i){
        if (!tries[u][i]) continue;
        query(tries[u][i],trie[rt][i]);
    }
}
int main(){
	cin >> n >> m;
	for (int i = 1;i <= n;++i){
		cin >> p >> c;
        tries[c][p - 'A'] = i;
	}
    for (int i = 1;i <= m;++i){
        cin >> f;
		if (!fs[f]) fs[f] = ++top,insert(f,top);
		ids[i] = fs[f];
    }
	getFail();
    query(0,0);
	queue <int> q;
	for (int i = 1;i <= cnt;++i) if (!r[i]) q.push(i);
	while (!q.empty()){
		int tmp = q.front();
		q.pop();
        num[fail[tmp]] += num[tmp];
		if (!(--r[fail[tmp]])) q.push(fail[tmp]);
	}
    for (int i = 1;i <= cnt;++i) res[cntword[i]] += num[i];
    for (int i = 1;i <= m;++i) cout << res[ids[i]] << "\n";
}
```
