> [题目传送门](https://www.luogu.com.cn/problem/P7532)
>
> [神秘の链接](https://www.cnblogs.com/TH911/p/-/P7532)

# 题意分析

容易发现，这样最终的平衡子集一定长这样：

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/sgaatf1h.webp)

两边都是先凸出来，再凹进去。

设原图为 $a_{i,j}$，$a_{i,j}=1$ 表示 $(i,j)$ 是可以选择的。

于是可以设计 DP，设 $f_{i,l,r,0/1,0/1}$ 表示第 $i$ 行为 $[l,r]$，两边是凸出来/凹进去的趋势的方案数。显然当 $a_{i,l}\sim a_{i,r}$ 内有 $0$ 的时候，$f_{i,l,r,0/1,0/1}=0$。

考虑枚举 $i-1$ 行 $[x,y]$ 转移，只需要考虑凸出来/凹进去的状态：

$$
\begin{aligned}
f_{i,l,r,0,0}&=\sum_{x=1}^n\sum_{y=x}^n[l\leq x\leq r]f_{i-1,x,y,0,0}\\
f_{i,l,r,0,1}&=\sum_{x=1}^n\sum_{y=x}^n[l\leq x\leq r][r<y]f_{i-1,x,y,0,0}+[l\leq x\leq r][r\leq y]f_{i-1,x,y,0,1}\\
f_{i,l,r,1,0}&=\sum_{x=1}^n\sum_{y=x}^n[x<l][l\leq y\leq r]f_{i-1,x,y,0,0}+[x\leq l][l\leq y\leq r]f_{i-1,x,y,1,0}\\
f_{i,l,r,1,1}&=\sum_{x=1}^n\sum_{y=x}^n[x<l][r<y]f_{i-1,x,y,0,0}+[x<l][r\leq y]f_{i-1,x,y,0,1}+[x\leq l][r<y]f_{i-1,x,y,1,0}+[x\leq l][r\leq y]f_{i-1,x,y,1,1}
\end{aligned}
$$

时间复杂度 $\mathcal O\left(n^5\right)$，考虑优化：

$$
\begin{aligned}
f_{i,l,r,0,0}&=\sum_{x=l}^r\sum_{y=l}^nf_{i-1,x,y,0,0}\\
f_{i,l,r,0,1}&=\sum_{x=l}^r\sum_{y=r+1}^nf_{i-1,x,y,0,0}+\sum_{x=l}^r\sum_{y=r}^nf_{i-1,x,y,0,1}\\
f_{i,l,r,1,0}&=\sum_{x=1}^{l-1}\sum_{y=l}^rf_{i-1,x,y,0,0}+\sum_{x=1}^l\sum_{y=l}^rf_{i-1,x,y,1,0}\\
f_{i,l,r,1,1}&=\sum_{x=1}^{l-1}\sum_{y=r+1}^nf_{i-1,x,y,0,0}+\sum_{x=1}^{l-1}\sum_{y=r}^nf_{i-1,x,y,0,1}+\sum_{x=1}^l\sum_{y=r+1}^nf_{i-1,x,y,1,0}+\sum_{x=1}^l\sum_{y=r}^nf_{i-1,x,y,1,1}
\end{aligned}
$$

二维前缀和维护即可。时间复杂度 $\mathcal O(n^3)$。

# AC 代码

```cpp
//#include<bits/stdc++.h>
#include<algorithm> 
#include<iostream>
#include<cstring>
#include<iomanip>
#include<cstdio>
#include<string>
#include<vector>
#include<cmath>
#include<ctime>
#include<deque>
#include<queue>
#include<stack>
#include<list>
using namespace std;
constexpr const int N=150,P=1e9+7;
int n,f[N+1][N+1][N+1][2][2],pre[N+1][N+1][N+1][2][2];
bool a[N+1][N+1];
int calc(int i,int lx,int rx,int ly,int ry,int k,int l){
	if(lx>rx||ly>ry){
		return 0;
	}
	return (1ll*pre[i][rx][ry][k][l]-pre[i][lx-1][ry][k][l]-pre[i][rx][ly-1][k][l]+pre[i][lx-1][ly-1][k][l])%P;
}
int main(){
	/*freopen("test.in","r",stdin);
	freopen("test.out","w",stdout);*/
	
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	
	cin>>n;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			char ch;
			cin>>ch;
			a[i][j]=(ch=='G');
		}
	}
	for(int i=1;i<=n;i++){
		for(int l=1;l<=n;l++){
			for(int r=l;r<=n;r++){
				if(!a[i][r]){
					break;
				}
				f[i][l][r][0][0]=1;
				f[i][l][r][0][0]=(f[i][l][r][0][0]+calc(i-1,l,n,l,r,0,0))%P;
				f[i][l][r][0][1]=(f[i][l][r][0][1]+calc(i-1,l,r,r+1,n,0,0))%P;
				f[i][l][r][0][1]=(f[i][l][r][0][1]+calc(i-1,l,r,r,n,0,1))%P;
				f[i][l][r][1][0]=(f[i][l][r][1][0]+calc(i-1,1,l-1,l,r,0,0))%P;
				f[i][l][r][1][0]=(f[i][l][r][1][0]+calc(i-1,1,l,l,r,1,0))%P;
				f[i][l][r][1][1]=(f[i][l][r][1][1]+calc(i-1,1,l,r,n,1,1))%P;
				f[i][l][r][1][1]=(f[i][l][r][1][1]+calc(i-1,1,l-1,r,n,0,1))%P;
				f[i][l][r][1][1]=(f[i][l][r][1][1]+calc(i-1,1,l,r+1,n,1,0))%P;
				f[i][l][r][1][1]=(f[i][l][r][1][1]+calc(i-1,1,l-1,r+1,n,0,0))%P;
			}
		}
		for(int l=1;l<=n;l++){
			for(int r=1;r<=n;r++){
				pre[i][l][r][0][0]=(pre[i][l][r-1][0][0]+f[i][l][r][0][0])%P;
				pre[i][l][r][0][1]=(pre[i][l][r-1][0][1]+f[i][l][r][0][1])%P;
				pre[i][l][r][1][0]=(pre[i][l][r-1][1][0]+f[i][l][r][1][0])%P;
				pre[i][l][r][1][1]=(pre[i][l][r-1][1][1]+f[i][l][r][1][1])%P;
			}
		}
		for(int l=1;l<=n;l++){
			for(int r=1;r<=n;r++){
				pre[i][l][r][0][0]=(pre[i][l-1][r][0][0]+pre[i][l][r][0][0])%P;
				pre[i][l][r][0][1]=(pre[i][l-1][r][0][1]+pre[i][l][r][0][1])%P;
				pre[i][l][r][1][0]=(pre[i][l-1][r][1][0]+pre[i][l][r][1][0])%P;
				pre[i][l][r][1][1]=(pre[i][l-1][r][1][1]+pre[i][l][r][1][1])%P;
			}
		}
	}
	int ans=0;
	for(int i=1;i<=n;i++){
		for(int l=1;l<=n;l++){
			for(int r=l;r<=n;r++){
				ans=(1ll*ans+f[i][l][r][0][0]+f[i][l][r][0][1]+f[i][l][r][1][0]+f[i][l][r][1][1])%P;
			}
		}
	}
	if(ans<0){
		ans+=P;
	}
	cout<<ans<<'\n';
	
	cout.flush(); 
	
	/*fclose(stdin);
	fclose(stdout);*/
	return 0;
}
/*
for(int i=1;i<=n;i++){
	for(int l=1;l<=n;l++){
		for(int r=l;r<=n;r++){
			if(!a[i][r]){
				break;
			}
			f[i][l][r][0][0]=1;
			for(int x=1;x<=n;x++){
				for(int y=x;y<=n;y++){
					if(l<=x&&y<=r){
						f[i][l][r][0][0]=(f[i][l][r][0][0]+f[i-1][x][y][0][0])%P;
					}
					if(l<=x&&x<=r&&r<y){
						f[i][l][r][0][1]=(f[i][l][r][0][1]+f[i-1][x][y][0][0])%P;
					}
					if(l<=x&&x<=r&&r<=y){
						f[i][l][r][0][1]=(f[i][l][r][0][1]+f[i-1][x][y][0][1])%P;
					}
					if(x<l&&l<=y&&y<=r){
						f[i][l][r][1][0]=(f[i][l][r][1][0]+f[i-1][x][y][0][0])%P;
					}
					if(x<=l&&l<=y&&y<=r){
						f[i][l][r][1][0]=(f[i][l][r][1][0]+f[i-1][x][y][1][0])%P;
					}
					if(x<=l&&r<=y){
						f[i][l][r][1][1]=(f[i][l][r][1][1]+f[i-1][x][y][1][1])%P;
					}
					if(x<l&&r<=y){
						f[i][l][r][1][1]=(f[i][l][r][1][1]+f[i-1][x][y][0][1])%P;
					}
					if(x<=l&&r<y){
						f[i][l][r][1][1]=(f[i][l][r][1][1]+f[i-1][x][y][1][0])%P;
					}
					if(x<l&&r<y){
						f[i][l][r][1][1]=(f[i][l][r][1][1]+f[i-1][x][y][0][0])%P;
					}
				}
			}
		}
	}
}
*/
```
