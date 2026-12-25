**想学习本题 SAM 正确姿势的快来呀！**

## 简要题意

$T$ 组数据，每组数据给出两个字符串 $S,S_0$。你需要求出 $S$ 中有多少个长度为 $|S_0|$ 的子串 $T$，使得 $S_0,T$ 仅有至多三个位置不同。

$1\leq |S_0|\leq |S|\leq 10^5,1\leq T\leq 10$，$S,S_0$ 均只包含 ATCG 四种字符。

## 思路

以下我们称可以计入本题答案的子串 $T$，称为合法的子串。

由于合法的子串的上界仅为 $|S|-|S_0|+1$，不是很大，我们可以枚举。然后我们找到这个子串 $T$ 和 $S_0$ 的 LCF（最长公共后缀，下同）。

假如 LCF 长度就是 $|T|$，那么就是没有位置是不同的，可以计入答案。否则我们可以将 LCF 和 LCF 左侧第一个字符（表示不同的一个字符）删掉（其实就是排除出区间），重复上述过程四次（因为需要检查存在零个、一个、两个、三个不同位置，共四种可能）。

如何求 LCF，我们将 $S,S_0$ 拼起来，中间用一个特殊字符分隔（似乎也可以没有）。建出 SAM。

在 SAM 上，两个字符串的 LCF 就是 parent 树上的 LCA，这个我们可以树剖。现在的问题就是，如何查询字符串中一段子串在 SAM 上的对应节点？

我们可以利用树剖结构。由于 parent 树上一条从一个节点到根节点的链，长度单调递减且为后缀关系。我们从右端点为区间的前缀所在节点（这个可以在构建 SAM 的时候记录一下）开始，跳重链，跳到一个重链有答案的就在里面二分。

当然你用倍增也行。

然后这道题实际上就做完了。时间复杂度 $O(Tn\log n)$，其中 $n=|S| + |S_0|$。


## 代码

注意一些 corner case（比如说包含根节点的重链）。如果你 TLE 了，可能不是复杂度的问题也不是常数问题，而是数组越界了。在 Windows 上可能看不出来，可以在 Linux 中加上编译参数 `-fsanitize=undefined,address` 调试，具体请参考往期日报。

```cpp
#include <bits/stdc++.h>
#define link __ytxy_ak_ioi
#define clr(x) memset((x), 0, sizeof((x)))
using namespace std;

const int N = 2e5 + 5, M = 5;

int trans[N << 1][M], link[N << 1], len[N << 1], cur, tot,  endps[N << 1];

void extend(int c, int tt){
	int x=cur;cur=(++tot);len[cur]=len[x]+1;endps[tt] = cur;
	for(;(~x)&&(!trans[x][c]);x=link[x]) trans[x][c] = cur;
	if(!(~x)){link[cur]=0;return;}
	int y=trans[x][c];
	if(len[y]==len[x]+1){link[cur]=y;return;}
	int u=(++tot),d=y;
	link[u]=link[y];link[d]=link[cur]=u;len[u]=len[x]+1;
	for(int i=0;i<=4;i++) trans[u][i] = trans[d][i];
	for(;(~x)&&(trans[x][c]==y);x=link[x]) trans[x][c] = u;
}

int son[N << 1], rev[N << 1], seg[N << 1], top[N << 1], sgtt = 1, dep[N << 1];
vector<int> ptr[N << 1];

struct edge{
	int nxt, to;
} g[N << 1];
int head[N << 1], ec;

void add(int u, int v){
	g[++ec].nxt=head[u];
	g[ec].to=v;
	head[u]=ec;
}

int dfs1(int u){
	int szt = 1, tmp = 0;
	if(ptr[u].empty()) son[u] = 0;
	for(int i=head[u];~i;i=g[i].nxt){
		int v = g[i].to;
		dep[v] = dep[u] + 1;
		int szv = dfs1(v);
		szt += szv;
		if(tmp < szv){
			tmp = szv;
			son[u] = v;
		}
	}
	return szt;
}

void dfs2(int u){
	if(son[u]){
		top[son[u]] = top[u];
		seg[son[u]] = ++sgtt;
		rev[sgtt] = son[u];
		dfs2(son[u]);
	}
	for(int i=head[u];~i;i=g[i].nxt){
		int v = g[i].to;
		if(son[u] == v) continue;
		top[v] = v;
		seg[v] = ++sgtt;
		rev[sgtt] = v;
		dfs2(v);
	}
}

int find(int l, int r){
	int u = endps[r];
	while(true){
		if(!top[u] || len[link[top[u]]] < (r - l + 1)){
			int L = seg[top[u]], R = seg[u];
			while(L <= R){
				int mid = (L + R) >> 1;
                if(!(~link[rev[mid]])){
                    L = mid + 1;
                    continue;
                }
				if(len[link[rev[mid]]] < (r - l + 1)) L = mid + 1;
				else R = mid - 1;
			}
			L--;
			return rev[L];
		}
		u = link[top[u]];
	}
}

int lca(int u, int v){
	while(top[u]!=top[v]){
		if(dep[top[u]] < dep[top[v]]) swap(u, v);
		u = link[top[u]];
	}
	return len[u] < len[v] ? u : v;
}

int lcf(int l, int r, int L, int R){
	return len[lca(find(l, r), find(L , R))];
}

int turn(char ch){
	if(ch == 'A') return 1;
	if(ch == 'T') return 2;
	if(ch == 'C') return 3;
	if(ch == 'G') return 4;
	return 0;
}

void solve(){
	string s, s0, s2;
	cin >> s0 >> s;
	s2 = s0 + '$' + s;
	int ytxy = 0, n = s0.size(), m = s.size(), k = s2.size();link[0] = -1;
	for(unsigned i=0;i<k;i++) extend(turn(s2[i]), ++ytxy);
	fill(head, head + tot + 1, -1);
	for(int i=1;i<=tot;i++) add(link[i], i);
	seg[0] = dep[0] = 1;top[0] = len[0] = 0;
	dfs1(0);dfs2(0);
	ytxy = 0;
	// cout << (n - m + 1) << '\n';
	for(int i=1;i<=(n - m + 1);i++){
		int r1 = i + m - 1, r2 = k;bool flag = 0;
		for(int j=1;j<=3;j++){
			int ret = lcf(i, r1, k - m + 1, r2);
			if(ret == (r1 - i + 1)){
				ytxy++;
				flag = 1;
				break;
			}
			r1 -= (ret + 1);r2 -= (ret + 1);
		}
		if(!flag && find(i, r1) == find(k - m + 1, r2)) ytxy++;
	}
	cout << ytxy << '\n';
}

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	int t;cin>>t;
	while(t--){
		solve();
		for(int i=0;i<=tot;i++){
			link[i] = len[i] = trans[i][0] = trans[i][1] = trans[i][2] = trans[i][3] = trans[i][4] = 0;
			g[i].nxt = g[i].to = 0;
		}
		sgtt = 1;cur = tot = ec = 0;
	}
	return 0;
}
```
