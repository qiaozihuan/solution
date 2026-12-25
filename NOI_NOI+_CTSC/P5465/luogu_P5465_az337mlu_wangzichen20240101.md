思维含量比较大的一道题。

首先分析题意，可知点 $x$ 可以向左跳一步跳到的最远距离为 $l_x$。

考虑预处理 $x$ 跳 $i$ 步能到达的点。

而题目中 $n\le 3\times 10^5$，这样空间时间都会爆，可以用倍增来解决。

定义 $f_{i,j}$ 表示从 $i$ 跳 $2^j$ 步能到达的最左边的点，那么 $f_{i,0}$ 就是 $l_i$。

如何计算 $f_{i,j}$？联系倍增原理，可知：
$$
f_{i,j}=f_{f_{i,j-1},j-1}
$$
题目要求计算最短路径加和，且是区间查询，让我们想到了前缀和！

令 $g_{i,j}$ 表示从 $i$ 到达 $f_{i,j}$ 至 $i-1$ 所有点最短路径长度的加和，那么有：
$$
g_{i,j}=g_{i,j-1}+g_{f_{i,j-1},j-1}+2^{j-1}\times(f_{i,j-1}-f_{i,j})
$$
这里可能比较绕，画画图就明白了。

具体细节见代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int INF = 2e9;
const int N = 3e5 + 10;
const int LG = 20;
int n,Q,f[N][LG + 5],g[N][LG + 5],l[N];
inline int gcd(int x,int y){
	return y == 0 ? x : gcd(y,x % y);
} 
inline void init(){
	f[n + 1][0] = INF; 
	for(int i = n;i >= 2;--i){//一的左边没有点 
		f[i][0] = min(f[i + 1][0],l[i]);//预处理 f[][] 
		g[i][0] = i - f[i][0];//从 i-1 到 f[i][0] 都步数为 1 
	}
	for(int j = 1;j <= LG;++j){
		for(int i = (1 << j);i <= n;++i){
			f[i][j] = f[f[i][j - 1]][j - 1];
			g[i][j] = g[i][j - 1] + g[f[i][j - 1]][j - 1] + (1 << (j - 1)) * (f[i][j - 1] - f[i][j]);
		}
	}
}
inline int solve(int x,int s){
	if(s >= l[x]) return x - s;//一步久能到达
	int st = 1,ans = x - l[x];//跳的第一步，下一行也是 
	x = l[x]; 
	for(int i = LG;i >= 0;--i){
		if(f[x][i] >= s){//和求 LCA 相似，可以跳 
			ans += st * (x - f[x][i]) + g[x][i];
			//到达区间 [f[x][i],x]，走了 st 步。
			//更新
			x = f[x][i];
			st += (1 << i); 
		}
	}
	if(x > s){//还没跳好 
		ans += (st + 1) * (x - s);
	}
	return ans;
}
int main(){
	cin >> n;
	for(int i = 2;i <= n;++i){
		cin >> l[i];
	}
	init();
	cin >> Q;
	while(Q--){
		int l,r,x;
		cin >> l >> r >> x;
		int dis = solve(x,l) - solve(x,r + 1);
		int gcdd = gcd(dis,r - l + 1);
		printf("%d/%d\n",dis / gcdd,(r - l + 1) / gcdd);
	}
	return 0;
}
```
