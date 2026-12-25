# P5036 随机生成树 

题目就是让我们求连通块最多有几个，所以我们可以用 `kruskal`。

我们老师说 `kruskal` 的排序是难点（事实就是如此）。

按题意写就行了，先排序边权，然后比较起点与终点，最后比较和。

权值计算也很简单，如果 $c_i=c_j$ 就减去 $1$ 个连通块，否则就是 $1$。

然后用调和级数初始化连边。

code：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e6+5;
struct Edge{int u,v,w;}edge[100000005];
int n,a[N],c[N],cnt=0;
int find(int x){return a[x]==x?x:a[x]=find(a[x]);}
void kruskal(){for(int i=1;i<=cnt;i++) if(find(edge[i].u)!=find(edge[i].v)) cout<<edge[i].u<<' '<<edge[i].v<<'\n',a[find(edge[i].v)]=find(edge[i].u);}
bool cmp(Edge x,Edge y){return x.w!=y.w?x.w>y.w:x.u+x.v==y.u+y.v?x.u<y.u:x.u+x.v<y.u+y.v;}
int main()
{
	cin>>n;
	for(int i=1;i<=n+1;i++) a[i]=i;
	for(int i=1;i<=n;i++) cin>>c[i];
	for(int i=1;i<=n;i++)
	{
		for(int j=i*2;j<=n;j+=i)
		{
			edge[++cnt].u=i,edge[cnt].v=j;
			edge[cnt].w=c[i]==c[j]?-1:1;					
		}		
	}
	sort(edge+1,edge+cnt+1,cmp);
	kruskal();
	return 0;
} 
```

最后，不要被难度吓到了，因为这题没有紫的难度，推荐篮。
