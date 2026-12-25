## #2731. 「JOISC 2016 Day 1」棋盘游戏



### 题意：

- JOI 君有一个棋盘，棋盘上有 $n$ 行 $3$ 列 的格子。JOI 君有若干棋子，并想用它们来玩一个游戏。初始状态棋盘上至少有一个棋子，也至少有一个空位。

  游戏的目标是：在还没有放棋子的格子上依次放棋子，并填满整个棋盘。在某个格子上放置棋子必须满足以下条件之一：

  1. 这个格子的上下一格都放有棋子；
  2. 这个格子的左右一格都放有棋子。

  JOI 君想知道有多少种从初始状态开始，并达到游戏目标的方案，这个答案可能会非常大。请你帮 JOI 君算出这个答案，并对 $10^9+7$ 取模。



### 解法：

- 关键在于每个棋子出现的时间，发挥惊人的联想，发现和这样一道题很想：

  - $n$ 个数组成的排列，我们钦定了 $p_i\lt p_{i+1}$ 或者 $p_{i}\gt p_{i+1}$，求方案数。

  仔细分析这题的性质：

  - 对于第 $1,3$ 行，如果出现长度 $\geq 2$ 的 `xx` 或者首尾是 `x`，就无解了。

    这样就保证了，$1,3$ 行中的所有 `x`，任意时刻都可以变为 `o`。

  题目中的关键是在于计算棋子出现顺序的方案数，而不是用左右填或者上下填，直接计数会记重。

  为不重不漏，我们钦定，如果上下、左右都能填，我们认为这是用上下填的。

  难点、关键在于第二行，我们对第二行 DP，根据联想的题目、数据范围、排列计数，可以想到这样的一个 DP。

  - 设 $f_{i,j}$ 表示考虑完前 $i$ 列，最后一列的第二个数，在前 $i$ 列的所有 `x` 中是第 $j$ 个放的。如果这个位置本身就是 `o`，则记录在 $f_{i,0}$ 中。

    为了区分上下、左右，我们加一维变成 $f_{i,j,0/1}$。如果是 $1$ 则表示只能从左右转移。

  转移仔细分析一下就可以前缀和优化简单做完了。

  具体的：

  - 如果这个位置本身就是 `o`，则从前面所有位置转移到 $f_{i,0,0}$。

  - 如果这个位置本身是 `x`，且转移到 $f_{i,j,0}$：

    如果是从 $f_{i-1,k,1}$ 而来的，合法的 $k$ 是一个后缀。

    如果是从 $f_{i-1,k,0}$ 而来的，所有 $k$ 都合法。

  - 如果这个位置本身是 `x`，且转移到 $f_{i,j,1}$。

    则只能从 $f_{i-1,k,0}$ 转移而来，且合法的 $k$ 是一个前缀。

    由于我们强制要求只能左右，因此上下至少一个 `x` 是在当前位置之后放置的。

    分上下 `x` 的个数讨论，如果只有一个则只能在后面，有两个还需要分一个前一个后、两个后处理。

  上面的转移都是要带上一个系数的。

  总复杂度 $O(n^2)$。



### 代码：

```cpp
#include<bits/stdc++.h>
//#include<ext/pb_ds/assoc_container.hpp>
#define pii pair<int,int>
#define fi first
#define se second
#define MP make_pair
//#define int long long
#define rep(i,j,k) for(int i=(j);i<=(k);i++)
#define per(i,j,k) for(int i=(j);i>=(k);i--)
#define SZ(v) (int)v.size()
#define ALL(v) v.begin(),v.end()
#define eb emplace_back
#define ep emplace
#define FIO(x) freopen(#x".in","r",stdin);freopen(#x".out","w",stdout);
typedef long long ll;
typedef unsigned long long ull;
typedef double db;
typedef long double ldb;
//typedef __int128 lll;
//typedef unsigned __int128 ulll;
using namespace std;
//using namespace __gnu_pbds;
bool Mbe;

//char buf[1<<20],*p1,*p2;
//#define getchar() (p1 == p2 && (p2 = (p1 = buf) + fread(buf,1,1<<20,stdin), p1 == p2) ? 0 : *p1++)
int read(){
	int s=0,f=1;
	char c=getchar();
	while(c<'0'||c>'9')f^=(c=='-'),c=getchar();
	while(c>='0'&&c<='9')s=s*10+c-'0',c=getchar();
	return f?s:-s;
}
template<typename T>void chkmin(T&x,T y){if(y<x)x=y;}
template<typename T>void chkmax(T&x,T y){if(y>x)x=y;}
//int fpow(int x,int k=mod-2){
//	int res=1;
//	for(;k;k>>=1){
//		if(k&1)res=(ll)res*x%mod;
//		x=(ll)x*x%mod;
//	}
//	return res;
//}

const int N=2005,mod=1e9+7;
int fplus(int x,int y){return x+y>=mod?x+y-mod:x+y;}
void Fplus(int&x,int y){x=fplus(x,y);}
int fminus(int x,int y){return x-y<0?x+mod-y:x-y;}
void Fminus(int&x,int y){x=fminus(x,y);}
int n,a[3][N],f[N][N*3][2],g[N*3][2];
char ch[N];
int A(int x,int y){
	if(!y)return 1;
	if(y==1)return x;
	return x*(x-1);
}

bool Med;
signed main(){
	fprintf(stderr,"%.3lfMb\n",(&Mbe-&Med)/1024./1024.);
	n=read();
	rep(i,0,2){
		scanf("%s",ch+1);
		rep(j,1,n)a[i][j]=ch[j]=='x';
	}
	rep(i,0,2)a[i][0]=a[i][n+1]=1;
	rep(i,1,n)if(a[0][i]&&(a[0][i-1]||a[0][i+1]))printf("0\n"),exit(0);
	rep(i,1,n)if(a[2][i]&&(a[2][i-1]||a[2][i+1]))printf("0\n"),exit(0);
	f[0][0][0]=1;
	int cnt=0;
	rep(i,1,n){
		memset(g,0,sizeof g);
		rep(o,0,1)per(j,cnt,0)g[j][o]=fplus(g[j+1][o],f[i-1][j][o]);
		int c=a[0][i]+a[2][i];
		cnt+=c+a[1][i];
		if(!a[1][i]){
			f[i][0][0]=(ll)A(cnt,c)*(g[0][0]+g[0][1])%mod;
		}else{
			rep(j,1,cnt)f[i][j][0]=(ll)((j>=c?g[j-c][1]:0)+g[0][0])*A(j-1,c)%mod;
			if(c==1)rep(j,1,cnt)f[i][j][1]=(ll)(cnt-j)*fminus(g[0][0],g[j][0])%mod;
			if(c==2)rep(j,1,cnt)f[i][j][1]=((ll)A(cnt-j,2)*fminus(g[0][0],g[j][0])+(ll)(j-1)*(cnt-j)*2*fminus(g[0][0],g[j-1][0]))%mod;
		}
	}
	int ans=0;
	rep(i,0,cnt)Fplus(ans,f[n][i][0]);
	printf("%d\n",ans);
	return 0;
}
```
