# Solution

首先建出子序列自动机，再 $\text{DP}$ 一遍，求出从每个状态开始可以得到多少子序列，最后在子序列自动机上 $\text{dfs}$ 一遍，对于当前遍历到的状态，要求从这个状态开始能生成的字典序第 $k$ 的子序列，只需要从字符集最小的字符遍历到最大的字符，如果经过当前这个转移边后的状态的 $\text{DP}$ 值小于 $k$，就将 $k$ 减去这个值，否则说明子序列的下一个字符就为这个字符，继续递归即可，时间复杂度 $O(n\vert\Sigma\vert)$。

# Code
```c++
//when you use vector or deque,pay attention to the size of it.
//by OldDirverTree
#include<bits/stdc++.h>
//#include<atcoder/all>
#define P pair<int,int>
#define mid (l+r>>1)
using namespace std;
//using namespace atcoder;
const int N=1e6+1;
int n,m,nxt[N][26];
char s[N]; int f[N];

int read() {
	int x=0; bool f=true; char c=0;
	while (!isdigit(c) ) f&=(c!='-'),c=getchar();
	while (isdigit(c) ) x=(x<<3)+(x<<1)+(c&15),c=getchar();
	return f?x:-x;
}
int dfs(int u) {
	if (f[u]) return f[u]; f[u]=1;
	for (int i=0;i<26;i++) if (nxt[u][i])
	f[u]=min(f[u]+dfs(nxt[u][i]),m+1); return f[u];
}
void solve(int u) {
	m--; if (!m) return;
	for (int i=0;i<26;i++) if (nxt[u][i])
	if (m>f[nxt[u][i] ]) m-=f[nxt[u][i] ];
	else return putchar('a'+i),solve(nxt[u][i]);
}
main()
{
	n=read(),m=read()+1,scanf("%s",s+1);
	for (int i=n;i;i--) {
		for (int j=0;j<26;j++)
		nxt[i-1][j]=nxt[i][j];
		nxt[i-1][s[i]-'a']=i;
	}
	dfs(0),solve(0);
	return 0;
}
```
