## 简化题目

给出 $N$ 个点 $Star_i$，坐标为 $L_i$（你一开始在 $0$ 坐标），你一开始有 $M$ 个商品，任意两点之间通行代价恒为 $2$ 个燃料，你停靠在 $Star_i$ 时你可以恰好卖掉 $A_i$ 个商品并获得 $B_i$ 的贡献，或者买燃料（买一个会造成 $P_i$ 的代价，为 $0$ 则没有燃料卖），两种选择可同时存在，也可一个没有，但是停靠必会造成 $F_i$ 的代价，不能一次性走距离大于 $L_0$ 的两点（一次性：中间没有任何停靠），你一开始有 $R$ 个燃料（最多也只能补充到 $R$ 个燃料），问在获得贡献最多的前提下，使代价最少。

**注意：本题获得贡献的最佳路径是抛开其他燃料、距离因素考虑，如果考虑这些因素无法满足最佳路径则输出"Poor Coke!"**

**题目保证只有一种获得最多贡献的方法。**

## 切入

首先看数据范围，$R$ 那么大，但是我们至多只会消耗 $2N$ 个燃料，所以 $R$ 的范围跟 $N$ 同级，大概 $2000$ 的范围，$L_0$ 也很小，只有 $100$ 的范围。

由：**题目保证只有一种获得最多贡献的方法。** 启发我们先找出这条最优路径的点的选择方案。

因为良心题目抛开了燃料、距离的因素，所以可以直接用背包统计。

```c++
memset(dp,-0x3f,sizeof(dp)),dp[0][0]=0;
for(int i=1;i<=n;i++){ //背包板子
	for(int j=0;j<=m;j++){
		dp[i][j]=dp[i-1][j];
		if(j>=a[i]&&dp[i-1][j-a[i]]>=0) dp[i][j]=max(dp[i][j],dp[i-1][j-a[i]]+b[i]);
	}
}
int cur=0; //求出最优方案消耗的商品数量
for(int i=0;i<=m;i++){
	if(dp[n][i]>dp[n][cur]) cur=i;
}
furry=dp[n][cur]; //只是记录答案用于之后输出
for(int i=n;i>=1;i--){ //找方案
	if(dp[i][cur]!=dp[i-1][cur]) vis[i]=true,cur-=a[i]; //说明存在dp[i][cur]从dp[i-1][cur-a[i]]转移过来，即选当前点是最优方案
}
```

然后开始考虑最小代价。

## 状态转移

可能我题目写的比较概括了，所以可以直接设位置、油量的两位状态。

原题目还要将距离与位置稍加转换，但是也并不难。

于是我们设 $f_{i,j}$ 表示到点 $i$ 且当前油量为 $j$ 的最小花费。

如果我们从位置 $k$ 一次性飞到 $j$，则要满足两点距离不大于 $L_0$，即 $L_j-L_k ≤ L_0$，然后 $f_{i,j}$ 就可以从 $f_{k,j+2}$ 转移过来（一次飞行消耗 $2$ 个单位燃料），停靠时必然要产生的 $F_i$ 代价也要算上。

$$f_{i,j}=\min f_{k,j+2} + F_i$$

然后就是买燃料的转移，设补充前燃料为 $l$，则有：

$$f_{i,j}=f_{i,l}+(j-l)×P_i$$

然后这题做完了~ qwq

## 优化

观察发现状态是 $O(n^2)$ 级别的，复杂度 $O(n^3)$ 级别的，$T$ 飞了，要优化。

观察：

$$f_{i,j}=\min f_{k,j+2} + F_i$$

条件为： $L_j-L_k ≤ L_0$，这个 $L_j-L_k$ 明显满足单调性，可以用单调队列维护，于是对于每个燃料数量 $j$ 都开个单调队列维护即可。

```
for(int j=0;j<=R-2;j++){
	while(head[j+2]<=tail[j+2]&&dis[i]-dis[q[j+2][head[j+2]]]>L) head[j+2]++;
	if(head[j+2]<=tail[j+2]) f[i][j]=f[q[j+2][head[j+2]]][j+2]+F[i];
}
```

对于：

$$f_{i,j}=f_{i,l}+(j-l)×P_i$$

拆开后得：

$$f_{i,j}=(f_{i,l}-l×P_i)+j×P_i$$

可以记录前缀 $f_{i,l}-l×P_i$ 最小值转移。

```
if(p[i]){
	ll minn=f[i][0];
	for(int j=1;j<=R;j++){
		minn=min(minn,f[i][j]-1ll*j*p[i]);
		f[i][j]=min(f[i][j],minn+1ll*j*p[i]);
	}		
}
```

还有些细节，如果当前为必选点（最优方案中的点），那下一个点必须从这个点转移，此时就要清空所以单调队列，并插入当前点为第一个点。

```
if(vis[i]){ //必选点标记
	for(int j=0;j<=R;j++) head[j]=1,tail[j]=0;
}
for(int j=0;j<=R;j++){
	while(head[j]<=tail[j]&&f[q[j][tail[j]]][j]>=f[i][j]) tail[j]--;
	q[j][++tail[j]]=i;
}
```

然后这题就解决了，最后求个答案即可。

## Code

```
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define uint unsigned int
#define i128 __int128
#define ld long double
#define fir first
#define sec second
#define pii pair<int,int>
#define pll pair<ll,ll>
#define ls(x) (x<<1)
#define rs(x) (x<<1|1)
#define lowbit(x) (x&-x)
using namespace std;
char buf[1<<25],*p1=buf,*p2=buf;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<25,stdin),p1==p2)?EOF:*p1++)
template<class T>
T read(T&x){
	x=0;bool f=false;char ch=getchar();
	while(!isdigit(ch)) f|=!(ch^'-'),ch=getchar();
	while(isdigit(ch)) x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	if(f) x=-x;return x;
}
int reads(char*s){
	char ch=getchar();int len=0;
	while(ch==' '||ch=='\n'||ch=='\r') ch=getchar();
	while(ch!=' '&&ch!='\n'&&ch!=EOF&&ch!='\r') s[len++]=ch,ch=getchar();
	s[len]='\0';return len;
}
template<class T>
void write(T x){
	if(x<0) putchar('-'),x=-x;
	if(x<10) putchar(x+'0');
	else write(x/10),putchar(x%10+'0');
}
template<class T>
inline void writes(T x,int l,int r){for(int i=l;i<=r;i++) putchar(x[i]);}
template<class T>
inline void write(T x,char ch){write(x),putchar(ch);}
const int N=2e3+10,INF=0x3f3f3f3f;
int q[N][N],dis[N],a[N],b[N],p[N],F[N],n,m,R,L;
ll dp[N][N],f[N][N],furry,ans=INF;
int head[N],tail[N];
bool vis[N];
int main(){
	read(n),read(m),read(R),read(L);
	if(R>2*n) R=2*n;
	for(int i=1;i<=n;i++) read(a[i]),read(b[i]),read(dis[i]),read(p[i]),read(F[i]);
	for(int i=1;i<=n;i++){
		if(dis[i]-dis[i-1]>L){printf("Poor Coke!\n");return 0;}
	}
	memset(dp,-0x3f,sizeof(dp)),dp[0][0]=0;
	for(int i=1;i<=n;i++){
		for(int j=0;j<=m;j++){
			dp[i][j]=dp[i-1][j];
			if(j>=a[i]&&dp[i-1][j-a[i]]>=0) dp[i][j]=max(dp[i][j],dp[i-1][j-a[i]]+b[i]);
		}
	}
	int cur=0;
	for(int i=0;i<=m;i++){
		if(dp[n][i]>dp[n][cur]) cur=i;
	}
	furry=dp[n][cur];
	for(int i=n;i>=1;i--){
		if(dp[i][cur]!=dp[i-1][cur]) vis[i]=true,cur-=a[i];
	}
	memset(f,0x3f,sizeof(f)),f[0][R]=0;
	for(int i=0;i<=R;i++) tail[i]=0,head[i]=1;
	q[R][++tail[R]]=0;
	for(int st=0,i=1;i<=n;i++){
		for(int j=0;j<=R-2;j++){
			while(head[j+2]<=tail[j+2]&&dis[i]-dis[q[j+2][head[j+2]]]>L) head[j+2]++;
			if(head[j+2]<=tail[j+2]) f[i][j]=f[q[j+2][head[j+2]]][j+2]+F[i];
		}
		if(p[i]){
			ll minn=f[i][0];
			for(int j=1;j<=R;j++){
				minn=min(minn,f[i][j]-1ll*j*p[i]);
				f[i][j]=min(f[i][j],minn+1ll*j*p[i]);
			}
		}
		if(vis[i]){
			for(int j=0;j<=R;j++) head[j]=1,tail[j]=0;
		}
		for(int j=0;j<=R;j++){
			while(head[j]<=tail[j]&&f[q[j][tail[j]]][j]>=f[i][j]) tail[j]--;
			q[j][++tail[j]]=i;
		}
	}
	for(int i=0;i<=R;i++) ans=min(ans,f[n][i]);
	if(ans==INF) printf("Poor Coke!\n");
	else write(furry,' '),write(furry-ans,'\n');
	return 0;
}
```
