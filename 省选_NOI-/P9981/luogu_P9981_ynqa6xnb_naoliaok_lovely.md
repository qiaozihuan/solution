关于这是金组 T2，二分/三分模板是 T3 这事……  
谁组的题啊喂！！！

## 分析
首先不考虑字典序的问题，只考虑路径长度。这是一个 DAG 的 dp 基础题，按照拓扑排序的顺序进行 dp 转移即可。

恶心的地方在于字典序。我们不可能记录下整条路径，那么怎么求解最小字典序呢？  
首先思考这样一个问题：如果存的下，我们又怎么办呢？我们将问题抽象为如下模型：给定若干个字符串，每次要比较其中两个，问谁大谁小。我们都知道字符串直接比较的复杂度为 $O(len)$ 的，十分优秀。这里用到了字符串的好工具：**哈希**。我们首先对于每一个字符串的前缀，预处理出它的哈希数组。在比较的时候，直接二分 lcp（最长公共前缀），然后比较下一位即可。正确性显然，复杂度 $O(n\log n)$，可以接受。  

回到原问题，相信答案也已经呼之欲出了。我们不可能存下所有前缀的哈希，所以我们对于每一个起点处理出它倍增的位置和哈希值，再进行二分即可。

```
#include<bits/stdc++.h>
using namespace std;
#define u64 unsigned long long
#define LL long long

const int N = 2e5 + 10, M = 2 * N, P = 13331;
int n, m, du[N];
int len[N], to[N][20];
LL f[N];
u64 p[N], ha[N][20];

int h[N], ne[M], e[M], w[M], idx;
void add(int a, int b, int c)
{
	e[++idx] = b, w[idx] = c, ne[idx] = h[a], h[a] = idx;
}

int q[N], hh = 1, tt;
void topsort()
{
	for(int i = 1; i <= n; i++)
		if(!du[i]) q[++tt] = i;
	while(hh <= tt)
	{
		int t = q[hh++];
		for(int i = 1; 1 << i <= len[t]; i++)
			to[t][i] = to[to[t][i - 1]][i - 1], ha[t][i] = ha[t][i - 1] * p[1 << i - 1] + ha[to[t][i - 1]][i - 1];
			
		for(int i = h[t]; i; i = ne[i])
		{
			if(len[e[i]] <= len[t] + 1)
			{
				int j = e[i];
				if(len[j] < len[t] + 1)
					len[j] = len[t] + 1, f[j] = f[t] + w[i], to[j][0] = t, ha[j][0] = w[i];
				else
				{
					if(ha[j][0] != w[i])
					{
						if(ha[j][0] > w[i])
							f[j] = f[t] + w[i], to[j][0] = t, ha[j][0] = w[i];
					}
					else
					{
						int k = to[j][0], l = t;
						for(int j = 18; ~j; j--)
							if(1 << j <= len[k] && ha[k][j] == ha[l][j])
								k = to[k][j], l = to[l][j];
						if(ha[k][0] > ha[l][0])
							f[j] = f[t] + w[i], to[j][0] = t, ha[j][0] = w[i];
					}
				}
			}
			if(!--du[e[i]]) q[++tt] = e[i];
		}
	}
}

int main()
{
	cin >> n >> m;
	for(int i = 1, a, b, c; i <= m; i++)
		scanf("%d%d%d", &a, &b, &c), add(b, a, c), du[a]++;
	p[0] = 1;
	for(int i = 1; i <= n; i++) p[i] = p[i - 1] * P;
	topsort();
	
	for(int i = 1; i <= n; i++)
		printf("%d %lld\n", len[i], f[i]);
	return 0;
}
```
