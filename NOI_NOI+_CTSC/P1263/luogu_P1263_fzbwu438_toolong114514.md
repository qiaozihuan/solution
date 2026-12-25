# P1263 [CEOI2002] Royal guards 题解
## 题面大意
[传送门。](https://www.luogu.com.cn/problem/P1263)
## 解题思路
一道二分图最大匹配的经典题。

记中间没有墙分隔，而且连续的一个同行极长段为**连续行**。

记中间没有墙分隔，而且连续的一个同列极长段为**连续列**。

可以在 $O(nm)$ 的时间复杂度内预处理上述信息。


我们将所有连续行和连续列抽象成若干个点，考虑每一个空地，将其所在的连续行向连序列连边。

容易发现，这是一个二分图，左部为连续行的点，右部为连续列的点。

我们还发现，两个守卫如果能互相看见，他们一定身处同行或同列，之间无墙阻挡，即**同处于一个连续行或连序列**。

在建出的图上，这表现为左部有两个点连向了右部一个相同的点。

又因为这种情况是不合法的，所以合法的情况就是它的否命题，即**二分图上每个左部的点连向的右部点（如果存在）互不相同**。这是典型的**二分图匹配**。

我们要求如上的合法方案中，匹配数最多的方案，输出匹配数和方案（有 SPJ，所以输出任意的就行）。

那么问题就转化为了**二分图最大匹配**。

不会的可以先学[模板题](https://www.luogu.com.cn/problem/P3386)。

写个匈牙利或网络流，并输出保存的匹配情况即可。

时间复杂度约为 $O(n^2m^2)$，如果写优化的 dinic 算法，时间复杂度约为 $O(\sqrt{nm}\cdot nm)$，可以通过本题。
## 参考代码
写的是匈牙利算法。
```cpp
#include<iostream>
#include<cstring>
using namespace std;
struct node{
	int to,nxt;
}edge[80005];
int head[80005];
int cnt;
void add(int u,int v){
	edge[++cnt]={v,head[u]};
	head[u]=cnt;
}
int tr1[80005],tr2[80005];
int cst[205][205],blo1[205][205],blo2[205][205];
int n,m,ans;
bool vst[80005];
int match[80005];
bool dfs(int x){
	for(int i=head[x];i!=-1;i=edge[i].nxt){
		if(!vst[edge[i].to]){
			vst[edge[i].to]=true;
			if(!match[edge[i].to]||dfs(match[edge[i].to])){
				match[edge[i].to]=x;
				return true;
			}
		}
	}
	return false;
}
int hf(int x,int y){
	return (x-1)*n+y;
}
int t1,t2;
int main(){
	memset(head,-1,sizeof(head));
	ios::sync_with_stdio(false);
	cin>>m>>n;
	for(int i=1;i<=m;i++){
		for(int j=1;j<=n;j++){
			cin>>cst[i][j];
		}
	}
	t2=n*m;
	for(int i=1;i<=m;i++){
		for(int j=1;j<=n;j++){
			if(cst[i][j]==2){
				continue;
			}
			if(!blo1[i][j]){
				t1++;
				tr1[t1]=j;
				int tmp=i;
				while(tmp>0){
					if(cst[tmp][j]==2) break;
					blo1[tmp][j]=t1;
					tmp--;
				}
				tmp=i;
				while(tmp<=m){
					if(cst[tmp][j]==2) break;
					blo1[tmp][j]=t1;
					tmp++;
				}
			}
			if(!blo2[i][j]){
				t2++;
				tr2[t2]=i;
				int tmp=j;
				while(tmp>0){
					if(cst[i][tmp]==2) break;
					blo2[i][tmp]=t2;
					tmp--;
				}
				tmp=j;
				while(tmp<=n){
					if(cst[i][tmp]==2) break;
					blo2[i][tmp]=t2;
					tmp++;
				}
			}
			if(cst[i][j]!=0) continue;
			add(blo1[i][j],blo2[i][j]);
		}
	}
	for(int i=1;i<=t1;i++){
		memset(vst,false,sizeof(vst));
		if(dfs(i)) ans++;
	}
	cout<<ans<<'\n';
	for(int i=n*m+1;i<=t2;i++){
		if(match[i]){
			cout<<tr2[i]<<" "<<tr1[match[i]]<<'\n';
		}
	}
	return 0;
}
```
[本代码可以通过洛谷的评测。](https://www.luogu.com.cn/record/162426350)

Written by [toolong114514](www.luogu.com/user/477821) on 2024/6/17.
