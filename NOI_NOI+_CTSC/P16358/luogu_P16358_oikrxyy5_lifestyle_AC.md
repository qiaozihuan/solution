### [P16358 [BalticOI 2026] Island](https://www.luogu.com.cn/problem/P16358)

好题！

感觉很好理解，思路却十分巧妙。

感觉第一篇题解讲的很明白了（大佬太强了），我觉得我可以补充一下怎么通过特殊性质想到正解。（本人太弱了，单想想不到正解）。

### 思路：

思考题目的第三个特殊性质和第四个特殊性质。

对于第三个：

- 没有一个 $2\times 2$ 的格子全都是陆地，那么大概的图像是这样的（因为还要保证海洋联通）：

![1.png](https://cdn.luogu.com.cn/upload/image_hosting/0fggamq5.webp)

其中，标红的格子为陆地。

不难发现，如果任意 $2\times 2$ 的格子都没有填满陆地。那么就会成为一个首位不相接的线，对于每一个格子，看为一个点的话，就能组成一颗树，可以用 lca 求出两点之间的距离。时间复杂度 $\mathcal O(qlogn)$ 。

对于第四个：

- 没有一行陆地格子之间存在水域格子，就像这样：

![2.png](https://cdn.luogu.com.cn/upload/image_hosting/3o1soy4z.webp)

可以看出来每一行的陆地格子之间不存在水域格子，那么对于任意一个起点，如果可以竖着走，就一定竖着走，不能走时再走到下一行最左端或最右端格子再往下走，不难证明，这样走一定是最优的。那么对于每一次询问暴力向下走，复杂度 $\mathcal O(qn)$ 。

---

特殊性质考虑完了，我们再考虑一般情况。

![3.png](https://cdn.luogu.com.cn/upload/image_hosting/l41zh80g.webp)

我们发现如果套上特殊性质四，就是许多连续的格子组成了一个连续的段。套上特殊性质三，就是将这些段堪称一个整体，又因为相邻的整体最后不会出现环（因为这样就会把中间的海洋包围起来了），所以可以建成一棵树。

然后就是题解一的思路了，在树上跑 lca ,把子段看成一个点，纵向横向都建一个图，就能求出最短距离。

对于题解一的建图，我有一点不同的想法，与其特判出所有可能防止建重边，不如可以使用一个并查集检查在之前有没有已经建过边了，如果没有就建边合并，感觉可以更加不动脑一些（虽然代码更冗余了……）。

### 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1005;
char c[N][N];
int biao[N][N][2];
int f[2*N*N],head[2*N*N],pro[4*N*N],nex[4*N*N],cnt=-1;
int deep[2*N*N],lg[2*N*N],fa[2*N*N][25]; 
int n,q;
int tot=0;
int rt1,rt2;
void ll(int x,int y){
	pro[++cnt]=y;
	nex[cnt]=head[x];
	head[x]=cnt;
}
int find(int x){
	return f[x]==x?x:f[x]=find(f[x]);
}
void merge(int x,int y){
	int fx=find(x);
	int fy=find(y);
	if(fx!=fy){
		ll(x,y);
		ll(y,x);
		f[fx]=fy;
	}
}
void dfs(int x,int fat){
	deep[x]=deep[fat]+1;
	fa[x][0]=fat;
	for(int i=1;i<=20;i++){
		fa[x][i]=fa[fa[x][i-1]][i-1];
	}
	for(int i=head[x];i!=-1;i=nex[i]){
		int y=pro[i];
		if(y==fat){
			continue;
		}
		dfs(y,x);
	}
}
int lca(int x,int y){
	if(deep[x]<deep[y]){
		swap(x,y);
	}
	while(deep[x]>deep[y]){
		x=fa[x][lg[deep[x]-deep[y]]];
	}
	if(x==y){
		return x;
	}
	for(int i=20;i>=0;i--){
		if(fa[x][i]!=fa[y][i]){
			x=fa[x][i];
			y=fa[y][i];
		}
	}
	return fa[x][0];
}
int solve(int x,int y){
	int gong=lca(x,y);
	return deep[x]-deep[gong]+deep[y]-deep[gong];
}
int main(){
	memset(head,-1,sizeof(head));
	scanf("%d %d",&n,&q);
	for(int i=1;i<=n;i++){
		char cc;
		scanf("%c",&cc);
		for(int j=1;j<=n;j++){
			scanf("%c",&c[i][j]);
		}
	}
	for(int i=1;i<=2*n*n;i++){
		f[i]=i;
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(c[i][j]=='#'){
				if(c[i][j-1]=='#'){
					biao[i][j][0]=biao[i][j-1][0];
				}
				else{
					biao[i][j][0]=++tot;
					rt1=(!rt1?tot:rt1);
				}
				if(c[i-1][j]=='#'){
					merge(biao[i][j][0],biao[i-1][j][0]);
				}
			}
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(c[i][j]=='#'){
				if(c[i-1][j]=='#'){
					biao[i][j][1]=biao[i-1][j][1];
				}
				else{
					biao[i][j][1]=++tot;
					rt2=(!rt2?tot:rt2);
				}
				if(c[i][j-1]=='#'){
					merge(biao[i][j][1],biao[i][j-1][1]);
				}
			}
		}
	}
	dfs(rt1,0);
	dfs(rt2,0);
	for(int i=2;i<=2*n*n;i++){
		lg[i]=lg[i/2]+1;
	}
	while(q--){
		int r1,c1,r2,c2;
		scanf("%d %d %d %d",&r1,&c1,&r2,&c2);
		printf("%d\n",solve(biao[r1][c1][0],biao[r2][c2][0])+solve(biao[r1][c1][1],biao[r2][c2][1]));
	}
	return 0;
}
```

~~题外话：关于我的一些神秘小变量（本人比较喜欢把拼音缩写当变量，就导致每次变量名跟摩斯密码一样，只有当时的本人能看懂）。~~

完结撒花。
