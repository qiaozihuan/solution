这个题要我们求至少被染色一次的格子数量，看上去就很像容斥啊。

但是我们肯定没法直接对着 $q$ 次操作搞容斥。

发现题面已经帮你把操作分类好了，沿行沿列和沿主对角线方向三类。每类分别考虑，以按行的情况为例。

显然不同行之间的操作是互不干扰的，不可能有交，不需要考虑容斥。而同一行之内即相当于区间求并，这是经典问题，我用 [P2161](/problem/P2161) 最高赞题解的技巧实现。列的情况同理。

```cpp

struct seg{
	int l,r;
	bool operator <(const seg &b)const{
		return r<b.l;
	}
	seg operator +(const seg &b)const{
		return {min(l,b.l),max(r,b.r)};
	}
};
set<seg> px[Q*2],py[Q*2];
void ins(set<seg> &s,seg p){
	for(;;){
		auto it=s.find(p);
		if(it==s.end()) break;
		p=p+*it;
		s.erase(it);
	}
	s.insert(p);
}
```
主对角线的情况略有不同，因为最多只有 $5$ 个，所以两两枚举判断能否合并即可。这里用 $k$ 表示主对角线的操作数量。

```cpp
	sort(b+1,b+k+1,[](const node &a,const node &b){
		return make_pair(a.sy-a.sx,a.sx)<make_pair(b.sy-b.sx,b.sx);});
	for(int i=k-1;i>0;--i) if(b[i].sy-b[i].sx==b[i+1].sy-b[i+1].sx
		&&b[i].tx>=b[i+1].sx){
			b[i].tx=max(b[i].tx,b[i+1].tx);
			b[i].ty=max(b[i].ty,b[i+1].ty);
			for(int j=i+1;j<k;++j) b[j]=b[k];
			--k;
		}
```

如此处理后，三类中每类内部就不会产生交。于是这三类即可视为一个经典的三维韦恩图，答案即为：

1. 被行操作覆盖的格数 $\text{+}$ 被列操作覆盖的格数 $\text{+}$ 被主对角线操作覆盖的格数

2. $\text{-}$ 同时被行操作和列操作覆盖的格数

3. $\text{-}$ 同时被行操作和主对角线操作覆盖的格数

4. $\text{-}$ 同时被列操作和主对角线操作覆盖的格数

5. $\text{+}$ 同时被三类操作覆盖的格数

项 $1$ 是容易的。项 $2$ 是经典的扫描线问题，一维离线一维树状数组即可解决。

由于题目限制，项 $3$ 和项 $4$ 可以对于每个操作，暴力枚举每个主对角线操作是否与其有交，显然若有交则交点格的数量最多为 $1$。

对于项 $5$，考虑它一定同时属于项 $3$ 和项 $4$。于是可以在项 $3$ 中枚举到交点时将其存入一个 $\text{set}$，在项 $4$ 中枚举到交点时检查其是否在 $\text{set}$ 中出现过即可。

然后做完了，显而易见细节一堆。今年查分时电脑不给插 U 盘了，很不牛。所以放的是凭记忆复现的考场代码。把 $k$ 视为常数的话，时间复杂度 $\mathcal O(q\log q)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int Q=1e5+5;
int n,m,q,k,bokx[Q*2],boky[Q*2];long long ans;
struct node{
	int sx,sy,tx,ty;
}a[Q],b[7];
struct BIT{
	int n,c[Q*2];
	void init(){n=*::bokx;}
	void add(int x,int k){
		for(;x<=n;x+=x&-x) c[x]+=k;
	}
	int ask(int x){
		int tmp=0;
		for(;x;x-=x&-x) tmp+=c[x];
		return tmp;
	}
}bit;
struct seg{
	int l,r;
	bool operator <(const seg &b)const{
		return r<b.l;
	}
	seg operator +(const seg &b)const{
		return {min(l,b.l),max(r,b.r)};
	}
};
set<seg> px[Q*2],py[Q*2];
set<pair<int,int>> pnt;
vector<pair<int,int>> e[Q*2];
void ins(set<seg> &s,seg p){
	for(;;){
		auto it=s.find(p);
		if(it==s.end()) break;
		p=p+*it;
		s.erase(it);
	}
	s.insert(p);
}
int main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>k>>n>>m>>q;k=0;
	for(int i=1,op,sx,sy,tx,ty;i<=q;++i){
		cin>>op>>sx>>sy>>tx>>ty;
		if(sx>tx) swap(sx,tx);
		if(sy>ty) swap(sy,ty);
		bokx[++*bokx]=sx,boky[++*boky]=sy;
		bokx[++*bokx]=tx,boky[++*boky]=ty;
		if(sx<tx&&sy<ty){
			b[++k]={sx,sy,tx,ty};
			--i,--q;
		}
		else a[i]={sx,sy,tx,ty};
	}
	sort(bokx+1,bokx+*bokx+1);
	*bokx=unique(bokx+1,bokx+*bokx+1)-bokx-1;
	sort(boky+1,boky+*boky+1);
	*boky=unique(boky+1,boky+*boky+1)-boky-1;
	for(int i=1;i<=q;++i){
		a[i].sx=lower_bound(bokx+1,bokx+*bokx+1,a[i].sx)-bokx;
		a[i].sy=lower_bound(boky+1,boky+*boky+1,a[i].sy)-boky;
		a[i].tx=lower_bound(bokx+1,bokx+*bokx+1,a[i].tx)-bokx;
		a[i].ty=lower_bound(boky+1,boky+*boky+1,a[i].ty)-boky;
	}
	sort(b+1,b+k+1,[](const node &a,const node &b){
		return make_pair(a.sy-a.sx,a.sx)<make_pair(b.sy-b.sx,b.sx);});
	for(int i=k-1;i>0;--i) if(b[i].sy-b[i].sx==b[i+1].sy-b[i+1].sx
		&&b[i].tx>=b[i+1].sx){
			b[i].tx=max(b[i].tx,b[i+1].tx);
			b[i].ty=max(b[i].ty,b[i+1].ty);
			for(int j=i+1;j<k;++j) b[j]=b[j+1];
			--k;
		}
	for(int i=1;i<=k;++i) ans+=b[i].tx-b[i].sx+1;
	for(int i=1;i<=q;++i)
		if(a[i].sx==a[i].tx) ins(px[a[i].sx],{a[i].sy,a[i].ty});
		else ins(py[a[i].sy],{a[i].sx,a[i].tx});
	bit.init();
	for(int i=1;i<=*bokx;++i)
		for(auto x:px[i]){
			ans+=boky[x.r]-boky[x.l]+1;
			e[x.l].push_back({i,1}),e[x.r+1].push_back({i,-1});
			for(int j=1;j<=k;++j) if(b[j].sx<=bokx[i]&&b[j].tx>=bokx[i]
				&&boky[x.l]-bokx[i]<=b[j].sy-b[j].sx
				&&boky[x.r]-bokx[i]>=b[j].sy-b[j].sx){
					--ans;
					pnt.insert({bokx[i],bokx[i]+b[j].sy-b[j].sx});
				}
		}
	for(int i=1;i<=*boky;++i){
		for(auto x:e[i]) bit.add(x.first,x.second);
		for(auto x:py[i]){
			ans+=bokx[x.r]-bokx[x.l]+1;
			ans-=bit.ask(x.r)-bit.ask(x.l-1);
			for(int j=1;j<=k;++j) if(b[j].sy<=boky[i]&&b[j].ty>=boky[i]
				&&boky[i]-bokx[x.l]>=b[j].sy-b[j].sx
				&&boky[i]-bokx[x.r]<=b[j].sy-b[j].sx){
					--ans;
					if(pnt.find({boky[i]-b[j].sy+b[j].sx,boky[i]})
						!=pnt.end()) ++ans;
				}
		}
	}
	cout<<ans;
	return 0;
}
```
