史诗级好题，真的不知道这个 Trick 怎么想到。

最短路具有以下性质：不走回头路。所以我们只需要求出来起点到每个点的最短路就行了。

不难想到操作相当于可以把一个人空降到相邻的 $n\times n$ 的矩形中的某一位置，我们可以直接上 01 BFS。

吗？

不行，因为这样时间复杂度吃不消，我们需要找个转换来代替“空降到相邻的 $n\times n$ 的矩形中的某一位置”的操作。

这里很天才的想法是，在接下来的 $n$ 次操作中，我们的走法可以从四联通变成八联通。

原理是：

- 切比雪夫距离等价于可以八连通地走。
- 然后某个方向切比雪夫距离在 $n$ 之内的点相当于一个 $n\times n$ 的正方形的范围。
- 所以跳到一个 $n\times n$ 的正方形的范围中的某一点就相当于可以八连通走 $n$ 步啦！

捋清楚这件事之后我们考虑怎么维护，还是用 01 BFS，如果能直接走那必然是直接走的，否则我们考虑用一次操作。

这时我们的代价加一，同时记录一下“我接下来的 $n$ 步可以走八连通”。

如果对于当前点还存在可以走八连通的步数，咱们就走八连通就行了，同时步数减一。

注意到这样首先步数一定是单调的，而且在步数一样的时候“可以走八连通的步数”也是一样的，原因是走八连通不产生费用，所以当我们当前点是可以走八连通的点时所有点的步数肯定都是一样的。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int Dx[8]={0,0,1,-1,1,1,-1,-1};
const int Dy[8]={-1,1,0,0,1,-1,1,-1};
const int N=6e6+5;
vector<int>A[N],Vis[N];
int n,m,k,Sx,Sy,Ex,Ey;
inline bool In(int x,int y){return (1<=x&&x<=n&&1<=y&&y<=m);}
struct Node{int x,y,D,H;};
char C[N];
int main()
{
	scanf("%d%d%d%d%d%d%d",&n,&m,&k,&Sx,&Sy,&Ex,&Ey);
	for(int i=1;i<=n;i++)
	{
		scanf("%s",C+1);
		A[i].resize(m+5),Vis[i].resize(m+5);
		for(int j=1;j<=m;j++)A[i][j]=C[j]=='#';
	}
	deque<Node>Q;Q.push_back({Sx,Sy,0,0});
	while(!Q.empty())
	{
		Node t=Q.front();Q.pop_front();
		int x=t.x,y=t.y,D=t.D,H=t.H;
		if(Vis[x][y])continue;
		Vis[x][y]=1;
		if(x==Ex&&y==Ey)return printf("%d",D),0;
		if(H)
		{
			for(int i=0;i<8;i++)
			{
				int X=x+Dx[i],Y=y+Dy[i];
				if(In(X,Y)&&!Vis[X][Y])Q.push_back({X,Y,D,H-1});
			}
		}
		else
		{
			for(int i=0;i<4;i++)
			{
				int X=x+Dx[i],Y=y+Dy[i];
				if(In(X,Y)&&!Vis[X][Y])
				{
					if(A[X][Y])Q.push_back({X,Y,D+1,k-1});
					else Q.push_front({X,Y,D,0});
				}
			}
		}
	}
}
```
