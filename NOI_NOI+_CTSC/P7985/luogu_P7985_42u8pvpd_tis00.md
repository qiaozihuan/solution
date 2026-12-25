提出一种较为新颖的理解方式。

考虑对匹配过程构造自动机。显然的想法是，以二元组 $(i,j)$ 作为状态，初始 $i=j=0$。注意到，只保留匹配点，则顺次（相同名次的 H 牛和 G 牛）匹配一定最优。不断重复如下操作直至 $i=n$ 且 $j=m$：若在最终匹配中 $i+1$ 未匹配，则转移至 $(i+1,j)$；若 $j+1$ 未匹配，则转移至 $(i,j+1)$；否则转移至 $(i+1,j+1)$。

但该自动机难以处理未匹配点中相邻且异色的牛位置之差 $>k$ 的限制。首先微调转移过程，若 $i+1$ 与 $j+1$ 均未匹配，则优先选择坐标较小者。这保证了未匹配点一定按坐标从小到大加入。

不妨在状态中加入一维 $k=H/G$，表示已加入的坐标最大的未匹配点的种类（初始令 $k=0$）。规定只当 $k=H$ 时才可转移至 $(i+1,j)$；$k=G$ 时才可转移至 $(i,j+1)$。切换 $k$ 的转移较为复杂。以 $k=H$ 为例，只在 $i$ 为未匹配点时切换，设下一个未匹配点是 $l$（种类为 G），则要求 $x_l-x_i>k$ 且 $[i+1,i+l-j-1]$ 和 $[j+1,l-1]$ 能顺次匹配。一种方案是直接转移至 $(i+l-j-1,l,G)$，但这不利于之后的 DP。我们找到最小的 $p$，满足 $x_p-x_i>k$，若 $[i+1,i+p-j-1]$ 和 $[j+1,p-1]$ 能顺次匹配，则转移至 $(i+p-j-1,p-1,G)$，作为中间态，通过不切换 $k$ 的转移仍能到达 $(i+l-j-1,l,G)$。

于是可以 DP。注意一种匹配方案仅对应一种转移过程。一种转移过程至多对应一种匹配方案，但可能不合法，如做切换 $k$ 的转移时 $i$（或 $j$）并非未匹配点，又如 $i+1$ 与 $j+1$ 均未匹配时未能优先选择坐标较小者。

然而不难发现，这些不合法的状态定能通过适当的调整，得到不劣的合法状态。若要计数，则还需加上几维 0/1，但理论时间复杂度是不变的。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5005;
const int INF=1e9;
int T,n,m;
struct Node{
	int x,y;
	Node(){}
	Node(int x,int y):x(x),y(y){}
};
vector<Node> v[2];
int f[N][N][2];
int lst[N][N];
int pm[N],qm[N];
int main(){
	scanf("%d%d%d",&T,&n,&m);
	v[0].push_back(Node(-INF,0)),v[1].push_back(Node(-INF,0));
	for(int i=0,x,y;i<n;i++){
		char ch[2];
		scanf("%s%d%d",ch,&x,&y);if(T==1) y=-y;
		if(ch[0]=='G') v[0].push_back(Node(x,y));
		else v[1].push_back(Node(x,y));
	}
	for(int i=v[0].size()-1;i;i--){
		for(int j=v[1].size()-1;j;j--){
			if(abs(v[0][i].x-v[1][j].x)<=m){
				lst[i][j]=lst[i+1][j+1]+1;
			}else lst[i][j]=0;
		}
	}
	int p=0;
	for(int i=0;i<v[0].size();i++){
		while(p<v[1].size()-1&&v[0][i].x+m>=v[1][p+1].x) p++;
		pm[i]=p;
	}
	p=0;
	for(int i=0;i<v[1].size();i++){
		while(p<v[0].size()-1&&v[1][i].x+m>=v[0][p+1].x) p++;
		qm[i]=p;
	}
	memset(f,-63,sizeof(f));
	f[0][0][0]=0;
	for(int i=0;i<v[0].size();i++){
		for(int j=0;j<v[1].size();j++){
			for(int k=0;k<2;k++){
				if(i<v[0].size()-1&&j<v[1].size()-1&&abs(v[0][i+1].x-v[1][j+1].x)<=m) f[i+1][j+1][k]=max(f[i+1][j+1][k],f[i][j][k]);
				if(!k){
					if(i<v[0].size()-1) f[i+1][j][k]=max(f[i+1][j][k],f[i][j][k]+v[0][i+1].y);
					if(j<v[1].size()-1&&v[1][j+1].x>v[0][i].x+m){
						f[i][j+1][!k]=max(f[i][j+1][!k],f[i][j][k]+v[1][j+1].y);
					}
					int l=max(pm[i]-j,1);
					if(lst[i+1][j+1]>=l) f[i+l][j+l][!k]=max(f[i+l][j+l][!k],f[i][j][k]);
				}
				if(k){
					if(j<v[1].size()-1) f[i][j+1][k]=max(f[i][j+1][k],f[i][j][k]+v[1][j+1].y);
					if(i<v[0].size()-1&&v[0][i+1].x>v[1][j].x+m){
						f[i+1][j][!k]=max(f[i+1][j][!k],f[i][j][k]+v[0][i+1].y);
					}
					int l=max(qm[j]-i,1);
					if(lst[i+1][j+1]>=l) f[i+l][j+l][!k]=max(f[i+l][j+l][!k],f[i][j][k]);
				}
			}
		}
	}
	printf("%d",max(f[v[0].size()-1][v[1].size()-1][0],f[v[0].size()-1][v[1].size()-1][1])*(T==1?-1:1));
	return 0;
}
```
