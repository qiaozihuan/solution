注意到，每个人不愿意同队的人之间，是不能分在一队的。

又因为一共只有两队，那么我们可以考虑二分图。

所以我们可以考虑在不愿意同队的人之间建边（注意，要建双向边。因为愿意同队是单向的，但是不愿意同队是双向的）。

那么我们可以建立一张二分图，判定是否能够建立一张合适的二分图。如果不可以，就输出无解。

那么对于有解的情况下，我们可以将这道题转换为：一共有若干组数字，每一组数字有两个，然后我们可以选择将一个数字加到 $A$，另一个数字加到 $B$ 上。最终，我们要求 $A$ 和 $B$ 的差最小。

所以这转化成了一个 DP 问题。

那么我们可以设置一个状态 $f_{i, j}$ 代表前 $i$ 组数字能不能构成差值为 $j$ 的 $A$ 与 $B$ 之差。

不妨设当前这一组数字分别为 $\mathit{cnt}_0$ 和 $\mathit{cnt}_1$。

那么对于一个 $f_{i, j}$，我们发现如果 $f_{i - 1, j - \mathit{cnt}_0 + \mathit{cnt}_1}$ 或者 $f_{i - 1, j + \mathit{cnt}_0 - \mathit{cnt}_1}$ 中只要有一个是可以达成的，$f_{i, j}$ 也可以达成。

那么最后我们的差从小到大判断即可。

上代码。

```cpp
#include <iostream>
#include <string.h> 
#include <cstdio>
#include <vector>
using namespace std;
const int maxn = 2005;
int n;
vector<int> g[maxn];
int col[maxn], vst[maxn];
int cnt[maxn << 1], nw = 3;
int dp[maxn << 1][maxn << 1];
inline void dfs(int x, int fa, int clr){
//	printf("x:%d, fa:%d, clr:%d, nw:%d\n", x, fa, clr, col[x]);
	if(col[x] == clr || !col[x]) col[x] = clr;
	else if(col[x] == nw - clr){
		cout << "No solution\n";
		exit(0);
	}
	if(vst[x]) return;
	vst[x] = 1;
	
	for(int v : g[x]){
		if(v == fa) continue;
		dfs(v, x, nw - clr);
	}
}
int main(){
	cin >> n;
	for(int i = 1; i <= n; i++){
		for(int j = 1; j <= n; j++) vst[j] = 0;
		int x; cin >> x;
		while(x != 0){
			vst[x] = 1;
			cin >> x;
		}
		vst[i] = 1;
		
		for(int j = 1; j <= n; j++){
			if(!vst[j]) g[i].push_back(j), g[j].push_back(i);
		}
	}
	
	memset(vst, 0, sizeof(vst));
	for(int i = 1; i <= n; i++){
		if(!col[i]) dfs(i, 0, nw / 2), nw += 4;
	}
	
	for(int i = 1; i <= n; i++) cnt[col[i]]++;
	
	dp[0][2000] = 1;
	for(int i = 1; i <= nw / 2; i++){
		for(int j = -2000; j <= 2000; j++){
			if(j - cnt[i * 2 - 1] + cnt[i * 2] + 2000 >= 0 && j - cnt[i * 2 - 1] + cnt[i * 2] + 2000 <= 4000) dp[i][j + 2000] |= (dp[i - 1][j - cnt[i * 2 - 1] + cnt[i * 2] + 2000]);
			if(j + cnt[i * 2 - 1] - cnt[i * 2] + 2000 >= 0 && j + cnt[i * 2 - 1] - cnt[i * 2] + 2000 <= 4000) dp[i][j + 2000] |= (dp[i - 1][j + cnt[i * 2 - 1] - cnt[i * 2] + 2000]);
		}
	}
	
	for(int i = 0; i <= 2000; i++){
		if(dp[nw / 2][2000 - i] == 1 || dp[nw / 2][2000 + i] == 1){
			cout << (n - i) / 2 << ' ' << (n + i) / 2 << '\n';
			return 0;
		}
	}
	cout << "No solution\n";
	return 0;
}
#include <iostream>
#include <string.h> 
#include <cstdio>
#include <vector>
using namespace std;
const int maxn = 2005;
int n;
vector<int> g[maxn];
int col[maxn], vst[maxn];
int cnt[maxn << 1], nw = 3;
int dp[maxn << 1][maxn << 1];
inline void dfs(int x, int fa, int clr){
//	printf("x:%d, fa:%d, clr:%d, nw:%d\n", x, fa, clr, col[x]);
	if(col[x] == clr || !col[x]) col[x] = clr;
	else if(col[x] == nw - clr){
		cout << "No solution\n";
		exit(0);
	}
	if(vst[x]) return;
	vst[x] = 1;
	
	for(int v : g[x]){
		if(v == fa) continue;
		dfs(v, x, nw - clr);
	}
}
int main(){
	cin >> n;
	for(int i = 1; i <= n; i++){
		for(int j = 1; j <= n; j++) vst[j] = 0;
		int x; cin >> x;
		while(x != 0){
			vst[x] = 1;
			cin >> x;
		}
		vst[i] = 1;
		
		for(int j = 1; j <= n; j++){
			if(!vst[j]) g[i].push_back(j), g[j].push_back(i);
		}
	}
	
	memset(vst, 0, sizeof(vst));
	for(int i = 1; i <= n; i++){
		if(!col[i]) dfs(i, 0, nw / 2), nw += 4;
	}
	
	for(int i = 1; i <= n; i++) cnt[col[i]]++;
	
	dp[0][2000] = 1;
	for(int i = 1; i <= nw / 2; i++){
		for(int j = -2000; j <= 2000; j++){
			if(j - cnt[i * 2 - 1] + cnt[i * 2] + 2000 >= 0 && j - cnt[i * 2 - 1] + cnt[i * 2] + 2000 <= 4000) dp[i][j + 2000] |= (dp[i - 1][j - cnt[i * 2 - 1] + cnt[i * 2] + 2000]);
			if(j + cnt[i * 2 - 1] - cnt[i * 2] + 2000 >= 0 && j + cnt[i * 2 - 1] - cnt[i * 2] + 2000 <= 4000) dp[i][j + 2000] |= (dp[i - 1][j + cnt[i * 2 - 1] - cnt[i * 2] + 2000]);
		}
	}
	
	for(int i = 0; i <= 2000; i++){
		if(dp[nw / 2][2000 - i] == 1 || dp[nw / 2][2000 + i] == 1){
			cout << (n - i) / 2 << ' ' << (n + i) / 2 << '\n';
			return 0;
		}
	}
	cout << "No solution\n";
	return 0;
}
```

PS：记得边界判断，小心下标 $< 0$。
