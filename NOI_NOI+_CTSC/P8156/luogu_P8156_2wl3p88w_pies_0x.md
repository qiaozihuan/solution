# P8156 「PMOI-5」奇怪的方程 题解

本题其实很简单，下位蓝吧。

---

首先应该能看出是个矩阵，方程就是每行每列的和必须是多少多少。

当我们增加第 $i$ 行第 $j$ 列的数时，相当于给第 $i$ 行和第 $j$ 列各自的和增加了那个数，减去同理。

可以看作所有行或列就是题目要求的目标值，第 $i$ 行第 $j$ 列增加时则为给第 $i$ 行和第 $j$ 列减去，我们要通过上面的方法使所有行或列变为 $0$。

我们将所有的列都变为 $0$ 再说。

此时有一种类似“转移”的重要策略。对于第 $i$ 行第 $j$ 列，我们要让第 $i$ 行的值全部跑到第 $j$ 列，就是这样：

```cpp
ans[i][j] += A[i];
B[j] -= A[i];
A[i] -= A[i];
// A, B 不要和题目中的混淆了
```

很好理解吧，矩阵第 $i$ 行 $j$ 列增加 $A_{i}$，就是第 $i$ 行和第 $j$ 列都减少 $A_{i}$。

此时，把一个非 $0$ 的行变为 $0$，就是将其值转移到一个列，再转移到另一个行。显然是一个行减 $x$，另一个行加 $x$。

$m=0$ 会了吧，第一行转移到第二行，第二行转移到第三行，到最后一行非 $0$ 就是无解。

$m>0$ 就是限制了部分行列之间不允许转移，因为矩阵相应位置不允许改变。但你每一个连通块用相同的第一个转移到第二个，第二个转移到第三个的方法还是通用的啊。

---

首先我们将每个连通块的值集中在哪个行都是可以的，其次我们使用同减转移，并将列和行平等对待。我们以那个集中点为根建树，从叶子到根传递。列为叶子？列到行和行到列显然是一样的效果啊。

同时，不必实现列先全部变为 $0$ 的操作，可以认为你先变为 $0$ 再用相反操作变回去。

这样我们的代码就会简单很多。

```cpp
// 行 1~n, 列 n+1~2n
#include<cstdio>
#include<algorithm>
#include<vector>
using namespace std;

#define N 2005
#define cg(x) ((x)<=n?a[x]:b[(x)-n])
#define ch(x) ((x)<=n?(x):(x)-n)
#define int long long

long st,ed,maxtm;
namespace code
{
	int n,m;
	int a[N],b[N];
	vector<int> tree[N<<1];
	bool vis[N<<1][N<<1];
	int ans[N][N];
	
	bool vis2[N<<1];
	inline void dfs(int u)
	{
		vis2[u]=1;
		for(int v:tree[u])
			if(!vis2[v])
			{
				dfs(v);
				if(u<=n) ans[u][v-n]=cg(v);
				else ans[v][u-n]=cg(v);
				cg(u)-=cg(v);
				cg(v)=0;
			}
	}
	
	signed main()
	{
		int tt;
		scanf("%lld",&tt);
		while(tt--)
		{
			scanf("%lld%lld",&n,&m);
			
			for(int i=1;i<=n;++i)
				for(int j=1;j<=n;++j)
					ans[i][j]=0;
			for(int i=1;i<=n<<1;++i)
				for(int j=1;j<=n<<1;++j)
					vis[i][j]=0;
			for(int i=1;i<=n<<1;++i)
				vis2[i]=0;
			for(int i=1;i<=n<<1;++i)
				tree[i].clear();
			
			for(int i=1;i<=n;++i)
				scanf("%lld",&a[i]);
			for(int i=1;i<=n;++i)
				scanf("%lld",&b[i]);
			while(m--)
			{
				int x,y,z,t;
				scanf("%lld%lld",&t,&z);
				x=(t-1)/n+1,y=(t-1)%n+1;
				vis[x][y+n]=1;
                vis[y+n][x]=1;
				ans[x][y]=z;
				a[x]-=z;
				b[y]-=z;
			}
			for(int i=1;i<=n;++i)
				for(int j=n+1;j<=n<<1;++j) // 只能行与列连边
					if(!vis[i][j])
						tree[i].push_back(j),
						tree[j].push_back(i);
			bool nosls=0;
			for(int i=1;i<=n;++i)
				if(!vis2[i])
				{
					dfs(i);
					if(cg(i))
					{
						nosls=1;
						break;
					}
				}
			for(int i=n+1;i<=n<<1;++i)
				if(!vis2[i]&&cg(i))
				{
					nosls=1;
					break;
				}
			if(nosls)
				puts("No Solution");
			else
			{
				puts("OK");
				for(int i=1;i<=n;++i)
					for(int j=1;j<=n;++j)
						printf("%lld%c",ans[i][j]," \n"[i==n&&j==n]);
			}
		}
		return 0;
	}
}

signed main()
{
	code::main();
	return 0;
}
```
