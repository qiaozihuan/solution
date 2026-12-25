显然，我们如果拿走了一个方格中的三角形 $x$ 后，另一个三角形 $y$ 就能直接拿出来，我们考虑两个三角形分别求出单独拿出来的花费 $A,B$，答案即为 $\min(A,B)+1$。

现在，我们的任务变成了了拿出一个三角形 $x$，因为我们已知 $y$ 在 $x$ 后拿出，考虑拿走 $x$ 两个直角边三角形 $a,b$。

我们要拿出三角形 $a$，但 $a$ 直角边相对的三角形 $x$ 在其之后拿出，所以我们必须先拿走 $a$ 的对角线相邻三角形 $c$。

不难发现，我们实际上在不断递归解决子问题，我们让相邻的两个三角形连无向边，并根据两三角形是直角边相邻还是斜边相邻分类，则拿出一个三角形 $x$ 的花费为从 $x$ 出发，第一步只能走直角相邻的边，接下来每一步走的边不能和上一步类型相同，能走到的点的个数。

如何判断无解？如果我们推导出了想拿出 $a$ 就要先拿 $b$，想拿出 $b$ 就要先拿出 $a$ 的结论则无解，体现在上述 DFS 过程中就是我们将当前递归中的点加入栈，但我们下一步要走到一个栈中的节点，此时就是无解。

为了保证时间复杂度，一个点如果可以正常完成递归，则第二次要搜索他时就不搜索他了，需要用数组标记。时间复杂度为 $O(n^4)$。

考虑优化，注意到我们的无向边在一横行里面完整的连接了所有的三角形，一些三角形第一步总是往右走，我们就把这些三角形放在一起处理，每次从右往左一个一个 DFS，但每次 DFS 都继承上一次的标记数组。同理对于往左的也是如此，时间复杂度为 $O(n^3)$。

注意到常数巨大无比，我们发现 vector 存图太慢了，但是 DFS 过程中一个点只可能走两类边，走斜边相邻的边容易求得另外一个为一点的编号，走直角相邻边就用 $nm$ 个长度为 $2$ 的数组存储即可。然后就跑的很快了。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=405;
const int V=4e5+10;
const int E=5e6+10;
int n,m,flag,res,vis[V],mk[V],ans[N][N],st[V],t;
int to[V][3],c[V];
char s[N][N];
inline int id(int x,int y,int o){
	return (x-1)*m+y+o*n*m;
}
void Add(int x,int y){
	to[x][++c[x]]=y;
	to[y][++c[y]]=x;
} 
void clear(){
	flag=res=0;
	while(t)mk[st[t]]=vis[st[t]]=0,t--;
	return;
}
void dfs(int x,int o,int fa){
	if(flag)return;
	res++;vis[x]=mk[x]=1;st[++t]=x;
	if(!o){
		int y=(x>n*m?x-n*m:x+n*m);
		if(!vis[y]){
			if(!mk[y]){
				dfs(y,1,x);
				if(flag)return;
			}
		}else {
			flag=1;res=1e9;
			return;
		}
	}else{
		if(c[x]>0){
			int y=to[x][1];
			if(!vis[y]){
				if(!mk[y]){
					dfs(y,0,x);
					if(flag)return;
				}
			}else {
				flag=1;res=1e9;
				return;
			}
		}
		if(c[x]>1){
			int y=to[x][2];
			if(!vis[y]){
				if(!mk[y]){
					dfs(y,0,x);
					if(flag)return;
				}
			}else {
				flag=1;res=1e9;
				return;
			}
		}
	}
	vis[x]=0;
}
int main(){
	scanf("%d %d",&n,&m);
	for(int i=1;i<=n;i++){
		scanf("%s",s[i]+1);
	}
	for(int i=1;i<=n;i++){
		for(int j=1,x,y;j<=m;j++){
			ans[i][j]=0x3f3f3f3f;
			if(i!=1)Add(id(i,j,0),id(i-1,j,1));
			if(j!=1){
				x=(s[i][j]=='N'?1:0),y=(s[i][j-1]=='N'?0:1);
				Add(id(i,j,x),id(i,j-1,y));
			}
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=m;j>=1;j--){
			if(s[i][j]=='N')dfs(id(i,j,0),1,0);
			if(s[i][j]=='Z')dfs(id(i,j,1),1,0);
			if(flag)break;
			ans[i][j]=min(ans[i][j],res);
		}
		clear();
		for(int j=1;j<=m;j++){
			if(s[i][j]=='N')dfs(id(i,j,1),1,0);
			if(s[i][j]=='Z')dfs(id(i,j,0),1,0);
			if(flag)break;
			ans[i][j]=min(ans[i][j],res);
		}
		clear();
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(ans[i][j]>2*n*m)printf("-1 ");
			else printf("%d ",ans[i][j]+1);
		}
		printf("\n");
	}
	return 0;
} 
```
