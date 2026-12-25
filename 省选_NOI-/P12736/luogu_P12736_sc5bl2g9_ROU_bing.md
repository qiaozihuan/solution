从[双倍经验](https://www.luogu.com.cn/problem/P3295)过来的。

## 思路

纯暴力就是用并查集一个一个合并，这个还是很好想的。但是时间复杂度 $O(n^2\log n)$。

由于是区间合并加线性数据结构，很容易想到 ST 表的。如果你会 ST 表，那就试着用 ST 表优化并查集，时间复杂度 $O(n\log^2n)$~~，完结撒花~~。

定义并查集数组为 $fa_{i,j}$，表示以 $i$ 作为区间起点且区间长度为 $2^j$ 其父亲区间的区间起点。操作时与 ST 表一样，将整个区间分成若干个区间，由大到小进行合并。最后统计答案时，将所有大区间分开整合至小区间，统计 $fa_{i,0}=i$ 的个数即可。

## Code

```cpp
#include <bits/stdc++.h>
#define N 500000

using namespace std;

int n,m,a,b,l,ans;
int lg[N+2],fa[N+2][20];

int find(int x,int k){return fa[x][k]==x?x:fa[x][k]=find(fa[x][k],k);}
void update(int x,int y,int k){fa[find(x,k)][k]=find(y,k);}

int main(){
	scanf("%d%d",&n,&m);
	for(int i=2;i<=n;i++)	lg[i]=lg[i>>1]+1;
	for(int j=0;j<=lg[n];j++)
		for(int i=1;i<=n;i++)
			fa[i][j]=i;
	while(m--){
		scanf("%d%d%d",&a,&b,&l);
		for(int j=lg[n];l;j--)
			if((1<<j)<=l)
				update(a,b,j),a+=(1<<j),b+=(1<<j),l-=(1<<j);
	}
	for(int j=lg[n];j;j--)
		for(int i=1;i+(1<<j)-1<=n;i++)
			update(i,find(i,j),j-1),update(i+(1<<j-1),find(i,j)+(1<<j-1),j-1);
	for(int i=1;i<=n;i++)	ans+=(fa[i][0]==i);
	printf("%d",ans);
	return 0;
}
```
