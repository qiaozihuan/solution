简单的分治题。

## 一
---

看题，发现单次询问是背包问题，但是多组询问，容积很小。我们尝试从这两个特殊点入手。

首先考虑线段树，每次暴力 $O(t^2)$ 合并两个区间，复杂度达到了 $O(nt^2+q\log_2t^2)$，无法通过。但是发现线段树做法是在线的，题目却允许离线，这肯定没有把信息熵用满，因为我们如此直接的做法舍弃了询问之间的联系和性质。

这时候就可以考虑分治了，对于分治区间 $[l,r]$，记 $mid=\frac{l+r}{2}$，对于询问完全在 $[l,mid]$ 或 $[mid+1,r]$ 内的询问，继续递归分治解决，接下来只需考虑处理跨过 $mid$ 的询问即可。

从分治中点 $mid$ 开始向左，记 $f_{i,j}$ 表示考虑 $[i,mid]$ 之间的物品，占用空间为 $j$ 的最大权值，这部分是 $O(\sum len\cdot t)=O(tn\log_2n )$ 的。类似地处理出 $g_{i,j}$ 为 $[mid+1,i]$ 的最大权值。此时对于任意一个询问 $(ql,qr)$，只需要在 $f,g$ 中对应查询合并即可。

注意这里的合并并不是 $O(t^2)$ 的，因为我们只需要获得合并后背包的前缀点值的最大值，显然可以分别算出 $f,g$ 的第二维上的前缀 $\max$，然后就可以 $O(t)$ 获得答案了。

## 二
---

总时间复杂度 $O(tn\log_2n+qt)$，空间为 $O(nt)$。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <vector>
using namespace std;

int n,m;
int a[40005];
int b[40005];
int ans[200005];
int f[40005][205];
struct node{int l,r,x,id;};

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

inline void solve(int l,int r,vector <node> g){
	if(l==r){
		for(auto tmp:g) ans[tmp.id]=(tmp.x>=a[l]?b[l]:0);
		return ;
	}
	int mid=(l+r)>>1;
	vector <node> g1,g2,gg;
	for(auto tmp:g){
		if(tmp.r<=mid) g1.emplace_back(tmp);
		else if(tmp.l>mid) g2.emplace_back(tmp);
		else gg.emplace_back(tmp);
	}
	solve(l,mid,g1);
	solve(mid+1,r,g2);
	sort(gg.begin(),gg.end(),[](node p,node q){return p.r<q.r;});
	memset(f[mid+1],0,sizeof(f[mid+1]));
	for(int i=mid;i>=l;i--){
		for(int j=1;j<=200;j++) f[i][j]=f[i+1][j];
		for(int j=200-a[i];j>=0;j--) f[i][j+a[i]]=max(f[i][j+a[i]],f[i][j]+b[i]);
	}
	int h[205]={0},pos=mid+1,x[205]={0},y[205]={0};
	for(auto tmp:gg){
		while(pos<=tmp.r){
			for(int j=200-a[pos];j>=0;j--) h[j+a[pos]]=max(h[j+a[pos]],h[j]+b[pos]);
			pos++;
		}
		for(int i=1;i<=200;i++) x[i]=max(x[i-1],f[tmp.l][i]);
		for(int i=1;i<=200;i++) y[i]=max(y[i-1],h[i]);
		int mx=0;
		for(int i=0;i<=tmp.x;i++) mx=max(mx,x[i]+y[tmp.x-i]);
		ans[tmp.id]=mx;
	}
}

int main(){
	in(n),in(m);
	for(int i=1;i<=n;i++) in(a[i]);
	for(int i=1;i<=n;i++) in(b[i]);
	vector <node> g;
	for(int i=1;i<=m;i++){
		int l,r,x,id;
		in(l),in(r),in(x),id=i;
		g.push_back({l,r,x,id});
	}
	solve(1,n,g);
	for(int i=1;i<=m;i++) printf("%d\n",ans[i]);

	return 0;
}
```
