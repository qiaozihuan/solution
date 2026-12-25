先考虑 $k=0$ 的情况，发现当确定一条边之后，会分成左右两个独立的子问题，因为这条边之后永远不可以跨越。因此考虑区间 dp，记录 $f_{l,r,0/1}$ 表示考虑区间 $[l,r]$，当前在左端点或右端点的答案，枚举下一条边到哪个点即可转移。

$k=1$ 的情况意味着第一条边可以被跨一次，我们画一下图发现路线一定形如这种结构：
![无标题.png](https://cdn.luogu.com.cn/upload/image_hosting/fy0rcgh3.webp)

从 $st$ 出发经过第一条红边到达 $ed$，然后经过连续的递增蓝色路径，到达最远的能到 $x$ 的点跨越红边到达 $x$，再递归到两边的区间。

我们枚举 $st,ed,x$，蓝色路径可以对每个起点预处理单调最长路径，查询时只需要查前缀 $\max$ 即可，而橙色部分就是之前处理的区间 dp。

代码细节比较多：

```
#include<bits/stdc++.h>
using namespace std;
const int N=1005,INF=0x3f3f3f3f;
int n,k;
vector<int>e[N];
bool Get[N][N];
int f[N][N][2],g[N],up[N][N],down[N][N];
int id(int x){
	return (x>n?x-n:x);
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cin>>n>>k;
	for(int i=1;i<=n;++i){
		int x;
		while(cin>>x&&x){
			if(i!=x){
				Get[i][x]=1;
				e[i].push_back(x);
			}
		}
	}
	for(int len=2;len<=n;++len){
		for(int l=1;l+len-1<=2*n;++l){
			int r=l+len-1;
			for(int k:e[id(l)]){
				if(k>l&&k<=r)f[l][r][0]=max(f[l][r][0],max(f[l+1][k][1],f[k][r][0])+1);
				if(k+n>l&&k+n<=r)f[l][r][0]=max(f[l][r][0],max(f[l+1][k+n][1],f[k+n][r][0])+1);
			}
			for(int k:e[id(r)]){
				if(k>=l&&k<r)f[l][r][1]=max(f[l][r][1],max(f[l][k][1],f[k][r-1][0])+1);
				if(k+n>=l&&k+n<r)f[l][r][1]=max(f[l][r][1],max(f[l][k+n][1],f[k+n][r-1][0])+1);
			}
		}
	}
	int ans=0,P=1;
	for(int i=1;i<=n;++i){
		if(f[i][i+n-1][0]>ans)ans=f[i][i+n-1][0],P=i;
	}
	if(!k){
		cout<<ans<<"\n"<<P<<"\n";
		return 0;
	}
	for(int ed=1;ed<=2*n;++ed){
		for(int p=1;p<=2*n;++p)up[ed][p]=down[ed][p]=-INF;
		up[ed][ed]=down[ed][ed]=0;
		for(int p=ed;p<min(2*n,ed+n-1);++p){
			if(up[ed][p]<0)continue;
			for(int v:e[id(p)]){
				int q=v;
				if(q<=p)q+=n;
				if(q>p&&q<ed+n&&q<=2*n)up[ed][q]=max(up[ed][q],up[ed][p]+1);
			}
		}
		for(int p=ed;p>max(1,ed-n+1);--p){
			if(down[ed][p]<0)continue;
			for(int v:e[id(p)]){
				int q=v+n;
				if(q>=p)q=v;
				if(q<p&&q>ed-n&&q>=1)down[ed][q]=max(down[ed][q],down[ed][p]+1);
			}
		}
	}
	for(int ed=1;ed<=n;++ed){
		for(int x=1;x<=n;++x){
			int idx=x;
			if(x==ed)continue;
			if(idx<ed)idx+=n;
			for(int i=0;i<=2*n+1;++i)g[i]=-INF;
			for(int p=ed+1;p<idx;++p){
				if(Get[id(p)][x])g[p]=up[ed][p];
			}
			for(int st=ed+1;st<idx;++st){
				g[st]=max(g[st],g[st-1]);
				if(!Get[id(st)][ed])continue;
				int val=g[st-1]+2+max(f[st+1][(x>=st+1?x:idx)][1],f[x][(ed-1>=x?ed-1:ed-1+n)][0]);
				if(val>ans)ans=val,P=id(st);
			}
		}
	}
	for(int ed=1;ed<=n;++ed){
		for(int x=1;x<=n;++x){
			int ied=ed;
			if(x==ed)continue;
			if(ied<x)ied+=n;
			for(int i=0;i<=2*n+1;++i)g[i]=-INF;
			for(int p=ied-1;p>x;--p){
				if(Get[id(p)][x])g[p]=down[ied][p];
			}
			for(int st=ied-1;st>x;--st){
				g[st]=max(g[st],g[st+1]);
				if(!Get[id(st)][ed])continue;
				int val=g[st+1]+2+max(f[x][(st-1>=x?st-1:st+n-1)][0],f[ed+1][(x>=ed-1?x:x+n)][1]);
				if(val>ans)ans=val,P=id(st);
			}
		}
	}
	cout<<ans<<"\n"<<P<<"\n";
	return 0;
}

```
