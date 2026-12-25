估计这个题在当年是很难的，但是现在看来就是个典中典题。

首先可以发现问题极其类似多模匹配，每次就是在末尾加一个字符看看是否配上了模式串。那么显然可以把 AC 自动机建出来。

令 $f_u$ 表示走到 AC 自动机上点 $u$ 的概率，那么如果有边 $u \rightarrow v$，走过去的概率为 $p$，$u$ 对 $v$ 的贡献就是 $pf_u$，显然把能走到 $v$ 每一个点的这一贡献加起来就能得到 $f_v$。

但是很显然这样有后效性的。转移明显会出现环，但是发现串的数量极少，串长也很短，显然 AC 自动机上的点是不会很多的。直接跑高消即可。记 $L=\sum l$，时间复杂度 $O(L^3)$。

统计就直接对 AC 自动机上每个点记录会配上哪个串，概率加起来就好了。

需要注意的点就是配上串之后不要再转移了。代码很好写，但是做这个题的时候没带草稿纸导致式子的实现很不优雅。

```cpp
#include<bits/stdc++.h>
#define double long double
using namespace std;
int n, l, m, p[15], q[15], las[15], cnt;
string s[15];
double a[1005][1005], x[1005], ans[1005];
bool vis[1005];
struct ACAM_node{
	int s[15], fail, siz, ed;
	ACAM_node(){
		memset(s, 0, sizeof s);
		fail = 0;
		siz = 0;
	}
};
struct ACAM{
	ACAM_node tr[2005];
	int ins(string s){
		int p = 0;
		for (char ch : s){
			if (!tr[p].s[ch - 64])
				tr[p].s[ch - 64] = ++cnt;
			p = tr[p].s[ch - 64];
		}
		tr[p].siz++;
		return p;
	}
	void build(){
		queue<int> Q;
		for (int i = 1; i <= m; i++)
			if (tr[0].s[i])
				Q.push(tr[0].s[i]);
		while (!Q.empty()){
			int u = Q.front();
			Q.pop();
			for (int i = 1; i <= m; i++){
				if (tr[u].s[i]){
					tr[tr[u].s[i]].fail = tr[tr[u].fail].s[i];
					Q.push(tr[u].s[i]);
				}else
					tr[u].s[i] = tr[tr[u].fail].s[i];
			}
		}
	}
	void ini(){
		for (int i = 1; i <= cnt; i++)
			if (tr[tr[i].fail].ed)
				tr[i].ed = 1;
	}
}acam;
void dfs(int u){
	if (vis[u] || acam.tr[u].ed)
		return;
	vis[u] = 1;
	double pt = 0;
	if (!u){
		for (int i = 1; i <= m; i++){
			if (acam.tr[u].s[i])
				pt += 1.0 * p[i] / q[i];
		}
	}
	for (int i = 1; i <= m; i++){
		int v = acam.tr[u].s[i];
		a[v][u] += 1.0 * p[i] / q[i];
		dfs(v);
	}
}
void gauss(int n){
	for (int i = 0; i <= n; i++){
		int r = i; 
		for (int j = i; j <= n; j++)
			if (fabs(a[j][i]) > fabs(a[r][i]))
				r = j;
		for (int j = 0; j <= n + 1; j++)
			swap(a[i][j], a[r][j]);
		for (int j = i + 1; j <= n; j++){
			double tmp = a[j][i] / a[i][i];
			for (int k = 0; k <= n + 1; k++)
				a[j][k] -= tmp * a[i][k];
		}
	}
	for (int i = n; ~i; i--){
		x[i] = a[i][n + 1];
		for (int j = i + 1; j <= n; j++)
			x[i] -= x[j] * a[i][j];
		x[i] /= a[i][i];
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin >> n >> l >> m;
	for (int i = 1; i <= m; i++)
		cin >> p[i] >> q[i];
	for (int i = 1; i <= n; i++){
		cin >> s[i];
		las[i] = acam.ins(s[i]);
		acam.tr[las[i]].ed = i;
	}
	acam.build();
	acam.ini();
	dfs(0);
	for (int i = 0; i <= cnt; i++)
		a[i][i] -= 1;
	a[0][cnt + 1] = -1;
	gauss(cnt);
	for (int i = 1; i <= cnt; i++)
		ans[acam.tr[i].ed] += x[i];
	for (int i = 1; i <= n; i++)
		cout << fixed << setprecision(2) << ans[i] << "\n";
	return 0;
}
```
