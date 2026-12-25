Problem 4
---
对于相同树，$k$ 越大越容易有解，考虑按 $k$ 讨论。

$k=1$，无解。

$k=2$，将点按奇偶深度分类，双方各取一类点，$O(n)$。

$k\ge4$，将点按深度模三分类 $K_0,K_1,K_2$，按点集大小排序，则 $|K_0'|,|K_1'|\le\lfloor\frac{n}{2}\rfloor$，双方分别取走 $K_0',K_1'$，将 $K_2'$ 任意分给两人即可。显然选不出长度 $\ge4$ 的同色简单路径，因为必定跨越三类点，$O(n)$。

$k=3$，树形 dp，以 `bool` 类型 $f_{u,cnt,0/1,0/1}$ 表示对于 $u$ 子树，$cnt$ 表子树黑子数，$u$ 点颜色，$u$ 点当前是否有相邻同色，$f$ 表示是否存在方案。注意记录转移路径，$O(n^2)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5,M=2005;
int n,k;
int dep[N],cnt[3],id[3];
vector<int>v[N],K[2],T[3];
void dfs0(int x,int fa){
	dep[x]=dep[fa]+1;
	for(int to:v[x])
		if(to!=fa)
			dfs0(to,x);
}
bool cmp(int x,int y){return cnt[x]<cnt[y];}
int siz[M],col[N];
bool dp[M][505][2][2];
void dfs1(int x,int fa){
	siz[x]=1;
	dp[x][0][0][0]=dp[x][1][1][0]=1;
	for(int to:v[x])
		if(to!=fa){
			dfs1(to,x);
			memcpy(dp[to+n],dp[x],sizeof dp[x]);siz[to+n]=siz[x];
			memset(dp[x],0,sizeof dp[x]);
			for(int i=0;i<=siz[x];i++)
				for(int j=0;(j<=siz[to])&&(i+j<=n/2);j++){
					for(int c0=0;c0<=1;c0++)
					for(int l0=0;l0<=1;l0++)
					for(int c1=0;c1<=1;c1++)
					for(int l1=0;l1<=1;l1++)
						if(c0!=c1){
							dp[x][i+j][c0][l0]|=(dp[to+n][i][c0][l0]&&dp[to][j][c1][l1]);
						}
						else
							if(l0+l1==0){
								dp[x][i+j][c0][1]|=(dp[to+n][i][c0][l0]&&dp[to][j][c1][l1]);
							}
					
				}
			siz[x]+=siz[to];
			siz[x]=min(siz[x],n/2);
		}
}
void work(int x,int fa,int cnt,int b0,int b1){
	if(!dp[x][cnt][b0][b1]) puts("AWTF");
	col[x]=b0;
	for(int i=((int)v[x].size())-1,to,flag;i>=0;i--){
		to=v[x][i];
		if(to==fa) continue;
		flag=0;
		for(int j=0;j<=siz[to];j++){
			for(int c1=0;c1<=1;c1++){
				for(int l1=0;l1<=1;l1++)
					if((b0!=c1)||((b1==1)&&(l1==0)))
						if(dp[to+n][cnt-j][b0][b1-(b0==c1)]&&dp[to][j][c1][l1]){
							work(to,x,j,c1,l1);
							cnt-=j,b1-=(b0==c1),flag=1;
							break;
						}
				if(flag) break;
			}
			if(flag) break;
		}
	}
}
int main(){
	scanf("%d%d",&n,&k);
	for(int i=2,x,y;i<=n;i++)
		scanf("%d%d",&x,&y),
		v[x].push_back(y),v[y].push_back(x);
	if(k==1) return puts("xwx"),0;
	if(k==3){
		dfs1(1,0);
		if(dp[1][n/2][0][0]) work(1,0,n/2,0,0);
		else if(dp[1][n/2][0][1]) work(1,0,n/2,0,1);
		else if(dp[1][n/2][1][0]) work(1,0,n/2,1,0);
		else if(dp[1][n/2][1][1]) work(1,0,n/2,1,1);
		else return puts("xwx"),0;
		for(int i=1;i<=n;i++) K[col[i]].push_back(i);
		puts("Ciallo~");for(int i=0;i<n;i++)printf("%d ",K[i%2][i/2]);puts("");
		return 0;
	}
	dfs0(1,0);
	if(k==2){
		int c0=0,c1=0;
		for(int i=1;i<=n;i++) K[dep[i]%2].push_back(i);
		if(K[0].size()!=K[1].size()) return puts("xwx"),0;
		puts("Ciallo~");for(int i=0;i<n;i++)printf("%d ",K[i%2][i/2]);puts("");
		return 0;
	}
	for(int i=1;i<=n;i++) T[dep[i]%3].push_back(i);
	for(int i=0;i<=2;i++) cnt[i]=T[i].size();
	for(int i=0;i<=2;i++) id[i]=i;
	sort(id,id+3,cmp);
	for(int e:T[id[0]]) K[0].push_back(e);
	for(int e:T[id[1]]) K[1].push_back(e);
	int now=(n/2)-cnt[id[0]];
	for(int e:T[id[2]])
		if(now) now--,K[0].push_back(e);
		else K[1].push_back(e);
	puts("Ciallo~");for(int i=0;i<n;i++)printf("%d ",K[i%2][i/2]);puts("");
	return 0;
}
```
