2026.7.30 upd：修正了一处 typo 和数组大小。

赛时：这不是我们 [[SCOI2016] 萌萌哒](https://www.luogu.com.cn/problem/P3295) 吗？没想到都火出省了，转载请注明出处。

基于倍增并查集思想，设 $fa_{i,j}$ 表示 $[i,i+2^j]$ 与 $[fa_{i,j},fa_{i,j}+2^j]$ 完全相同，发现只需要合并 $\log n$ 次，在所有操作结束后将 $fa_{i,j}$ 下放到 $fa_{i,j-1}$，故总时间复杂度为 $\mathcal O((n+q)\log n\ \alpha(n))$。

有一个细节就是题目要求不同元素数量最多且答案字典序最小，所以我们在合并的时候将较大的下标的 $fa$ 设为较小的下标，并且在分配答案的时候贪心的将当前未出现的最小的正整数分配给当前第一个没有答案且 $fa$ 是自己的位置即可。

代码：
```cpp
#include <cmath>
#include <cstdio>
#include <iostream>
using namespace std;
const int maxn = 200005;
int ans[maxn], n, fa[maxn][18];
int find(int x, int k) {
	return fa[x][k] == x ? x : fa[x][k] = find(fa[x][k], k);
}
void merge(int x, int y, int k) {
	x = find(x, k), y = find(y, k);
	if(x<y)swap(x,y);
	if(x != y) fa[x][k] = y;
}
int main() {
	scanf("%d", &n);
	const int maxk = __lg(n);
	for(int i = 1; i <= n; ++i)
		for(int k = 0; k <= maxk; ++k)
			fa[i][k] = i;			
	for(int i = 1, l1, r1, l2, r2; i <= n; ++i) {
		int x;
		scanf("%d",&x);
		if(x){
			l1=1,r1=x,l2=i-x+1,r2=i;
			for(int k = maxk; ~k; --k)
				if(l1+(1<<k)-1 <= r1) merge(l2, l1, k), l1 += 1<<k, l2 += 1<<k;
		}
	}	
	for(int k = maxk; k; --k)
		for(int i = 1; i+(1<<k)-1 <= n; ++i) {
			int pos = find(i, k);
			merge(i, pos, k-1), merge(i+(1<<k-1), pos+(1<<k-1), k-1);
		}
	int cnt=0;
	for(int i = 1; i <= n; ++i){
		if(find(i,0) == i) ans[i]=++cnt;
		else ans[i]=ans[find(i,0)];
	}
	for(int i=1;i<=n;++i)printf("%d ",ans[i]);
	return 0;
}
```
