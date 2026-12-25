[原题链接](https://www.luogu.com.cn/problem/P14157)

~~不是，官方做法在搞什么哇？~~

从链入手，每个点 $x$ 肯定选 $\min\limits_{0\leq i\leq\mathrm{dep}_x}a_i$（令 $\mathrm{dep}_1=0$）。

那对于树，初始时每个点同样这么算。

然后考虑在每个点 $X$ 上的合并：

![](https://cdn.luogu.com.cn/upload/image_hosting/n20ghran.png)

考虑当前绿线这层的更新，设其深度为 $D$。

而灰线显示了可以使用的 $a$ 数组的一段区间 $a[D-\mathrm{dep}_x,D]$。

所以有 $F_{x,D}=\min\left\{F_{y,D}+F_{y',D},\min\limits_{D-\mathrm{dep}_x\leq i\leq D}a_i\right\}$，$F_{x,D}$ 是点 $x$ 子树内染满深度 $D$ 的最小代价。

由于 $D$ 的有效更新数量比新加的子树 $Y'$ 的深度小，长剖即可，对上式枚举更新。

时间复杂度 $O(n\log n)$ 或 $O(n)$，取决于你式子中算 $\text{RMQ}$ 的复杂度。

代码（即便写 $\text{ST}$ 表也一发最优解，包括 $\text{QOJ}$ 上）：
```cpp
#include<bits/stdc++.h>
using namespace std;

typedef unsigned int uint;
typedef unsigned long long ull;
const int N=1e5+10;
int n;
int h[N],nextn[N<<1],to[N<<1],edg;
inline void adde(int x,int y){
	to[++edg]=y,nextn[edg]=h[x],h[x]=edg;
}
int dep[N],mxl[N],son[N];
ull ff[N],*f[N],*f_;
int Mn[17][N];
inline ull Min(int l,int r){
	static int d;d=__lg(r-l+1);
	return min(Mn[d][l],Mn[d][r-(1<<d)+1]);
}
void pre_dfs(int x,int anc){
	int i,y;dep[x]=dep[anc]+1; 
	for(i=h[x];y=to[i];i=nextn[i])if(y!=anc){
		pre_dfs(y,x);
		if(mxl[y]>mxl[x])mxl[x]=mxl[y],son[x]=y;
	}
	++mxl[x];
}
void re_dfs(int x,int anc){
	int i,y;
	f[x]=f_++;if(son[x])re_dfs(son[x],x);
	for(i=h[x];y=to[i];i=nextn[i])
		if(y!=anc&&y!=son[x])re_dfs(y,x);
}
void solve(int x,int anc){
	int i,y,j,L;
	if(y=son[x])solve(y,x),++f[x];
	for(i=h[x];y=to[i];i=nextn[i])if(y!=anc&&y!=son[x]){
		solve(y,x);L=mxl[y];
		for(j=0;j!=L;++j)f[x][j]=
			min(f[x][j]+f[y][j],Min(j+1,dep[x]+j));
	}
	if(son[x])--f[x];
	*f[x]=Min(0,dep[x]-1);
}
void main_(){
	cin>>n;int i,x,y;ull ans;
	for(i=0;i!=n;++i)cin>>Mn[0][i];
	for(x=y=1;y!=17;++y,x<<=1)for(i=n-(x<<1);i>=0;--i)
		Mn[y][i]=min(Mn[y-1][i],Mn[y-1][i+x]);
	memset(h+1,0,n<<2),edg=0;
	memset(mxl+1,0,n<<2),f_=ff;
	memset(son+1,0,n<<2),ans=0;
	for(i=1;i!=n;++i)cin>>x>>y,adde(x,y),adde(y,x);
	pre_dfs(1,0);
	re_dfs(1,0);
	solve(1,0);
	for(i=0;i!=mxl[1];++i)ans+=f[1][i];
	cout<<ans<<'\n';
}
int main(){
	int T;cin>>T;while(T--)
	main_();
}
```
