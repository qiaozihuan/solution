不难想到建立 $\texttt{tire}$ 树，考虑将操作反映到树上，发现每种操作都可以对应一个树节点，过程中又会发现从根出发要么走一条链，要么走形如 $\text{DFS}$ 的路线。

考虑先对第二种路线进行分析，第二种路线可以转化为“从根 $\text{DFS}$ 一遍回到根的路径”减去“一条从根出发到某一个叶子节点的路径”。对于一棵树，前者是不变的，而我们可以最大化后者，因此得到一个性质：

对于形如 $\text{DFS}$ 的路径，最后到达的节点，深度是路径中最大的。

考虑从深度最深的点（考虑的点是字符串在 $\texttt{tire}$ 树上结尾的点）开始依次还原路径，这个点有几种情况：
- 它在一条链上；
- 它在形如 $\text{DFS}$ 的路线上，结合性质，这个也可以看做它和根节点有一条链。

因此考虑连一条从根到该节点的链。

考虑深度次大的点，它有几种情况：
- 它在从根到它的路径上；
- 它在形如 $\text{DFS}$ 的路线上，路线上没有深度比它大的点，仍然转化为一条链，和第一种情况合并；
- 它在形如 $\text{DFS}$ 的路线上，路线上有深度比它大的点，那它一定连在现在已有的链上（结合 $\text{DFS}$ 要回溯，注意到连的路径应是两倍的）。

考虑对于两种情况看哪一种情况更优。考虑到两种选择最后形成的路径的“并”是相同的，不会影响后面的选择，因此这样贪心是正确的。

其它依次类推。

思路有了，怎么实现呢？通过上面模拟的过程，可以想到长链剖分。

1. 先长链剖分一下。
2. 再将字符串所代表的节点按深度从大到小排序，从前到后遍历，记现在遍历到的节点为 $u$，有几种情况：
   - $u$ 在已有的路径上：直接跳过。
   - 其他：找到它要接到的点（它的祖先的父亲，记为 $v$），判断 $2 \times (\text{dep}[u] - \text{dep}[v] + 1) \ge \text{dep}[u] + 1$，前者为第二种情况的代价，后者为第一种情况。再进行一些标记。
3. 根据标记得到答案。

时间复杂度为 $O(n \log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
ll in(){
	ll x = 0, f = 1;
	char ch = getchar();
	while(ch < '0' || ch > '9') f = (ch == '-') ? (-1) : f, ch = getchar();
	while(ch >= '0' && ch <= '9') x = (x << 1) + (x << 3) + (ch^ 48), ch = getchar();
	return x * f;
}
void out(ll x){
	if(x < 0) putchar('-'), x = -x;
	if(x > 9) out(x / 10);
	putchar((x % 10)^ 48);
}
const int N = 1e6 + 5, M = 1e6 + 6;
int n;
int tire[M][28], tot, fa[M], cnt[M];
void insert(string s){
	int u = 0, k = 0;
	for(int i = 0; i < s.length(); i++){
		k = s[i] - 'a';
		if(!tire[u][k]) fa[tire[u][k] = ++tot] = u;
		u = tire[u][k];
	}
	cnt[u]++;
}
int mxdep[M], dep[M], son[M], zon[M], tag1[M], tag2[M], now;
struct node{
	int u, dep;
	bool operator<(const node A) const {
		return dep > A.dep;
	}
};
vector<node> p;
void DFS1(int u){
	dep[u] = mxdep[u] = dep[fa[u]] + 1;
	if(cnt[u]) p.push_back({u, dep[u]});
	int res = 0;
	for(int i = 0; i < 26; i++){
		if(tire[u][i]){
			DFS1(tire[u][i]);
			res = max(res, mxdep[tire[u][i]]);
		}
	}
	mxdep[u] = max(res, mxdep[u]);
	return;
}
int lst[M];
void DFS2(int u, int rt){
	lst[u] = rt;
	for(int i = 0; i < 26; i++){
		if(tire[u][i] && mxdep[u] == mxdep[tire[u][i]]){
			son[u] = tire[u][i];
		}
	}
	if(son[u]) DFS2(son[u], rt), zon[u] = zon[son[u]];
	else zon[u] = u;
	for(int i = 0; i < 26; i++){
		if(tire[u][i] && son[u] != tire[u][i]){
			DFS2(tire[u][i], tire[u][i]);
		}
	}
}
int sum[M], vis[M];
void DFS3(int u){
	sum[u] = tag1[u];
	for(int i = 0; i < 26; i++){
		if(tire[u][i]){
			DFS3(tire[u][i]);
			sum[u] += sum[tire[u][i]];
		}
	}
}
int ans = 0;
string anss;
int get_ans(int u, int k, int col){
	anss.push_back('a' + k); ans++;
	if(sum[u]) sum[u]--;
	if(col){
		if(cnt[u] && tag1[u] == 0){
			while(cnt[u]){
				anss.push_back('E');
				anss.push_back('T');
				ans += 2;
				cnt[u]--;
			}
		}
		if(cnt[u] && tag1[u]){
			while(cnt[u]){
				anss.push_back('E');
				ans++;
				cnt[u]--;
			}
		}
		for(int i = 0; i < 26; i++){
			int v = tire[u][i];
			if(v && tag2[v] && !vis[v]){
				vis[v] = 1;
				get_ans(v, i, 0);
			}
		}
		for(int i = 0; i < 26; i++){
			int v = tire[u][i];
			if(v && sum[v]){
				get_ans(v, i, 1);
				break;
			}
		}
		return sum[u];
	}else{
		if(cnt[u]){
			while(cnt[u]){
				anss.push_back('E');
				anss.push_back('T');
				ans += 2;
				cnt[u]--;
			}
		}
		for(int i = 0; i < 26; i++){
			int v = tire[u][i];
			if(v && !vis[v]){
				vis[v] = 1;
				get_ans(v, i, 0);
			}
		}
		anss.push_back('B');
		ans++;
		return sum[u];
	}
}
int main(){
	n = in();
	string s;
	for(int i = 1; i <= n; i++){
		cin >> s;
		insert(s);
	}
	for(int i = 0; i < 26; i++){
		if(tire[0][i]){
			p.clear();
			DFS1(tire[0][i]);
			DFS2(tire[0][i], tire[0][i]);
			sort(p.begin(), p.end());
			for(node t : p){
				int u = t.u, v = lst[t.u];
				if(!tag1[zon[u]]){
					if(2 * (dep[u] - dep[v] + 2) >= dep[u] + 1){
						tag1[u] += cnt[u];
					}else{
						tag2[v] = 1;
					}				
				}
	    	}
			DFS3(tire[0][i]);
			while(get_ans(tire[0][i], i, 1));
		}
	}
	out(ans); puts("");
	cout << anss;
	return 0;
}
```
