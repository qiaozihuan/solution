设 $f_{i,x,y}$ 表示选了 $i$ 条线段，最后一条右端点为 $x$，倒数第二条右端点为 $y$。

$i \le 2$ 的初始状态暴力计算，只考虑 $i \ge 3$ 的 $f_{i,x,y}$ 怎么转移。

如果 $x$ 对应线段包含 $y$，枚举 $y$ 对应线段 $(L,y)$，从 $f_{i-1,x,z} (z < L)$ 转移；否则，枚举  $x$ 对应线段 $(L,x)$，从 $f_{i-1,y,z} (z < L)$ 转移。

前缀和优化，时间复杂度 $O(nmk)$。

```cpp
#include"segment.h"
#include<bits/stdc++.h>
using namespace std;
const int M=998244353;
void init(int c, int t) {
	return;
}
int f[1005][1005],s[1005][1005];
vector<int> ans,seg[1005];
vector<int> segment(int n, int m, int k, vector<int> l, vector<int> r) {
	for(int i=1; i<=m; i++) seg[i].clear();
	for(int i=0; i<n; i++) seg[r[i]].push_back(l[i]);
	ans.clear(), ans.resize(k+1), ans[0]=0, ans[1]=n;
	memset(f,0,sizeof f);
	for(int i=0; i<n; i++)
		for(int j=0; j<i; j++)
			if(r[i]>=l[j] && l[i]<=r[j])
				f[max(r[i],r[j])][min(r[i],r[j])]++, ans[2]++;
	for(int i=3; i<=k; i++) {
		for(int j=1; j<=m; j++)
			for(int p=1; p<=j; p++)
				s[j][p]=(s[j][p-1]+f[j][p])%M;
		for(int j=1; j<=m; j++) {
			for(int p=1; p<=j; p++) {
				f[j][p]=0;
				if(j!=p) {
					for(auto L:seg[j]) if(L<=p) f[j][p]=(f[j][p]+s[p][L-1])%M;
				}
				for(auto L:seg[p]) f[j][p]=(f[j][p]+s[j][L-1])%M;
				ans[i]=(ans[i]+f[j][p])%M;
			}
		}
	}
	return ans;
}
```
