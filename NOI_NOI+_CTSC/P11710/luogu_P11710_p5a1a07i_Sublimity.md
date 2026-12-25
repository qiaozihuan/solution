考虑贪心，扫到一个 $2$ 的时候看看能不能找一对 $(1, 3)$ 使得一个在 $2$ 前面，一个在 $2$ 后面。

如果找到了的话就贪心匹配出一组 $(1, 2, 3)$ 或 $(3, 2, 1)$。

否则，如果这个 $2$ 后面同时存在 $1,3$，且这个 $2$ 前面有一组 $(1, 2, 3)$，那么我们可以拆开一组然后匹配两组。

$\color{red}{123}\color{blue}{231}$ $\to$ $\color{red}{12}\color{blue}{32}\color{red}{3}\color{blue}{1}$。形如这样。

做完这两个贪心策略即可通过本题，时间复杂度 $\mathcal{O}(n^2)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
void maximize(vector<int> A);
void answer(int i, int j, int k);
#define rep(i,a,b) for(int i=a;i<b;++i)
void maximize(vector<int> A) {
	int n = A.size();
	vector<int> vis(n), sol(n);
	vector<array<int, 2>> G(n);
	rep(i,0,n) if(A[i] == 2) {
		int id1 = -1, id3 = -1;
		rep(j,0,i) if(!vis[j]) {
			if(A[j] == 1) id1 = j;
			if(A[j] == 3) id3 = j;
		} 
		int f1 = -1, f3 = -1; bool flg = 0;
		rep(j,i + 1,n) if(!vis[j]) {
			if(A[j] == 1) {
				if(~id3) {
					G[i][0] = id3, G[i][1] = j;
					vis[id3] = vis[j] = 1; 
					flg = 1; break;
				}
				if(f1 == -1) f1 = j;
			}
			if(A[j] == 3) {
				if(~id1) {
					G[i][0] = id1, G[i][1] = j;
					vis[id1] = vis[j] = 1;
					flg = 1; break;
				}
				if(f3 == -1) f3 = j;
			}
		}
		if(flg) { sol[i] = 1; continue; }
		if(~f1 && ~f3) {
			rep(j,0,i - 1) if(sol[j] && G[j][1] < i) {
				vis[f1] = vis[f3] = 1;
				if(A[G[j][1]] == 3) swap(f3, G[j][1]); else swap(f1, G[j][1]);
				G[i][0] = min(f1, f3), G[i][1] = max(f1, f3);
				sol[i] = 1; break;
			}
		}
	}
	rep(i,0,n) if(sol[i]) answer(G[i][0], i, G[i][1]);
}
```
