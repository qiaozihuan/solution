# Solution

注意到答案显然等于 $n^2 - \sum_{i=2}^n \text{LCS}(column_{i-1},column_i)$（显然考察每一列，其格子会自下而上按顺序删掉。我们需要尽可能利用上一列已有的成果。）

问题转化为怎么求两个序列的 $\rm LCS$。如果你做过[这道题](https://www.luogu.com.cn/problem/P1439)，那么很容易想把这道题转化为 $\rm LIS$ 问题。

不是排列怎么办？假设我们处理序列 $a$ 和 $b$，$v$ 在 $b$ 中出现的集合为 $S_v$。那么我们按顺序将 $S_{a_i}$ 中元素**倒序排列**，拼接在一起。此时求 $\rm LIS$ 显然正确。

这样做的总复杂度为 $\sum_{i=1}^n \sum_{j=2}^n cnt_{i,j} cnt_{i,j-1}$，其中 $cnt_{i,j}$ 表示颜色 $i$ 在第 $j$ 列出现的次数。

保证了数据随机，而且 $\sum_{j} cnt_{i,j} = n$，所以我们相信它很小（数学太菜了没有一眼看出来证明方法）。

复杂度 $O(能过)$。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1000+10;
int n,ans,a[MAXN][MAXN],tr[MAXN];
vector<int> occ[MAXN];
void update(int pos,int v) {while(pos<=n) tr[pos]=max(tr[pos],v),pos+=pos&-pos;return ;}
int query(int pos) {int ans=0;while(pos) ans=max(ans,tr[pos]),pos-=pos&-pos;return ans;}
int solve(vector<int>& vc) {
	memset(tr,0,sizeof(tr));
	int ans=0;
	for(auto id:vc) {
		int v=query(id-1)+1;
		ans=max(ans,v),update(id,v);
	}
	return ans;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n;
	ffor(i,1,n) ffor(j,1,n) cin>>a[i][j];
	ans=n*n;
	ffor(j,2,n) {
		ffor(i,1,n) occ[i].clear();
		roff(i,n,1) occ[a[i][j]].push_back(i);
		vector<int> vc;
		ffor(i,1,n) for(auto id:occ[a[i][j-1]]) vc.push_back(id);
		ans-=solve(vc);
	}
	cout<<ans;
	return 0;
}
```
