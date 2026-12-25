不需要平衡树，只需要最基本的拓扑排序即可。  

对于每个 $2 \times 2$ 的子矩形，形状显然由 $4$ 个角的大小关系组成，这启示我们尝试建图，让值小的点指向值大的点，最后拓扑排序就可以知道答案。

现在我们需要构造出来一张图，使得这张图是一个 dag，所以我们不妨先观察一下按照上文的定义每个子结构长什么样子（数字代表大小）：

![](https://cdn.luogu.com.cn/upload/image_hosting/sv197qgw.png)

我们发现，对于任意的一种子图，我们**一定能找到一对“平行边”（即方向相同的一对边，在上图以 $1$ 表示）**，这可以说明**一定存在一组解，使得每一行的值单调不降**。

那么我们可以先钦定每个点往自己的右侧的点连边，对于第一列的点再钦定其往自己下面的点连边。

然后我们只要根据子图的限制连相应的边就行了，可以手玩或打表发现不存在一种方案使得这张图连出一个环。

复杂度 $O(n^2)$ 量级，不知道为啥 $n$ 开 $500$。
### 代码
```
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
#define pb push_back

namespace kanade
{
	int read()
	{
		int ans=0,fs=1;
		char ch=getchar();
		while(ch<'0'||ch>'9')
		{
			if(ch=='-')fs=-1;
			ch=getchar();
		}
		while(ch>='0'&&ch<='9')
		{
			ans=ans*10+ch-'0';
			ch=getchar();
		}
		return ans*fs;
	}
	
	int A[2010][2010];
	
	struct edge
	{
		int to,ne;
	}e[2000010];
	int H[400010],ds[400010];
	int cnt=1;
	
	void add(int a,int b)
	{
		e[++cnt].to=b;
		e[cnt].ne=H[a];
		H[a]=cnt;
		ds[b]++;
	}
	
	int n,m;
	int D[400010],ANS[510][510];
	int g(int x,int y)
	{
		return (x-1)*m+y;
	}
	
	void P(int s,int o)
	{
		int y=(s-1)%m+1,x=(s-y)/m+1;
		ANS[x][y]=o; 
	}
	
	void topo()
	{
		int l=1,r=1;
		D[l]=1;
		while(l<=r)
		{
			int u=D[l];
			P(u,l),l++;
			for(int i=H[u];i;i=e[i].ne)
			{
				int v=e[i].to;
				ds[v]--;
				if(!ds[v])D[++r]=v;
			}
		}
	}
	
	char S[100010];

	int main()
	{
		n=read(),m=read();
		for(int i=1;i<n;i++)
		{
			scanf("%s",S+2);
			for(int j=2;j<=m;j++)
			{
				A[i][j]=S[j]-'0';
			}
		}
		for(int i=1;i<=n;i++)
		{
			for(int j=1;j<m;j++)
			{
				add(g(i,j),g(i,j+1));
			}
			if(i<n)add(g(i,1),g(i+1,1));
		}
		for(int i=1;i<n;i++)
		{
			int zt=0;
			for(int j=2;j<=m;j++)
			{
				if(A[i][j]==2)zt^=1;
				if(zt)add(g(i+1,j),g(i,j));
				else add(g(i,j),g(i+1,j));
				if(A[i][j]==1)
				{
					if(zt)add(g(i+1,j),g(i,j-1));
					else add(g(i,j),g(i+1,j-1));
				}
				if(A[i][j]==3)
				{
					if(zt)add(g(i,j-1),g(i+1,j));
					else add(g(i+1,j-1),g(i,j));
				}
				
			}
		}
		topo();
		for(int i=1;i<=n;i++)
		{
			for(int j=1;j<=m;j++)
			{
				cout<<ANS[i][j]<<' ';
			}
			cout<<'\n';
		} 
		return 0;
	}
}

int main()
{
	kanade::main();
	return 0;
}
```
