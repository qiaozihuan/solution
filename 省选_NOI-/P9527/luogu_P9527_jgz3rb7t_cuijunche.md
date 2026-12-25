**思路**
- 对于一个节点，如果$d=1$，那么我们可以通过如下方法优化。

- 我们把权值节点设置为 $0$ ,$1$ 两个不同的数组，$0$ 表示这个数本身的标记，而 $1$ 表示这个节点的儿子有多少标记。

- 很明显，能通过找到自己和父亲的值来很快计算出答案，也能利用这个来很快标记。类推一下，就可以得出算法。

- 简单来说，如果一个地方标记为距离为 $d$，则标记其 $d$ 的儿子和其 $d−1$ 的儿子，然后标记父亲 $d−1$，$d−2$ 的孩子，以此类推。

- 代码的时间复杂度是 $O(nd)$。

**代码**
```cpp
#include <iostream>
#include <vector>

const int N=214514,D=100;
int n,m,mod;
int a[N];
int tag[N][D],fa[N];
std::vector<int> e[N];

void dfs(int u,int f=0)
{
	fa[u]=f;
	for(int v:e[u])if(v!=f)dfs(v,u);
}

int main()
{
	scanf("%d %d",&n,&mod);
	int u,v;
	for(int i=1;i<n;i++)
	{
		scanf("%d %d",&u,&v);
		e[u].push_back(v);
		e[v].push_back(u);
	}
	dfs(1);
	for(int i=1;i<=n;i++)scanf("%d",a+i);
	for(int i=1;i<=n;i++)for(int j=0;j<=40;j++)tag[i][j]=1;
	scanf("%d",&m);
	int o,x,d,w;
	while(m--)
	{
		scanf("%d %d",&o,&x);
		if(o==1)
		{
			scanf("%d %d",&d,&w);
			while(d>=0&&x)
			{
				tag[x][d]=1ll*tag[x][d]*w%mod;
				if(d>=1)tag[x][d-1]=1ll*tag[x][d-1]*w%mod;
				if(x==1) // 根节点要特判，因为根节点没有祖先抵消
				{
					for(int i=0;i<=d-2;i++)tag[1][i]=1ll*tag[1][i]*w%mod;
					break;
				}
				x=fa[x];
				d--;
			}
		}
		else
		{
			int ans=a[x];
			for(d=0;d<=40;d++) // 跳父亲累乘 tag
			{
				if(!x)break;
				ans=1ll*ans*tag[x][d]%mod;
				x=fa[x];
			}
			printf("%d\n",ans);
		}
	}
	return 0;
}

```
