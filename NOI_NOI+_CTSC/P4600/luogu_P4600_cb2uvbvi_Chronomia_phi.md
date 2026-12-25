### 摘要：AC 自动机 + 树链剖分

# 题意简述
~~不得不说，这题的极大难点在于阅读理解。~~

给定 $n$ 个字符串与 $m$ 个询问。  

对于每次询问：  
给定四个整数 $i,j,k,l$。要求选出一个字符串 $s$：$s$ 是第 $i$ 个字符串前 $j$ 个字符按原序组成的串的后缀，且是第 $k$ 个字符串前 $l$ 个字符按原序组成的串的后缀；并且也是 $n$ 个字符串中其中任意一个字符串的前缀。  
答案字符串 $s_a$ 为满足上述要求的最长的 $s$。要求对 $s_a$ 按照题目末尾的要求转换为整数编码 $ans$，并输出 $ans$。


# 思路
~~乍一看好像有点难，再一看好像确实有点难。~~

### 注意力惊人 ~~惊人在哪？~~
注意到 **$s_a$ 必须是给定的某字符串的前缀**。  

这个要求看似炸裂，但其实带来一些灵感：  
这意味着，当把给定的 $n$ 个字符串构建为一棵 Trie 树时，**$s_a$ 一定是 Trie 树上的某一段**。  

所以我们对 $s_a$ 的寻找也就被局限到 Trie 树上。这无疑缩小了范围。

### 继续思考
考虑 AC 自动机中的 **fail 树**（失配树）。  

当 fail 边从点 $u$ 指向点 $v$：不难发现 **根到 $v$ 的路径是根到 $u$ 的路径的后缀**。  

所以说，要找到例如字符串 $t_1$ 与 $t_2$ 的最长公共后缀，只需要找到其末尾对应字符在 fail 树上的 lca 即可；而**根到 lca 的路径即为最长公共后缀**。  
（按照题目要求，$t_1$ 则是 $s_i$ 的前 $j$ 位，$t_2$ 则是 $s_k$ 的前 $l$ 位。）

注：因为前面提到范围是被局限在 Trie 树上的，所以不必考虑 Trie 树外的情况。

# 具体实现
~~虽然其实感觉只有我这样的蒟蒻才会老师讲完思路后还不知道怎么实现~~

1. 把给定的 $n$ 个字符串**插入 Trie 树**中。  
   注意：要在此过程中同时**记录每个字符串每个字符所对应的 Trie 树节点编号**，并且**预处理每个节点对应的编码**。
2. AC 自动机，搭建 **fail 树**。
3. 询问时，找到 $s_i$ 的第 $j$ 位对应的节点 $p_1$，与 $s_k$ 的第 $l$ 位对应的节点 $p_2$，并找到 $p_1$ 与 $p_2$ **在 fail 树上的 lca** 即可。该部分使用**树链剖分**即可完成。  
   答案就是 **lca 所对应的编码**。

##### 注意事项：
- 此题卡空间比较严，使用**链式前向星**存 fail 树。
- 题目给的 $j$ 和 $k$ （字符串位数），首位是从 $1$ 开始的。

# 代码
~~欢迎欣赏我的石山代码~~
```cpp
#include<bits/stdc++.h>
using namespace std;

const int N = 1e6 + 1;
const int mod = 1e9 + 7;
int n, m;

int tr[N][26], sz = 0, fail[N];
int fa[N], dep[N], siz[N], son[N];
int top[N], idx[N], cnt = 0;
vector<int> pre[N];
long long num[N];

int head[N], ecnt = 0;
struct Edge{
    int to, next;
}ed[N];

inline void add_edge(int u, int v){
    ecnt++;
    ed[ecnt].to = v;
    ed[ecnt].next = head[u];
    head[u] = ecnt;
}

inline void str_insert(int bh, string s, int l){
	int u = 0;
	for(int i = 0; i < l ; i++){
		if(!tr[u][s[i] - 'a']){
			tr[u][s[i] - 'a'] = ++sz;
			num[sz] = num[u] * 26 % mod; //预处理编码
			num[sz] = (num[sz] + (s[i] - 'a')) % mod;
		}
		u = tr[u][s[i] - 'a'];
		pre[bh].push_back(u); //记录字符对应节点编号
	}
	return ;
}

void acam(){
	queue<int> q;
	for(int i = 0; i < 26; i++){
		if(!tr[0][i]) continue ;
		fail[tr[0][i]] = 0;
		q.push(tr[0][i]);
	}
	while(!q.empty()){
		int u = q.front(); q.pop();
		for(int i = 0; i < 26; i++){
			if(tr[u][i]){
				fail[tr[u][i]] = tr[fail[u]][i];
				q.push(tr[u][i]);
			}
			else{
				tr[u][i] = tr[fail[u]][i];
			}
		}
	}
	memset(head, 0, sizeof(head));
	ecnt = 0;
	for(int i = 1; i <= sz; i++){
		add_edge(fail[i], i);
	} //搭建fail树
	return ;
}

inline void dfs1(int x, int d, int f){
	fa[x] = f;
	dep[x] = d;
	siz[x] = 1;
	int maxson = -1;
	for(int i = head[x]; i; i = ed[i].next){
		int y = ed[i].to;
		if(y == f) continue ;
		dfs1(y, d + 1, x);
		siz[x] += siz[y];
		if(siz[y] > maxson){
			son[x] = y;
			maxson = siz[y];
		}
	}
	return ;
}

inline void dfs2(int x, int topf){
	top[x] = topf;
	idx[x] = ++cnt;
	if(son[x] == 0) return ;
	dfs2(son[x], topf);

	for(int i = head[x]; i; i = ed[i].next){
		int y = ed[i].to;
		if(y == fa[x] || y == son[x]) continue ;
		dfs2(y, y);
	}
	return ;
}

inline int lca_find(int x, int y){
	while(top[x] != top[y]){
		if(dep[top[x]] < dep[top[y]]){
			swap(x, y);
		}
		x = fa[top[x]];
	}
	if(dep[x] > dep[y]){
		swap(x, y);
	}
	return x;
}

signed main(){

	num[0] = 0;
	
	scanf("%d", &n);
	for(int i = 1; i <= n; i++){
		string ai; cin >> ai;
		str_insert(i, ai, ai.size()); //Trie树
	}
	acam();//AC自动机
	
	dfs1(0, 0, 0);
	dfs2(0, 0); //树链剖分部分
	
	scanf("%d", &m);
	while(m--){
		int s1, k1, s2, k2; //也就是题目中的 i, j, k, l
		scanf("%d%d%d%d", &s1, &k1, &s2, &k2);
		int lcaa = lca_find(pre[s1][k1 - 1], pre[s2][k2 - 1]); //树链剖分找lca
		printf("%lld\n", num[lcaa]);
	}
	
	return 0;
}
```
