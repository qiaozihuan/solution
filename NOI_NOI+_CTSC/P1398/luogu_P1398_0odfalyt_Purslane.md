# Solution

代码写的有点抽象。感觉我这个做法是前缀和优化 $\rm DP$ 的集大成者。。。据说前段时间他还是黑题来着。。。

先考虑设 $Nmax_j$ 表示前 $j$ 列能画出来的最大的 $\texttt N$ 是多少。首先，使用前缀和来优化左右两个矩阵是平凡的。

如何维护中间那一大条斜线链？容易发现（如果是一整个大矩形，可以拆成一个一个小的矩形），如果当前矩形的高度为 $u$ 到 $d$，上一个矩形高度 $u'$ 到 $d'$ 应该有：

- $u' \le u$。
- $u-1 \le d' \le d$。

还是可以前缀和。

对于 $\texttt O$，枚举左边那条边，使用前缀和优化。

对于 $\texttt I$，拆分成三个部分：左边两道杠，中间一个矩形，右边两道杠。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=150+10,MAXM=500+10;
int n,m,a[MAXN][MAXM],pre[MAXN][MAXM],Nmax[MAXM],Omax[MAXM],Imax[MAXM];
int calc(int x,int X,int y,int Y) {return pre[X][Y]-pre[x-1][Y]-pre[X][y-1]+pre[x-1][y-1];}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m; ffor(i,1,n) ffor(j,1,m) cin>>a[i][j];
	ffor(i,1,n) ffor(j,1,m) pre[i][j]=pre[i-1][j]+pre[i][j-1]-pre[i-1][j-1]+a[i][j];
	
	int dp[MAXN][MAXN][MAXM],dppre[MAXN][MAXN][MAXM],recmn[MAXN][MAXN];
	memset(recmn,0x3f,sizeof(recmn)),memset(dp,-0x3f,sizeof(dp)),memset(dppre,-0x3f,sizeof(dppre));
	ffor(j,1,m) {
		ffor(u,1,n) {
			int tmx=dppre[u][u-1][j-1];
			ffor(d,u,n) tmx=max(tmx,dppre[u][d][j-1]),dp[u][d][j]=tmx+calc(u,d,j,j);
			tmx=-0x3f3f3f3f;
			roff(d,n,u) {
				dp[u][d][j]=max(dp[u][d][j],tmx+calc(u,d,j,j));
				tmx=max(tmx,pre[d][j-1]-pre[u-1][j-1]-recmn[u][d]);
				recmn[u][d]=min(recmn[u][d],pre[d][j-1]-pre[u-1][j-1]);
			}
		}
		ffor(d,1,n) ffor(u,1,n) dppre[u][d][j]=max(dppre[u-1][d][j],dp[u][d][j]);
	}
	memset(Nmax,-0x3f,sizeof(Nmax));
	int LstL[MAXN][MAXN]; memset(LstL,-0x3f,sizeof(LstL));
	ffor(i,1,m) {
		ffor(u,1,n) ffor(d,u,n) Nmax[i]=max(Nmax[i],pre[d][i]-pre[u-1][i]+LstL[u][d]);
		ffor(d,1,n) {
			int tmx=-0x3f3f3f3f;
			roff(u,d,1) {
				LstL[u][d]=max(LstL[u][d],tmx-(pre[d][i]-pre[u-1][i]));
				tmx=max(tmx,dp[u][d][i]);
			}
		}
	}
	ffor(i,1,m) Nmax[i]=max(Nmax[i],Nmax[i-1]);
//	ffor(i,1,m) cout<<Nmax[i]<<' '; cout<<'\n';
	//处理 O
	int Ohang[MAXN][MAXN]; memset(Omax,-0x3f,sizeof(Omax)),memset(Ohang,-0x3f,sizeof(Ohang));
	ffor(j,3,m) {
		ffor(u,1,n) ffor(d,u+2,n) Omax[j]=max(Omax[j],pre[u][j-1]-pre[u-1][j-1]+pre[d][j-1]-pre[d-1][j-1]+calc(u,d,j,j)+Ohang[u][d]);
		ffor(u,1,n) ffor(d,u+2,n) Ohang[u][d]=max(Ohang[u][d],Nmax[j-3]+calc(u,d,j-1,j-1)-(pre[u][j-1]-pre[u-1][j-1]+pre[d][j-1]-pre[d-1][j-1]));
	}
	ffor(j,1,m) Omax[j]=max(Omax[j],Omax[j-1]);
//	ffor(i,1,m) cout<<Omax[i]<<' '; cout<<'\n';
	//处理 I
	int Part1[MAXN][MAXN][MAXM],Part2[MAXN][MAXN][MAXM],hmx[MAXN][MAXN];
	memset(Part1,-0x3f,sizeof(Part1)),memset(Part2,-0x3f,sizeof(Part2)),memset(hmx,-0x3f,sizeof(hmx));
	ffor(j,2,m) {
		ffor(u,1,n) ffor(d,u+2,n) Part1[u][d][j]=pre[u][j]-pre[u-1][j]+pre[d][j]-pre[d-1][j]+hmx[u][d];
		ffor(u,1,n) ffor(d,u+2,n) hmx[u][d]=max(hmx[u][d],Omax[j-1]-(pre[u][j]-pre[u-1][j]+pre[d][j]-pre[d-1][j]));	
	}
	memset(hmx,-0x3f,sizeof(hmx));
	ffor(j,1,m) {
		ffor(u,1,n) ffor(d,u+2,n) Part2[u][d][j]=max(Part2[u][d][j],hmx[u][d]+pre[d][j]-pre[u-1][j]);
		ffor(u,1,n) ffor(d,u+2,n) hmx[u][d]=max(hmx[u][d],Part1[u][d][j]-(pre[d][j]-pre[u-1][j]));
	}
	int ans=-0x3f3f3f3f; memset(hmx,-0x3f,sizeof(hmx));
	ffor(j,1,m) {
		ffor(u,1,n) ffor(d,u+2,n) ans=max(ans,pre[d][j]-pre[d-1][j]+pre[u][j]-pre[u-1][j]+hmx[u][d]);
		ffor(u,1,n) ffor(d,u+2,n) hmx[u][d]=max(hmx[u][d],Part2[u][d][j]-(pre[d][j]-pre[d-1][j]+pre[u][j]-pre[u-1][j]));
	}
	cout<<ans;
	return 0;
}
```
