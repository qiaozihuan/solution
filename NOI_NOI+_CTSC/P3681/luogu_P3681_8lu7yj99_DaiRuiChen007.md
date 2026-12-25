# P3681 题解

[Problem Link](https://www.luogu.com.cn/problem/P3681)

**题目大意**

> 给 $6\times 6$ 的一个网格，初始 $1\sim n$ 共 $n$ 个盘子乱序排列在 $(1,1)$ 上，每次操作你可以选定一个 $(i,j)$ 格子，把格子最顶端的任意个盘子移动到 $(i+1,j)/(i,j+1)$ 上。
>
> 请把 $1\sim n$ 移动到 $(6,6)$ 使得从下到上盘子标号递减。
>
> 数据范围：$n\le 4\times 10^4$。

**思路分析**

考虑 $f_{i,j}$ 表示 $i\times j$ 网格的最多能排序几个盘子，考虑归并，先盘子移动到其他所有格子 $(x,y)$，将 $f_{x,y}$ 个盘子升序排列，然后从其他所格子中归并，每次取最大值移动到 $(x,y)$ 上即可。

此时 $f(i,j)=\sum_{x=1}^i\sum_{y=1}^j[(x,y)\ne(i,j)]f_{x,y}$，但此时 $f_{6,6}\approx 2\times 10^4$。

注意到对于 $f_{1,2}/f_{2,1}$，我们可以通过整体移动 / 分开移动排序，因此 $f_{1,2}=f_{2,1}=2$，这样就能得到 $f_{6,6}\ge 4\times 10^4$。

输出方案就按归并的过程模拟即可。

总操作次数不超过 $10n$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
using namespace std;
vector <int> a[7][7];
int dp[7][7];
inline void R(int x,int y,int c) {
	printf("%d %d R %d\n",x,y,c);
	a[x][y+1].insert(a[x][y+1].end(),a[x][y].end()-c,a[x][y].end());
	a[x][y].erase(a[x][y].end()-c,a[x][y].end());
}
inline void D(int x,int y,int c) {
	printf("%d %d D %d\n",x,y,c);
	a[x+1][y].insert(a[x+1][y].end(),a[x][y].end()-c,a[x][y].end());
	a[x][y].erase(a[x][y].end()-c,a[x][y].end());
}
inline void opr(int sx,int sy,int tx,int ty,int c=1) {
	while(sx<tx) D(sx++,sy,c); while(sy<ty) R(sx,sy++,c);
}
inline void solve(int x,int y,int n,bool op) { //0:less, 1:greater
	auto cmp=[&](int x,int y) { return op?x<y:x>y; };
	if(n==1) return opr(1,1,x,y);
	if(n==2) {
		if(cmp(*prev(a[1][1].end(),2),*prev(a[1][1].end(),1))) opr(1,1,x,y),opr(1,1,x,y);
		else opr(1,1,x,y,2);
		return ;
	}
	auto chk=[&](auto i,auto j) { return cmp(a[i[0]][i[1]].back(),a[j[0]][j[1]].back()); };
	priority_queue <array<int,3>,vector<array<int,3>>,decltype(chk)> Q(chk); 
	int N=n;
	for(int i=1;i<=x;++i) {
		for(int j=1;j<=y;++j) if((i<x||j<y)&&(i>1||j>1)) {
			solve(i,j,min(dp[i][j],n),op^1);
			Q.push({i,j,min(dp[i][j],n)});
			if((n-=dp[i][j])<=0) goto Mg;
		}
	}
	Q.push({1,1,1});
	Mg:
	while(!Q.empty()) {
		auto u=Q.top(); Q.pop();
		opr(u[0],u[1],x,y);
		if(--u[2]) Q.push(u);
	}
}
signed main() {
	dp[1][1]=1,dp[1][2]=2,dp[2][1]=2;
	for(int i=1;i<=6;++i) for(int j=1;j<=6;++j) if(i+j>3) {
		for(int x=1;x<=i;++x) for(int y=1;y<=j;++y) if(x<i||y<j) dp[i][j]+=dp[x][y];
	}
	int n;
	scanf("%d",&n);
	a[1][1].resize(n);
	for(int &i:a[1][1]) scanf("%d",&i);
	solve(6,6,n,1);
	return 0;
}
```
