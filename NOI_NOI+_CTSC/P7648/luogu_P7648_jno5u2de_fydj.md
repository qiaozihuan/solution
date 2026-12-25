# P7648 [COCI2012-2013#5] MNOGOMET

### 题目大意

有两个队，0 号队和 1 号队。每一个队有 1 到 $N$ 号球员。每个球员知道他射门有多大概率射中，他可以传球的队友以及可以抢断他球的对手的集合。当一个球员拿到球后下一秒有可能传球，被抢球，试图射门，概率完全随机。射门得分的概率是该球员的精准度，射门以后球会给到对方的 1 号球员。

一开始由 0 号队 1 号球员持球。当一个队得到 $R$ 分或者比赛过去 $T$ 秒，比赛结束。计算比赛结束后 $R \times (R+2)$ 个得分的出现概率。

### 思路

一开始设 $dp_{t,r1,r2,i}$，表示比赛进行到 $t$ 秒，比分为 $r1:r2$，球在第 $i$ 个球员上的概率。

发现时间复杂度是 $O(TR^2N^2)$，超时了，而且好像不能优化。

换一种设法。设 $dp_{t,r1,r2,0/1}$，表示比赛进行到 $t$ 秒，比分为 $r1:r2$，球在第 $i$ 队的 1 号球员上的概率。再设置几个辅助数组。设 $gw_{0/1,0/1,t}$ 和 $gl_{0/1,0/1,t}$ 表示球一开始在第 0/1 队的 1 号球员手上，经过 $t$ 秒后由 0/1 队的球员射出，得分和不得分的概率分别是多少。发现 $gw$ 和 $gl$ 也不好直接求。就再设 $b_{0/1,t,i}$ 表示球一开始在 0/1 队的 1 号球员手上，经过了 $t$ 秒，球到达了 $i$ 号球员的手上的概率。可以用 $b$ 数组求得 $gw$ 和 $gl$，然后枚举 $dp_{t,r1,r2,0/1}$，枚举下一次进球要花几秒，就可以转移了。

至于最后的答案，只需要考虑每一个  $dp_{t,r1,r2,0/1}$ 时经过 $T-t$ 秒没人进球的概率是多少，累计到答案里，再把 $dp_{t,R,r2,0/1}$ 和 $dp_{t,r1,R,0/1}$ 算上就可以了。

时间复杂度 $O(TR^2N)$。

### 代码

```cpp
#include<algorithm>
#include<iostream>
#include<cstring>
#include<cstdio>
#include<cmath>
#define RR 13
#define NN 509
#define TT 509
using namespace std;
typedef long long ll;
char chart; bool fushu;
template <typename T> void read(T &a) { a=fushu=0; do chart=getchar(); while((chart<48||chart>57)&&chart!='-'); if(chart=='-') fushu=1,chart=getchar(); do a=(a<<1)+(a<<3)+(chart^48),chart=getchar(); while(chart>47&&chart<58); if(fushu) a=-a; return ; }
template <typename T,typename ...Args> void read(T &a,Args &...args) { read(a); read(args...); return ; }
int n,r,T,f[NN][NN]={},e[NN][NN]={};
double p[NN]={},fen[NN]={},b[2][TT][NN]={},g[2][TT]={},gw[2][2][TT]={},gl[2][2][TT]={},dp[TT][RR][RR][2]={},ans[RR][RR]={};
int main()
{
//	freopen("soccer.in","r",stdin);
//	freopen("soccer.out","w",stdout);
	int i,j,s,t,pi,r1,r2;
	read(n,r,T);
	for(i=1;i<=2*n;++i) {
		scanf("%lf%d%d",&p[i],&f[i][0],&e[i][0]);
		for(j=1;j<=f[i][0];++j) {
			read(f[i][j]);
			if(i>n)
				f[i][j]+=n;
		}
		for(j=1;j<=e[i][0];++j) {
			read(e[i][j]);
			if(i<=n)
				e[i][j]+=n;
		}
		fen[i]=1.0/(1+f[i][0]+e[i][0]);
	}
	b[0][0][1]=1,b[1][0][n+1]=1;
	for(s=0;s<2;++s)
		for(t=0;t<=T;++t)
			for(pi=1;pi<=2*n;++pi) {
				for(i=1;i<=f[pi][0];++i)
					b[s][t+1][f[pi][i]]+=b[s][t][pi]*fen[pi];
				for(i=1;i<=e[pi][0];++i)
					b[s][t+1][e[pi][i]]+=b[s][t][pi]*fen[pi];
				g[s][t]+=b[s][t][pi];
				gl[s][pi>n][t+1]+=b[s][t][pi]*fen[pi]*(1-p[pi]);
				gw[s][pi>n][t+1]+=b[s][t][pi]*fen[pi]*p[pi];
			}
	dp[0][0][0][0]=1;
	for(t=0;t<T;++t) {
		for(r1=0;r1<r;++r1)
			for(r2=0;r2<r;++r2)
				for(s=0;s<2;++s) {
					for(i=1;t+i<=T;++i)
						dp[t+i][r1][r2][0]+=dp[t][r1][r2][s]*gl[s][1][i],
						dp[t+i][r1][r2][1]+=dp[t][r1][r2][s]*gl[s][0][i],
						dp[t+i][r1][r2+1][0]+=dp[t][r1][r2][s]*gw[s][1][i],
						dp[t+i][r1+1][r2][1]+=dp[t][r1][r2][s]*gw[s][0][i];
					ans[r1][r2]+=dp[t][r1][r2][s]*g[s][T-t];
				}
		for(i=0;i<r;++i)
			ans[r][i]+=dp[t][r][i][0]+dp[t][r][i][1],
			ans[i][r]+=dp[t][i][r][0]+dp[t][i][r][1];
	}
	for(r1=0;r1<=r;++r1)
		for(r2=0;r2<=r;++r2)
			ans[r1][r2]+=dp[T][r1][r2][0]+dp[T][r1][r2][1];
	for(r1=0;r1<=r;++r1)
		for(r2=0;r2<=r;++r2)
			if(r1!=r||r2!=r)
				printf("%.10lf\n",ans[r1][r2]);
}
```

### 后记

复制题解时只复制了代码，后来修正过来了。
