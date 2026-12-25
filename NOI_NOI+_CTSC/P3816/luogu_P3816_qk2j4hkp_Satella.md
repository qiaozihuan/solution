出题人，是你输了。

我们拆贡献，利用 $\sum dep = \sum size$ 设计一个 dp：$f _ {j, 0/1, i}$ 表示大小为 $i$、黑高度为 $j$、根节点的颜色为 $0/1$ 的答案，其中 $0$ 表示红色，$1$ 表示黑色。转移形如：

$$f _ {j, 0/1, i} \leftarrow f _ {j - 0/1, 0/1, u} + f _ {j - 0/1, 0/1, i - 1 - u} + i$$

具体可以细推，应该不难。

黑高度显然是 $\log$ 级别，这样看上去是 $\text O (n ^ 2 \log n)$ 的。

~~想到这里打一个决策的表应该不难~~但如果您是常数仙人，会发现这个 dp 其实跑不满：

- 对于一对 $(i, j)$，合法的 $u$ 的取值不会太多。

于是可以维护 $[l _ {0 / 1, j}, r _ {0 / 1, j}]$，表示黑高度为 $j$、根节点的颜色为 $0 / 1$ 时，满足 $f _ {j, 0/1, i} \neq -\infty$ 的 $i$ 的取值范围。转移时只枚举 $u$ 和 $i - 1 - u$ 都在范围内的 $u$，这样 $n = 30000$ 时转移数只有区区 4.6e9，常数足够小即可通过。

注意：为了访问连续，dp 数组的 $i$ 一定要放在最后一维！！！否则你的程序会轻松 T 飞。

```cpp
#include<cstdio>
#include<cstring>
#include<vector>
#define N 30005
#define K 30
using namespace std;

constexpr int k=25;
inline void getmx(int &x,int y) {x=max(x,y);}
int n,f[K][2][N];
int l0[K],r0[K],l1[K],r1[K];
vector<int> qry;
void solve(int n) {
	for(int i=0;i<=k;i++) l0[i]=l1[i]=n+1,r0[0]=r1[0]=-1;
	memset(f,0xc0,sizeof(f));
	f[0][0][0]=f[0][1][0]=0,l0[0]=r0[0]=l1[0]=r1[0]=0;
	for(int i=1;i<=n;i++) {
		for(int j=1;j<=k;j++) {
			for(int u=max(l0[j-1],i-1-r0[j-1]);u<=min(r0[j-1],i-1-l0[j-1]);u++) {
				getmx(f[j][1][i],f[j-1][0][u]+f[j-1][0][i-1-u]+i);
			}
			if(f[j][1][i]>=0) {
				l1[j]=min(l1[j],i),r1[j]=max(r1[j],i);
				getmx(f[j][0][i],f[j][1][i]);
			}
		}
		for(int j=0;j<=k;j++) {
			for(int u=max(l1[j],i-1-r1[j]);u<=min(r1[j],i-1-l1[j]);u++) {
				getmx(f[j][0][i],f[j][1][u]+f[j][1][i-1-u]+i);
			}
			if(f[j][0][i]>=0) {
				l0[j]=min(l0[j],i),r0[j]=max(r0[j],i);
			}
		}
	}
}
int main() {
	int maxn=0;
	while(scanf("%d",&n),n) {
		maxn=max(maxn,n),qry.push_back(n);
	}
	solve(maxn);
	for(auto n:qry) {
		int res=-1;
		for(int i=0;i<=k;i++) getmx(res,f[i][0][n]);
		printf("%d\n",res);
	}
	puts("0");
	return 0;
}
```

峰值用时：$\texttt {600ms}$
