lyq 上课有这题，一说用增量法就想到了。

首先答案点数一定是 $n$。考虑先在目前路径中加入点 $i$，再陆续加入其他点（顺序都可以）。

加入的点，分为两种情况：

- 目前的路径上的边的颜色都一样，新加入的点直接在末尾加入即可。
- 目前的路径上的边的颜色不是都一样。假设两种颜色的边的交界点为 $x$，要加入的点是 $j$，那么 $(j,x)$ 一定与 $(a,x)$ 和 $(b,x)$ 中的一个颜色相同。如果 $(j,x)$ 和 $(a,x)$ 相同，那么可以将 $j$ 插入到 $x$ 和 $b$ 之间。另一种情况类似。

![](https://cdn.luogu.com.cn/upload/image_hosting/pg50a5dd.png)

那么这道题就解决了。

```cpp
#include<cstdio>
#include<cstring>
#define N 2010
using namespace std;
int n, w[N][N], nex[N], pre[N];
void ins(int a, int b, int x)
{
	nex[a] = x;
	pre[b] = x;
	pre[x] = a;
	nex[x] = b;
}
int main()
{
	scanf("%d", &n);
	for(int i = 1; i <= n; i++)
	{
		for(int j = 1; j < i; j++)
		{
			char c = getchar();
			while(c != 'R' && c != 'B')c = getchar();
			if(c == 'R')w[i][j] = w[j][i] = 1;
		}
	}
	for(int i = 1; i <= n; i++)
	{
		memset(nex, 0, sizeof nex);
		memset(pre, 0, sizeof pre);
		int x = i;
		for(int j = 1; j <= n; j++)
			if(j != i)
			{
				if(!nex[x]) ins(x, 0, j);
				else
				{
					int a = pre[x], b = nex[x];
					if(w[a][x] == w[x][j])ins(x, b, j);
					else ins(a, x, j);
					x = a;
				}
				while(nex[x] && (w[x][pre[x]] == w[x][nex[x]] || x == i))x = nex[x];
			}
		printf("%d\n", n);
		for(int k = i; k; k = nex[k])printf("%d ", k);
		printf("\n");
	}
	return 0;
}

```
