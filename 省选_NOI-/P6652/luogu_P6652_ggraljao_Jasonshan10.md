发现删串可能不是特别好做，于是考虑从串 $s$ 不断加直至与串 $t$ 相等。

容易发现，每次加长度最大的可行串一定是最优的，于是定义 $f_{i,j}$ 表示一个串以 $i$ 结尾，另一个串以 $j$ 结尾的最长相等后缀，$g_{i,j}$ 表示一个串以 $i$ 开始，另一个串以 $j$ 开始的最长相等前缀。

转移是好做的，在转移 $f_{i,j}$ 的时候，我们只需要考虑 $t_i$ 是否和 $t_j$ 相等，从 $f_{i-1,j-1}$ 转移过来即可。$g$ 数组同样这么处理，时间复杂度是 $O(n^2)$ 的。

接着定义 $l_{i,j}$ 表示一个串以 $i$ 结尾，另外一个串的开头和结尾都在区间 $[i+1,j]$ 的最长可以匹配的串。$r_{i,j}$ 表示一个串以 $j$ 开头，另外一个串的开头和结尾都在区间 $[i,j-1]$ 的最长可以匹配的串。两个数组都默认 $i\le j$。

我们已经求出了 $f$ 数组和 $g$ 数组，求 $l,r$ 两个数组的时候只需要考虑固定一个位置，转移即可，具体来说：

$$
l_{i,j}=\max(l_{i,j-1},\min(j-i,f_{i,j}))
$$

$$
r_{i,j}=\max(r_{i+1,j},\min(j-i,f_{i,j}))
$$

所以说 $l,r$ 两个数组也可以在 $O(n^2)$ 的时间复杂度内完场转移。

最后即为统计答案，考虑多源 bfs，一开始将和 $s$ 串一模一样的 $t_{l,r}$ 入队。假设每次队列中取出的区间为 $[L,R]$，将 $[L-l_{L-1,R},R]$ 和 $[L,R+r_{L,R+1}]$ 两个区间入队即可。注意特判 $L=1$ 和 $R=n$ 两种情况。

因为区间总数是 $O(n^2)$ 的，所以这部分的时间复杂度也是 $O(n^2)$，总时间复杂度 $O(n^2)$。

以下是有点冗长的代码。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ll long long
const int MAXN=5e3+5;
char a[MAXN],b[MAXN];
int l[MAXN][MAXN],r[MAXN][MAXN];
int f[MAXN][MAXN],g[MAXN][MAXN],ans[MAXN][MAXN];
int n,m;
queue<pair<int,int> > q;
inline void solve(){
	for(int i=1;i<=n;++i){
		for(int j=1;j+i-1<=n;++j){
			if (a[j]==a[i+j-1]){
				f[j][i+j-1]=f[j-1][i+j-2]+1;
			}
			else f[j][i+j-1]=0;
		}	
	}
	for(int i=1;i<=n;++i){
		for(int j=i;j<=n;++j){
			l[i][j]=max(l[i][j-1],min(f[i][j],j-i));
		}
	}
}
inline void solve2(){
	for(int i=1;i<=n;++i){
		for(int j=n;j-i+1>=1;--j){
			if (a[j]==a[j-i+1]){
				g[j-i+1][j]=g[j-i+2][j+1]+1;
			}
			else g[j-i+1][j]=0;
		}	
	}
	for(int i=n;i>=1;--i){
		for(int j=i;j>=1;--j){
			r[j][i]=max(r[j+1][i],min(i-j,g[j][i]));
		}
	}
}
int main(){
	freopen("string.in","r",stdin);
	freopen("string.out","w",stdout);
	scanf("%s %s",a+1,b+1);
	n=strlen(a+1),m=strlen(b+1);
	solve();
	solve2();
	memset(ans,0x3f,sizeof(ans));
	for(int i=1;i+m-1<=n;++i){
		int flag=0;
		for(int s1=i,s2=1;s2<=m;++s1,++s2){
			if (a[s1]!=b[s2]){
				flag=1;
				break;
			}
		}
		if (flag==0){
			ans[i][i+m-1]=0;
			q.push({i,i+m-1});
		}
	}
	while (!q.empty()){
		pair<int,int> x=q.front();
		q.pop();
		int L=x.first,R=x.second;
		if (L!=1){
			int kl=l[L-1][R];
			if (ans[L-kl][R]>ans[L][R]+1){
				ans[L-kl][R]=ans[L][R]+1;
				q.push({L-kl,R});
			}
		}
		if (R!=n){
			int kr=r[L][R+1];
			if (ans[L][R+kr]>ans[L][R]+1){
				ans[L][R+kr]=ans[L][R]+1;
				q.push({L,R+kr});
			}
		}
	}
	if (ans[1][n]==0x3f3f3f3f) printf("-1\n");
	else printf("%d\n",ans[1][n]);
	return 0;
}
```
