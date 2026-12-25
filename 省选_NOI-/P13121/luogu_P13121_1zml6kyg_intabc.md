赛时想了半天发现是简单题。

[题目传送门](https://www.luogu.com.cn/problem/P13121)

发现对于任何一个顶点，有且仅有三种状态： $\begin{bmatrix}
 A & A \\
 B & B
\end{bmatrix}$,$\begin{bmatrix}
 A & B \\
 A & B
\end{bmatrix}$ 或 $\begin{bmatrix}
 A & B \\
 B & A
\end{bmatrix}$。其中对于前两种情况不需要连线，所以填 `.`。对于做后一种情况，如果左上和右下不连通，且右上和左下连通或右上和左下不连通，且左上和右下连通，那么直接连接。如果两者都不连通优先将左上和右下连接。

::::info[正确性证明]
在最后一种情况下，分为两种情况：要么是右上角单独一个连通块，只能通过一个格点来连边到其他连通块，这种肯定是无解的，因为这个格点右下角的连通块和其他连通块之间要么也是这种结构，要么有一个格点可以让左上和右下连通，但是这样又会使得分出来一个新的连通块，或者左上和右下本来就是连通的，不符合最后一种情况的要求，所以无解；要么是左下右上和右上左下互相包围，这样的话就会产生两个可以连的格点，而且这两个格点无论怎么连都不可能在按照上面的规则时无解。所以得证。
::::

::::success[Code]
```cpp
#include<iostream>
using namespace std;
typedef long long ll;
struct node{
	int x,y;
	bool operator != (const node a)const{//重载运算符,用来比较并查集
		return !(x==a.x&&y==a.y);
	}
	bool operator == (const node a)const{
		return (x==a.x&&y==a.y);
	}
}f[1010][1010];
char a[1010][1010];
char ans[1010][1010];
int n,m;
node fin(int x,int y){//并查集实现 
	if(f[x][y].x!=x||f[x][y].y!=y)f[x][y]=fin(f[x][y].x,f[x][y].y);
	return f[x][y];
}
int main(){
	int t,tt=0;
	cin>>t;
	while(t--){
		cin>>n>>m;
		for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)cin>>a[i][j],f[i][j].x=i,f[i][j].y=j;
		for(int i=1;i<=n;i++){
			for(int j=1;j<=m;j++){//把相邻的格子并到一起 
				if(a[i][j]==a[i-1][j]&&f[i][j]!=f[i-1][j]&&i>1)f[fin(i,j).x][fin(i,j).y]=fin(i-1,j);
				if(a[i][j]==a[i][j-1]&&f[i][j]!=f[i][j-1]&&j>1)f[fin(i,j).x][fin(i,j).y]=fin(i,j-1);
				if(a[i][j]==a[i+1][j]&&f[i][j]!=f[i+1][j]&&i<n)f[fin(i,j).x][fin(i,j).y]=fin(i+1,j);
				if(a[i][j]==a[i][j+1]&&f[i][j]!=f[i][j+1]&&j<m)f[fin(i,j).x][fin(i,j).y]=fin(i,j+1);
			}
		}
		for(int i=1;i<n;i++){//算答案 
			for(int j=1;j<m;j++){
				if(a[i][j]==a[i][j+1]||a[i+1][j]==a[i+1][j+1]||a[i][j]==a[i+1][j]||a[i][j+1]==a[i+1][j+1])ans[i][j]='.';
				else{
					fin(i,j);
					if(f[i][j]==fin(i+1,j+1)){
						if(f[i+1][j]==fin(i,j+1))ans[i][j]='.';
						else{
							f[fin(i+1,j).x][fin(i+1,j).y]=fin(i,j+1);
							ans[i][j]='/';
						}
					}
					else{
						f[fin(i,j).x][fin(i,j).y]=fin(i+1,j+1);
						ans[i][j]='\\';
					}
				}
			}
		}
		int fx=-1,fy=-1,ffx=-1,ffy=-1,fl=1;
		for(int i=1;i<=n;i++){//判无解 
			for(int j=1;j<=m;j++){
				if(fx==-1)fx=fin(i,j).x,fy=fin(i,j).y;
				else if(fin(i,j).x!=fx||fin(i,j).y!=fy){
					if(ffx==-1)ffx=fin(i,j).x,ffy=fin(i,j).y;
					else if(fin(i,j).x!=ffx||fin(i,j).y!=ffy){fl=0;break;}
				}
			}
			if(!fl)break;
		}
		printf("Case #%d: ",++tt);
		if(!fl)cout<<"IMPOSSIBLE\n";
		else{
			cout<<"POSSIBLE\n";
			for(int i=1;i<n;i++){
				for(int j=1;j<m;j++){
					cout<<ans[i][j];
				}
				cout<<endl;
			}
		}
	}
	return !"code by intabc";
}//>w<
```
::::
