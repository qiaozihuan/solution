给一个不同的、比较魔怔的处理方式。

如果一个床垫都不放，那么一个原本就会造反的囚犯影响到的囚犯就是一个**以它为左端点的区间**。

可以对每个 $i$ 求出一个 $a_i$ 代表编号最大的会影响它的囚犯编号，没有则 $a_i=0$。那么这个囚犯造反的充要条件是**不在 $[a_i,i)$ 中任何一个囚犯右侧放床垫**且 $a_i>0$。

至此题目转化为：有 $\leq n$ 个区间 $[l_i,r_i)$，你需要放 $m$ 个点，使得**没有被任何一个点覆盖的区间数量最小**。直接 dp 可以做到 $O(nm)$。

记 $f(a,b)$ 表示被 $[a,b)$ 包含的区间数量。容易发现对于 $a\leq b\leq c\leq d$，都有 $f(a,c)+f(b,d)\leq f(a,d)+f(b,c)$。后者多出了 $a\leq l_i<b,c<r_i\leq d$ 的区间。

所以转移**满足四边形不等式**，答案关于 $m$ 是凸的，可以使用 wqs 二分。内层使用线段树容易维护，总复杂度即 $O(n\log^2 n)$。有关细节在满分部分叙述。

::::info[$70$ 分代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int MX=2000000;int read();
int n,m,a[MX];
vector<int> v[MX];set<int> s;
class SegmentTree{public:
	struct{ll mn,lz;}tr[MX*4];
	void add(int t,ll w){tr[t].mn+=w,tr[t].lz+=w;}
	void pushdown(int t){add(t<<1,tr[t].lz);add(t<<1|1,tr[t].lz);tr[t].lz=0;}
	#define pushup(t) tr[t].mn=min(tr[t<<1].mn,tr[t<<1|1].mn);
	void Add(int t,int l,int r,int L,int R,ll w){
		if(L<=l && r<=R){add(t,w);return;}
		int mid=(l+r)>>1;if(tr[t].lz) pushdown(t);
		if(L<=mid) Add(t<<1,l,mid,L,R,w);
		if(R>mid) Add(t<<1|1,mid+1,r,L,R,w);
		pushup(t);
	}
	void Set(int p,ll w){
		int t=1,l=0,r=n;
		while(l<r){
			if(tr[t].lz) pushdown(t);
			int mid=(l+r)>>1;
			if(p<=mid) r=mid,t<<=1;
			else l=mid+1,t=t<<1|1;
		}tr[t].mn=w;
		while(t){t>>=1;pushup(t);}
	}
	ll Min(int t,int l,int r,int L,int R){
		if(L<=l && r<=R) return tr[t].mn;
		int mid=(l+r)>>1;ll ret=1e18;if(tr[t].lz) pushdown(t);
		if(L<=mid) ret=min(ret,Min(t<<1,l,mid,L,R));
		if(R>mid) ret=min(ret,Min(t<<1|1,mid+1,r,L,R));
		return ret;
	}
}T;
ll solve(ll cf){
	T.Set(0,0);
	cf=cf*MX+1;ll py=0;
	for(int i=1;i<=n;i++){
		if(a[i]==i) py+=MX;
		else if(a[i]) T.Add(1,0,n,0,a[i]-1,MX);
		ll w=T.Min(1,0,n,0,i-1)+cf;
		if(i==n){return w+py;}T.Set(i,w);
	}
}
signed main(){
	n=read();m=read()+1;int qw=read();
	int l=0,r=n;
	for(int i=1;i<=n;i++){
		a[i]=qw-read();if(a[i]<0){continue;}
		r--;v[i].emplace_back(i);
		if(i+a[i]+1<=n) v[i+a[i]+1].emplace_back(-i);
	}
	for(int i=1;i<=n;i++){
		for(auto j:v[i]){
			if(j>0) s.insert(-j);
			else s.erase(j);
		}
		if(!s.size()) a[i]=0;
		else a[i]=-(*s.begin());
	}
	while(l<r){
		int mid=(l+r)>>1;
		if(solve(mid)%MX<=m) r=mid;
		else l=mid+1; 
	}
	ll ret=solve(r);
	ll res=ret/MX-r*m;
	printf("%lld\n",res);
	return 0;
}
int read(){
	int Ca=0;char Cr=' ';int Cf=1;
	while(Cr<'0' || Cr>'9'){Cr=getchar();if(Cr=='-'){Cf=-1;}}
	while(Cr>='0' && Cr<='9'){Ca=Ca*10+Cr-48;Cr=getchar();}
	return Ca*Cf;
}
```
::::

此时你发现如果这些区间没有性质这个做法就到头了。我没研究出来。

事实上这些区间是有特殊性质的。

假如存在两个区间 $i,j$ 满足 $l_j\leq r_i< r_j$（即它们相交且不包含），就说明罪犯 $l_j$ 能影响到罪犯 $r_j$。前文说一个罪犯能影响到的罪犯是以它为左端点的区间，所以罪犯 $l_j$ 也能影响到罪犯 $r_i$，即 $l_i\geq l_j$。

经过上面的分析我们可以知道，这些区间**要么包含要么不交**。这个性质意味着，把一个区间往被它包含的区间连边，**所有区间构成一棵树**。

一个点放在区间 $i$ 内，能覆盖到的区间即 $i$ 和它的祖先。容易发现**放在处于叶子的区间内一定是更优的**。下文默认点是放在叶子区间上的。

和常规思路不同的是我们已经写了一个 wqs，那我们可以考虑在这棵树上再去做 dp。

设 $dep_i$ 为区间 $i$ 的深度。从左往右放点，假设当前最后一个点放在区间 $j$ 内，上一个点放在区间 $i(r_i<r_j)$ 内，那点 $j$ 新覆盖的区间数即 $dep_j-dep_{\operatorname{lca(i,j)}}$。

没被覆盖的区间数量最小值可以转为被覆盖的区间数量最大值。这个贡献形式可以理解为往父亲走一步没有贡献，往儿子走一步贡献为 $1$，可以在叶子节点折返。这个东西直接拍到欧拉序上做就好了。代码里采用了非递归的写法。

这样内层的复杂度变为 $O(n)$，总时间复杂度 $O(n\log n)$，可以通过。

一些细节之类的东西：

- 预处理可以按照右端点扫描线，求 $a_i$ 用 set 维护有影响的点，建树用栈维护还没有父亲的区间。
  - 建树可以额外建一个虚点当根节点，dp 更好写。 
- dp 还要记录放了几个点，可以直接和答案一起压成 long long。
  - 即最大值为 $a$，点数为 $b$，直接记录 $an-b$。
- 采用上面那个写法，wqs 二分时二分的是最小的满足点数 $\leq m$ 的斜率。
- 叶子区间放点的时候要扣掉斜率，所以半路折返会导致答案偏大，dp 的时候要开两个数组。
- 样例强度比较没有，这里给一个小的数据便于调试。

```txt
input:
6 1 10
8 11 11 1 11 11
output:
4
```

::::info[满分代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int MX=2000005;int read();
int n,m,a[MX],tot,b[MX],c[MX];ll f[MX],g[MX];
vector<int> v[MX];set<int> s;
ll solve(ll cf){
	cf=cf*MX+1;
	for(int i=0;i<=n+1;i++) b[i]=0,f[i]=g[i]=-1e18;
	int nw=1;c[1]=n+1;g[n+1]=0;
	while(nw){
		int t=c[nw],lst=c[nw-1];
		if(!v[t].size()){
			f[t]=g[t]-cf;}
		if(b[t]>=v[t].size()){
			f[lst]=max(f[lst],f[t]);nw--;continue;}
		int nxt=v[t][b[t]++];c[++nw]=nxt;
		g[nxt]=max(g[nxt],max(f[t],g[t])+MX);
	}
	ll ret=1ll*tot*MX-f[n+1];
	return ret;
}
signed main(){
	n=read();m=read();int qw=read();
	int l=0,r=n;
	for(int i=1;i<=n;i++){
		a[i]=qw-read();if(a[i]<0){continue;}
		r--;v[i].emplace_back(i);
		if(i+a[i]+1<=n) v[i+a[i]+1].emplace_back(-i);
	}
	
	for(int i=1;i<=n;i++){
		for(auto j:v[i]){
			if(j>0) s.insert(-j);
			else s.erase(j);
		}v[i].clear();
		if(!s.size()) a[i]=0;
		else a[i]=-(*s.begin()),tot++;
	}
	int nw=0;
	for(int i=1;i<=n+1;i++){
		if((!a[i]||a[i]==i)&& i<=n) continue;
		vector<int> g;
		while(nw && a[b[nw]]>=a[i]){
			g.emplace_back(b[nw--]);}
		while(g.size()){
			v[i].emplace_back(g[g.size()-1]);g.pop_back();}
		b[++nw]=i;
	}
	
	while(l<r){
		int mid=(l+r)>>1;
		if(solve(mid)%MX<=m) r=mid;
		else l=mid+1; 
	}
	ll ret=solve(r);
	ll res=ret/MX-r*m;
	printf("%lld\n",res);
	return 0;
}
int read(){
	int Ca=0;char Cr=' ';int Cf=1;
	while(Cr<'0' || Cr>'9'){Cr=getchar();if(Cr=='-'){Cf=-1;}}
	while(Cr>='0' && Cr<='9'){Ca=Ca*10+Cr-48;Cr=getchar();}
	return Ca*Cf;
}
```

::::
