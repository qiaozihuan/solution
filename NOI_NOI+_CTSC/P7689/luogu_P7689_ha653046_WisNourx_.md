本题和 [[NOI2001] 炮兵阵地](https://www.luogu.com.cn/problem/P2704) 与 [AcWing 291 蒙德里安的梦想](https://www.acwing.com/problem/content/293/) 比较类似，算是两者的结合升级版，可以先去看看这两题，会对理解本题有帮助。

### 题目大意

给定一个 $N \times M$ 的网格图，有 $K$ 个地方不能放置，求最多能放下多少个 $2 \times 3$ 的矩形。

### 思路

由于有不能放置的格子，判定放置的条件可能太复杂，考虑状压 DP。

设 $f_{i, j}$ 表示前 $i$ 行状态为 $j$ 时的最大放置数。判定放置矩形只需要知道上两行的状态即可，故第一维可以滚动优化，只记录这一行与上一行的状态，用上一行来表示出上上行。

第二维的状态用三进制表示，对于每一位 $k$，$0$ 表示上一行和本行的第 $k$ 位都可放置，$1$ 表示本行的第 $k$ 位可放置，$2$ 表示上一行和本行的第 $k$ 位都不可放置。

三进制的状态转移一般使用 dfs 转移，即每列逐位填数判定。在 dfs 时以每个位置为左下角判断是否可以填充的矩形（注意横竖要分开计算）并与上一状态比较维护 $f$ 数组，最后统计最大值即可。

细节：注意三进制的转换和表示，dfs 时边界处理以及 $0, 1, 2$ 所代表的意义。

### Code
```cpp
#include<iostream>
#include<cstring>
#include<algorithm>
using namespace std;

char buf[1<<20], *p1=buf, *p2=buf;
#define getchar() (p1==p2&&(p2=buf+fread(p1=buf, 1, 1<<20, stdin), p1==p2)?EOF:*p1++)
template <typename T>
void read(T &x)
{
	x=0;int f=1;char c=getchar();
	while (!isdigit(c)) f=(c=='-')?-1:1, c=getchar();
	while (isdigit(c)) x=(x<<1)+(x<<3)+c-'0', c=getchar();
	x*=f;
}

typedef long long LL;
const int N=160, M=12;
int n, m, k, f[2][59060];
bool v[N][M];int pre[M], cur[M];
int fac[M]={1, 3, 9, 27, 81, 243, 729, 2187, 6561, 19683, 59049, 177147};

int three_to_ten(int tmp[])
{
	int res=0;
	for (int i=0;i<m;i++)
		res+=tmp[i]*fac[i];
	return res;
}

void ten_to_three(int tmp[], int x)
{
	for (int i=0;i<m;i++)
	{
		tmp[i]=x%3;
		x/=3;
	} 
}

void dfs(int now, int j, int last, int state)
{
	f[now][state]=max(f[now][state], last);
	if (j>=m) return ;
	if (j+1<m&&!pre[j]&&!pre[j+1]&&!cur[j]&&!cur[j+1])
	{
		cur[j]=cur[j+1]=2;
		dfs(now, j+2, last+1, three_to_ten(cur));
		cur[j]=cur[j+1]=0;
	}
	if (j+2<m&&!cur[j]&&!cur[j+1]&&!cur[j+2])
	{
		cur[j]=cur[j+1]=cur[j+2]=2;
		dfs(now, j+3, last+1, three_to_ten(cur));
		cur[j]=cur[j+1]=cur[j+2]=0;
	}
	dfs(now, j+1, last, state);
}

void solve()
{
	memset(pre, 0, sizeof pre);
	memset(cur, 0, sizeof cur);
	memset(f[0], -1, sizeof f[0]);
	for (int i=0;i<m;i++) pre[i]=v[1][i]?2:1;
	int tmp=three_to_ten(pre), now=0;
	f[now][tmp]=0;
	for (int i=2;i<=n;i++)
	{
		now^=1;
		memset(f[now], -1, sizeof f[now]);
		for (int j=0;j<fac[m];j++)
		{
			if (f[now^1][j]==-1) continue;
			ten_to_three(pre, j);
			for (int k=0;k<m;k++)
			{
				if (v[i][k]) cur[k]=2;
				else cur[k]=pre[k]?pre[k]-1:0;
			}
			tmp=three_to_ten(cur);
			dfs(now, 0, f[now^1][j], tmp);
		}
	} 
	int ans=0;
	for (int i=0;i<fac[m];i++) ans=max(ans, f[now][i]);
	printf("%d\n", ans);
}

int main()
{
	int T;read(T);
	while (T--)
	{
		memset(v, 0, sizeof v);
		read(n), read(m), read(k);
		for (int i=1;i<=k;i++)
		{
			int x, y;
			read(x), read(y);
			v[x][--y]=1;
		}
		solve();
	} 
	return 0;
}
```
