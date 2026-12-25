> 给定一棵树和若干限制，限制形如 $x_i$ 必须在 $y_i$ 前删掉，你需要在满足限制的情况下由外而内删掉这棵树。
> 
> 问多少个点可以成为最后一个被删的点。
> 
> $n\le 10^5$。

先说结论：找出一个合法点后以其为根，其所在的极大满足不作为 $x_i$ 的连通块（即不是限制的起点）就是答案为 $1$ 的部分。

找合法点可以用普通的拓扑排序思路（但每次要找树上度数最小的点，用 `std::set` 实现），也可以把两个图建在一起，每次把度数为 $1$ 的点加入队列。

来证明一下这个结论：

- 首先所有合法点不会有隔断，因为如果存在两个合法点满足 $a,b$ 不相邻，那么一定可以从 $a$ 删到 $b$，也一定可以从 $b$ 删到 $a$，所以路径内部没有任何限制，所以这之间任意一点的合法操作序列都可以用路径两端的两者的合法操作序列拼起来（可以手模一下）。

- 其次 $x_i$ 的子树不可能合法：保证根是最后一个删的所以 $x_i$ 的子树可以独立删掉，所以 $y_i$ 不可能在 $x_i$ 内，而这导致了如果不删掉 $x_i$，$x_i$ 子树外就一定删不干净，所以必须通过删掉 $x_i$ 子树的方式来删掉 $x_i$，所以 $x_i$ 和 $x_i$ 子树都是不合法的。

- 最后由于合法点的邻域无限制，所以可以先把外边删完再自由安排邻域删除的顺序，所以邻域均合法。

Code：

```cpp
// Problem: P5157 [USACO18DEC] The Cow Gathering P
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/P5157
// Memory Limit: 125 MB
// Time Limit: 1000 ms

#include<bits/stdc++.h>
#define pb emplace_back
#define F(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
using namespace std;
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char *p1,*p2,buf[1<<21];
int read() {
	int s=0,w=0;char ch=gc();
	while(ch<'0'||ch>'9') w|=(ch=='-'),ch=gc();
	while(ch>='0'&&ch<='9') s=(s<<3)+(s<<1)+(ch^48),ch=gc();
	return w?-s:s;
} const int N=1e5+5,M=N<<1;
int n,m,ans[N],d[N];vector<int> G[N],G2[N];
queue<int> q;
void df(int x,int fa) {
	if(G2[x].size()) return;
	ans[x]=1;
	for(int y:G[x]) if(y^fa) {
		df(y,x);
	}
}
int main() {
	n=read();m=read();
	if(n==1) return puts("1"),0;
	F(i,2,n) {
		int x=read(),y=read();
		G[x].pb(y);G[y].pb(x);d[x]++;d[y]++;
	} 
	F(i,1,m) {
		int x=read(),y=read();
		G2[x].pb(y);d[y]++;
	}
	df([](){
		F(x,1,n) d[x]==1&&(q.push(x),1);
		int cnt=0,x=-1;while(!q.empty()) {
			x=q.front();q.pop();++cnt;
			for(int y:G[x]) d[y]--,d[y]==1&&(q.push(y),1);
			for(int y:G2[x]) d[y]--,d[y]==1&&(q.push(y),1);
		} if(cnt<n) {
			F(i,1,n) printf("0\n");
			return exit(0),0;
		} return x;
	}(),0);
	F(i,1,n) printf("%d\n",ans[i]);
	return 0;
}
```
