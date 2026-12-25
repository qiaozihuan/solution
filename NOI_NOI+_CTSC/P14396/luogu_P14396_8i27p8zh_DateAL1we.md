### 题意：

给定一个 $n$ 列 $3$ 排的网格图，里面有些点放了钟表，有些没放。能在一个空位放钟表的条件是：它的上下两格都放了，或是左右两格都放了。你需要求出将网格图放满钟表的顺序数，需要取模。

### 正文：

观察一下会发现：第一排和第三排的空位只能被左右夹住，所以一三排**不可能出现连续两个空位**。

那么现在一三排所有位置是独立的，很好算，所以问题在于第二排。

如果第二排所有贡献均来自上下，这个也不难做。问题是贡献来自左右的方案数（若同时存在上下和左右，钦定贡献由上下算）。

判断贡献来自左右无非就是比较插入时间的排名，那么可以自然设计一个 DP 状态 $f_{i,j,0/1}$ ，表示第二排处理完第 $i$ 个空，此处放置钟表的时间排名为 $j$ ，此处被钦定贡献来自上下还是左右。如果此处已经放过钟表了，那么就认为他的贡献来自上下、时间排名是 $0$ 。

列出转移式后发现可以前缀和优化，这部分是不难的，但是系数的分讨有点多（可能是我做法问题），转移式全写在这看起来也有点烦，所以具体细节直接看我代码注释吧。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2005,mod=1e9+7;
int n,f[N][N*3][2],g[N][N*3][2],sum,now;
string s[4];
void init(){
	for(int i=1;i<=3;i++) s[i]=' '+s[i];
	if(s[1][1]=='x'||s[1][n]=='x'||s[3][1]=='x'||s[3][n]=='x') cout<<0,exit(0);
	for(int i=1;i<n;i++){
		if(s[1][i]=='x'&&s[1][i+1]=='x') cout<<0,exit(0);
		if(s[3][i]=='x'&&s[3][i+1]=='x') cout<<0,exit(0);
	}
}
inline int A(int n,int m){
	if(!m) return 1;
	if(m==1) return n;
	return (n-1)*n%mod;
}
inline void add(int &x,int y){x+=y;if(x>=mod)x-=mod;}
signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>s[1]>>s[2]>>s[3];
	init();
	f[0][0][0]=g[0][0][0]=1;
	for(int i=1;i<=n;i++){
		now=(s[1][i]=='x')+(s[2][i]=='x')+(s[3][i]=='x');
		if(s[2][i]=='o') add(f[i][0][0],(g[i-1][sum][0]+g[i-1][sum][1])*A(sum+now,now)%mod);
		//si放过钟表了，那么没有任何限制条件，全部转移至f i,0,0即可 
		else{
			for(int j=now;j<=sum+now;j++)
				add(f[i][j][0],g[i-1][sum][0]*A(j-1,now-1)%mod);
			//si和s i-1均钦定贡献来自上下，那么二者贡献独立，组合数插入到当前时间轴即可，需要满足s i是本列最后插入的。 
			for(int j=now;j<=sum+now;j++)
				add(f[i][j][0],(g[i-1][sum][1]-g[i-1][j-now][1]+mod)%mod*A(j-1,now-1)%mod);
			/*
			si贡献来自上下，但s i-1被钦定了贡献来自左右的情况
			要帮助收尾，所以有一个额外条件：s i的时间必须早于s i-1的时间。
			注意插入时间轴会导致一段后缀向右偏移now单位，所以实际上只能从[j+1-now,sum]转移来。 
			*/
			for(int j=1;j<=sum+now;j++){
				//now=1无法被钦定左右 
				//若si钦定左右，需要满足si大于s i-1的时间，且si不能是本列最后插入的 
				if(now==2) add(f[i][j][1],g[i-1][j-1][0]*(sum+2-j)%mod);
				else if(now==3){
					add(f[i][j][1],g[i-1][j-1][0]*A(sum+3-j,2)%mod);
             		//si在本列第一个插入，后两个组合数插入即可
					add(f[i][j][1],g[i-1][j-2][0]*(j-1)*(sum+3-j)*2%mod);
					//注意si在本列第二个插入的情况。前面放的那个会导致偏移1单位，所以是从[0,j-2]转移来
				}
			}
		}
		sum+=now;
		g[i][0][0]=f[i][0][0],g[i][0][1]=f[i][0][1];
		for(int j=1;j<=sum;j++){
			g[i][j][0]=(g[i][j-1][0]+f[i][j][0])%mod;
			g[i][j][1]=(g[i][j-1][1]+f[i][j][1])%mod;
		}
	}
	cout<<g[n][sum][0];
	return 0;
}
```

好了题解结束，谢谢观看。
