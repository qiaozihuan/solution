有错误请指出。

题目要求统计满足 $S[1,i] = A B_1 A \dots B_{k-1} A$ 的非空字符串 $A$ 的数量。

这等价于 $A$ 满足两个条件：
1.  $A$ 是 $S[1,i]$ 的 Border。
2.  $A$ 在 $S[1,i]$ 中至少非重叠地出现了 $k$ 次，且最后一次出现必须结束于 $i$。

设 $f(L, k)$ 表示长度为 $L$ 的前缀在原串 $S$ 中第 $k$ 次非重叠出现的结束位置。

我们只需预处理出所有 $L \in [1, n]$ 的出现位置序列。又由于长度为 $L$ 的串最多出现 $\lfloor n/L \rfloor$ 次，总状态数为 $\sum \frac{n}{L} \approx n \log n$。

一个 KMP 的定义是 $S[1,i]$ 的所有 Border 对应 KMP 的 Fail 树上节点 $i$ 到根的路径。

显然若长度为 $L$ 的 Border 满足条件（即 $f(L, k) \le i$），则其 Fail 树上的祖先（长度更短的 Border）必然也满足条件。

因此对于询问 $(i, k)$，问题转化为：在 Fail 树上，找到 $i$ 的祖先中**最深**的节点 $u$，使得 $f(len(u), k) \le i$。

答案即为 $u$ 在 Fail 树上的深度。

具体地，求 $f(L, k)$ 可以用 set 和启发式合并（因为我不会 Z 函数 OvO），set 中包含了前缀 $S[1,u]$ 在原串中出现的所有结束位置。而找最深的节点因为单调性可用倍增。

代码：
```cpp
#include <bits/stdc++.h>
#define int long long
#define ull unsigned long long
#define lowbit(x) ((x) & -(x))
#define PII pair < int , int >
#define x first
#define y second
using namespace std ; 
const int N = 2e5 + 5 ; 
int n , q , pi[N] , dep[N] , up[20][N] ; 
string s ; 
vector < int > g[N] , f[N] ; 
set < int > pos[N] ; 
void dfs(int u){
	pos[u].insert(u) ; 
	for(int v : g[u]){
		dfs(v) ; 
		if(pos[v].size() > pos[u].size()) swap(pos[u] , pos[v]) ; 
		for(int j : pos[v]) pos[u].insert(j) ; 
		pos[v].clear() ; 
	}
	if(u){
		int i = u ; f[u].push_back(i) ; 
		while(1){
			auto it = pos[u].lower_bound(i + u) ; 
			if(it == pos[u].end()) break ; 
			i = *it , f[u].push_back(i) ; 
		}
	}
}
signed main(){
//	freopen(".in" , "r" , stdin) ; 
//	freopen(".out" , "w" , stdout) ; 
	ios::sync_with_stdio(0) ; 
	cin.tie(0) ; cout.tie(0) ; 
	cin >> n >> s >> q ; s = " " + s ; 
	for(int i = 2 , j = 0 ; i <= n ; i++){
		while(j && s[i] != s[j + 1]) j = pi[j] ; 
		if(s[i] == s[j + 1]) ++j ; 
		pi[i] = j , g[j].push_back(i) ; 
	}
	g[0].push_back(1) ; 
	for(int i = 1 ; i <= n ; i++) up[0][i] = pi[i] , dep[i] = dep[pi[i]] + 1 ; 
	for(int j = 1 ; j < 20 ; j++) for(int i = 1 ; i <= n ; i++) up[j][i] = up[j - 1][up[j - 1][i]] ; 
	dfs(0) ; 
	while(q--){
		int i , k ; cin >> i >> k ; 
		if(k == 1){ cout << "1\n" ; continue ; }
		int j = pi[i] ; 
		if(!j || f[j].size() < k || f[j][k - 1] > i){
			for(int b = 19 ; ~b ; b--){
				int u = up[b][j] ; 
				if(u && (f[u].size() < k || f[u][k - 1] > i))
					j = u ; 
			}
			j = pi[j] ; 
		}
		cout << dep[j] << "\n" ; 
	}
	return 0 ; 
}
/*

*/
```

+ 启发式合并保证每个元素被移动 $O(\log n)$ 次，set 插入 $O(\log n)$，总计 $O(n \log^2 n)$。

+ 总共贪心匹配的次数是调和级数 $\sum \frac{n}{L} \approx n \ln n$。每次 lower_bound 花费 $O(\log n)$。总计 $O(n \log^2 n)$。

+ 倍增 $O(q \log n)$。

总时间复杂度 $O(n \log^2 n)$。
