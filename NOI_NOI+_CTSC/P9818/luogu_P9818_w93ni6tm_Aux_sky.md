时限 $4s$ ，给的很充裕，考虑猫树分治。

先考虑朴素的DP，设 $f_{i,j}$ 为前 $i$ 个可重集中选择的 $\prod m \le j$ 的最大力量值总和，把询问离线下来，分治过程中对于每一个询问找到第一个被其横跨左右两边的区间，在那个地方处理这个询问。形式化地，找到第一个区间 $[L,R]$ 使得 $l\in[L,mid]$ ，$r\in(mid,R]$ ，计算 $\forall x\in[L,mid]$ 中 $[x,mid]$ 的后缀DP值，以及 $\forall x\in(mid,R]$ 中 $(mid,x]$ 的前缀DP值，对于每个询问合并左右两端的答案即可，容易做到 $O(totv\log{n}+qv)$ 。

考虑优化，我们发现第二维是 $\prod m$ 的形式，不妨换一种DP思路，将其转化成 $\displaystyle \lfloor\frac{v}{\prod m}\rfloor$ 的形式。也就是说，我们设 $f_{i,j}$ 为前 $i$ 个可重集中选择的 $\lfloor\frac{v}{\prod m}\rfloor \ge j$ 的最大力量值总和，容易发现两种转移是等价的，并且由于 $\displaystyle\lfloor\frac{v}{x}\rfloor$ 的取值只有 $2\sqrt{v}$ 种，我们的DP状态也被优化到了只有 $n\sqrt{v}$ 种！

转移是简单的，时间复杂度 $O(tot\sqrt{v}\log{n}+q\sqrt{v})$，足以通过此题。

注意询问数量 $q \le 2\times10^5$ 。
::::success[**代码实现**]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define R register
#define in inline
const int N=1e5+5,M=2e5+5;
int val[N],id[N],n,V,f[N][700],cnt,ans[M],m[N],Q;
struct node{int x,y;};
struct query{int l,r,id;};
vector<node>v[N];
vector<query>q[N<<2];
void insert(int l,int r,int x,query s){
	if(l==r){
		q[x].push_back(s);
		return;
	}
	int mid((l+r)>>1);
	if(s.r<=mid)insert(l,mid,x<<1,s);
	else if(s.l>mid)insert(mid+1,r,x<<1|1,s);
	else q[x].push_back(s);
}
void init(int x){
	for(int j=1;j<=cnt;++j)f[x][j]=0;
	for(int i=1;i<=m[x];++i)
		for(int j=cnt;j;--j)
			if(val[j]>=v[x][i].y){
				int t=id[val[j]/v[x][i].y];
				f[x][t]=max(f[x][t],v[x][i].x);
			}
	for(int j=2;j<=cnt;++j)
		f[x][j]=max(f[x][j],f[x][j-1]);
}
void solve(int l,int r,int x){
	if(l==r){
		if(!q[x].size())return;
		int res(0);
		for(int i=1;i<=m[l];++i)
			if(v[l][i].y<=V)res=max(res,v[l][i].x);
		for(auto p : q[x])
			ans[p.id]=res;
		return;
	}
	int mid((l+r)>>1);
	solve(l,mid,x<<1);
	solve(mid+1,r,x<<1|1);
	if(!q[x].size())return;
	init(mid),init(mid+1);
	for(int i=mid-1;i>=l;--i){
		for(int k=1;k<=cnt;++k)f[i][k]=f[i+1][k];
		for(int j=1;j<=m[i];++j)
			for(int k=1;k<=cnt;++k)
				if(val[k]>=v[i][j].y){
					int t=id[val[k]/v[i][j].y];
					f[i][t]=max(f[i][t],f[i+1][k]+v[i][j].x); 
				}
		for(int j=2;j<=cnt;++j)
			f[i][j]=max(f[i][j],f[i][j-1]);
	}
	for(int i=mid+2;i<=r;++i){
		for(int k=1;k<=cnt;++k)f[i][k]=f[i-1][k];
		for(int j=1;j<=m[i];++j)
			for(int k=1;k<=cnt;++k)
				if(val[k]>=v[i][j].y){
					int t=id[val[k]/v[i][j].y];
					f[i][t]=max(f[i][t],f[i-1][k]+v[i][j].x);
				}
		for(int j=2;j<=cnt;++j)
			f[i][j]=max(f[i][j],f[i][j-1]);
	}
	for(auto p : q[x])
		for(int l=1,r=cnt;l<=cnt;++l){
			while(val[l]<(V/val[r]))--r;
			ans[p.id]=max(ans[p.id],f[p.l][l]+f[p.r][r]);
		}
}
int main(){
	scanf("%d%d",&n,&V);
	for(int l=1,r;l<=V;l=r+1){
		r=V/(V/l);
		++cnt;
		val[cnt]=V/l;
		id[V/l]=cnt;
	}
	for(int i=1;i<=n;++i){
		scanf("%d",&m[i]);
		v[i].resize(m[i]+1);
		for(int j=1;j<=m[i];++j)
			scanf("%d%d",&v[i][j].x,&v[i][j].y);
	}
	scanf("%d",&Q);
	for(int i=1,l,r;i<=Q;++i){
		scanf("%d%d",&l,&r);
		insert(1,n,1,{l,r,i});
	}
	solve(1,n,1);
	for(int i=1;i<=Q;++i)
		printf("%d\n",ans[i]);
	return 0;
}
```

::::
