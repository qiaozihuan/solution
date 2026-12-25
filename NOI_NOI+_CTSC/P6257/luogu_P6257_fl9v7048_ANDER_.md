**考察：AC 自动机。**

分析题面，将皇后的名字显式地倒着建成 Trie 树，所有的名字串反转。那么要求的就是反转后的名字串在 Trie 上，匹配的字符串的数量。类似于一个多文本串多模匹配问题。

下面的转化非常聪明，若我们将所有的名字串放到这棵 Trie 树上，并建立 AC 自动机。并把反转后的名字串记为 $s_i$，$s_i$ 在 AC 自动机上对应的节点为 $p_i$。那么回顾 AC 自动机中 fail 指针的定义，发现从节点 $u$ 出发，不断跳 fail 指针所对应的下一节点 $v$，代表的字符串总是 $u$ 的一个后缀。

对于一个名字串 $S$ 与皇后名字对应的节点 $P$，$S$ 是该皇后名字的后缀当且仅当 $P$ 能不断跳 fail 指针到 $S$ 所对应的自动机节点。

然后拓扑排序计算贡献即可。时间复杂度 $O(n + \sum|s||\Sigma|)$。

::::success[代码]
``` cpp line-numbers
#include<bits/stdc++.h>
#define endl '\n'
//#define MSOD

using namespace std;
using ll = long long;

const int N = 2e6 + 5;

int n, k;
int id[N];
struct ACAM {
	int gt;
	int deg[N * 26];
	struct NODE {
		int cnt, fil;
		int to[26];
	} t[N];
	void ins(string s, int idx) {
		int p = 0;
		for(auto c : s) {
			if(!t[p].to[int(c - 'A')]) t[p].to[int(c - 'A')] = ++ gt;
			p = t[p].to[int(c - 'A')];
		}
		id[idx] = p;
		return;
	}
	void build() {
		queue<int> q;
		for(int i = 0 ; i < 26 ; i ++) if(t[0].to[i]) q.push(t[0].to[i]);
		while(!q.empty()) {
			int u = q.front();
			q.pop();
			for(int i = 0 ; i < 26 ; i ++) {
				if(t[u].to[i]) t[t[u].to[i]].fil = t[t[u].fil].to[i], q.push(t[u].to[i]);
				else t[u].to[i] = t[t[u].fil].to[i];
			}
		}
		return;
	}
	void topo() {
		queue<int> q; 
		for(int i = 1 ; i <= gt ; i ++) deg[t[i].fil] ++;
		for(int i = 1 ; i <= gt ; i ++) if(!deg[i]) q.push(i);
		while(!q.empty()) {
			int u = q.front();
			q.pop();
			t[t[u].fil].cnt += t[u].cnt;
			if(!(-- deg[t[u].fil])) q.push(t[u].fil);
		}
		return;
	}
} AC;

void TEST() {
	cin>>n>>k;
	for(int i = 1 ; i <= n ; i ++) {
		char c;
		int p;
		cin>>c>>p;
		AC.t[p].to[int(c - 'A')] = i;
		AC.t[i].cnt ++;
	}
	AC.gt = n;
	for(int i = 1 ; i <= k ; i ++) {
		string s;
		cin>>s;
		reverse(begin(s), end(s));
		AC.ins(s, i);
	}
	AC.build();
	AC.topo();
	for(int i = 1 ; i <= k ; i ++) cout<<AC.t[id[i]].cnt<<endl;
	return;
}

signed main() {
	ios::sync_with_stdio(false), cout.tie(0), cin.tie(0);
	int TC = 1;
#ifdef MSOD
	cin>>TC;
#endif
	while(TC --) TEST();
	return 0;
}
```
::::
