# Solution

一道比较简单的题目，来说说我是怎么自己发现规律并且做出来的。

我们分析一下最后图形的一些性质。设 $col_{i,j}$ 为第 $i$ 行第 $j$ 列的马赛克的颜色（我们从 $1$ 开始编号，$0$ 是白 $1$ 是黑）

1. $\forall i,j \ge 2$，$col_{i,j}col_{i+1,j} = col_{i,j}col_{i,j+1} = 0$（即，不存在相邻的黑格）。
2. 考虑第三行的格子，**最长连续白格不超过 $2$ 个**。第二行不存在连续黑格，考虑它的形态是若干个黑格里面插入了很多白段。再次移动到第三行，显然不会出现 $3$ 个连续白格（否则第二行会对应相邻黑格）。
3. 对于 $i,j \ge 3$，如果 $col_{i,j} = 1$，则 $col_{i+1,j+1} = 3$。这是因为，显然有 $col_{i+1,j} = col_{i,j+1} = 0$。
4. 对于 $i,j \ge 4$，如果 $col_{i,j} = 1$，则 $col_{i-1,j-1} = 1$。这是因为，必定有 $col_{i-1,j} = col_{i,j-1} = 0$。若 $col_{i-1,j-1}=0$，则 $col_{i-2,j} = 1$，得出 $col_{i-2,j-1}= 0$。因此第 $j-1$ 列有连续 $3$ 个白格，这已经与性质 $3$ 矛盾。

$3$ 和 $4$ 两个性质告诉我们：$\forall i,j \ge 4$，$col_{i,j} = col_{i-1,j-1}$。

因此我们可以暴力计算前 $3$ 行和前 $3$ 列，再把右下角的矩形按照斜线投影到 $x=3$ 和 $y=3$ 两条线上，用前缀和计算。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=200000+10;
ll n,q,xl[MAXN],xr[MAXN],yl[MAXN],yr[MAXN],colu[MAXN],cold[MAXN];
ll pre1[MAXN<<1],pre2[MAXN<<1],res[MAXN];
vector<ll> subtask(void) {
	int pre[5001][5001];
	memset(pre,0,sizeof(pre));
	ffor(i,1,n) pre[1][i]=colu[i];
	ffor(i,1,n) pre[i][1]=cold[i];
	ffor(i,2,n) ffor(j,2,n) if(!pre[i-1][j]&&!pre[i][j-1]) pre[i][j]=1;
	ffor(i,1,n) ffor(j,1,n) pre[i][j]=pre[i-1][j]+pre[i][j-1]-pre[i-1][j-1]+pre[i][j];
	vector<ll> ans;
	ffor(i,1,q) ans.push_back(pre[xr[i]][yr[i]]-pre[xl[i]-1][yr[i]]-pre[xr[i]][yl[i]-1]+pre[xl[i]-1][yl[i]-1]);
	return ans;
}
vector<int> pre[MAXN];
ll PRE(int x,int y) {
	if(x<=3||y<=3) return pre[x][y];
	return pre[3][y]+pre[x][3]-pre[3][3];
}
ll calc(int a,int b,int c,int d,int len) {
	a+=n-2,b+=n-2,c+=n-2,d+=n-2;
	vector<ll> mzx={a,b,c,d};
	sort(mzx.begin(),mzx.end());
	ll ans=(pre1[mzx[3]]-pre1[mzx[0]-1])*len;
	ans-=mzx[1]*(pre1[mzx[1]]-pre1[mzx[0]-1])-(pre2[mzx[1]]-pre2[mzx[0]-1]);
	ans-=pre2[mzx[3]]-pre2[mzx[2]-1]-mzx[2]*(pre1[mzx[3]]-pre1[mzx[2]-1]);
	return ans;
}
vector<ll> mosaic(vector<int> X,vector<int> Y,vector<int> T,vector<int> B,vector<int> L,vector<int> R) {
	vector<ll> ans;
	n=X.size(),q=T.size();
	ffor(i,1,n) colu[i]=X[i-1];
	ffor(i,1,n) cold[i]=Y[i-1];
	ffor(i,1,q) xl[i]=T[i-1]+1,xr[i]=B[i-1]+1,yl[i]=L[i-1]+1,yr[i]=R[i-1]+1;
	if(n<=5000) return subtask(); //其实为了避免特殊情况 /oh
	ffor(i,0,3) pre[i].resize(n+1);
	ffor(i,4,n) pre[i].resize(4);
	ffor(i,1,n) pre[1][i]=colu[i];
	ffor(i,1,n) pre[i][1]=cold[i];
	ffor(i,2,3) ffor(j,2,n) if(!pre[i-1][j]&&!pre[i][j-1]) pre[i][j]=1;
	ffor(i,4,n) ffor(j,2,3) if(!pre[i-1][j]&&!pre[i][j-1]) pre[i][j]=1;
	ffor(i,3,n) pre1[i-3+n-2]=pre2[i-3+n-2]=pre[i][3];
	ffor(i,3,n) pre1[3-i+n-2]=pre2[3-i+n-2]=pre[3][i];
	ffor(i,1,n) if(i<=3) ffor(j,1,n) pre[i][j]=pre[i-1][j]+pre[i][j-1]-pre[i-1][j-1]+pre[i][j];
	else ffor(j,1,3) pre[i][j]=pre[i-1][j]+pre[i][j-1]-pre[i-1][j-1]+pre[i][j];
	ffor(i,1,q) res[i]=PRE(xr[i],yr[i])-PRE(xl[i]-1,yr[i])-PRE(xr[i],yl[i]-1)+PRE(xl[i]-1,yl[i]-1);
	ffor(i,1,n+n-5) pre1[i]=pre1[i-1]+pre1[i],pre2[i]=pre2[i-1]+i*pre2[i];
	ffor(i,1,q) {
		xl[i]=max(xl[i],4ll),yl[i]=max(yl[i],4ll);
		if(xl[i]>xr[i]||yl[i]>yr[i]) continue ;
		res[i]+=calc(xl[i]-yr[i],xr[i]-yr[i],xl[i]-yl[i],xr[i]-yl[i],min(xr[i]-xl[i]+1,yr[i]-yl[i]+1));
	}
	ffor(i,1,q) ans.push_back(res[i]);
	return ans;
}
```
