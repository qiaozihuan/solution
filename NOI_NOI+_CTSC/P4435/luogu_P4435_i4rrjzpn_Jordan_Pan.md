此题不需要使用 gcd。

每个数质因数个数 $\omega(V)\le9$，可以直接 $O((n+q)\sqrt V)$ 枚举求出。这样直接对每个质因子处理出极长合法区间，这是简单的。

题意可以转化为：

有一个 $[1,n]$ 的数轴，一个区间可重集 $S$。$(n+q)\omega(V)$ 次操作，每次给出 $op,L,R$，进行以下三种操作之一：

- 在 $S$ 中插入一个区间 $[L,R]$
- 在 $S$ 中删除一个区间 $[L,R]$（保证存在于 $S$）
- 询问 $[L,R]$ 有多少个子区间为好的

定义 $[L,R]$ 包含 $[l,r]$ 当且仅当 $L\le l\le r\le R$；定义一个区间 $[l,r]$ 为好的，当且仅当 $S$ 中存在包含他的区间。

并且有特殊性质：对于一个任意点 $x$，满足任意时刻 $S$ 中包含他的区间数量不超过 $\omega(V)$。

直接使用线段树，每个节点 $[l,r]$ 维护：

- 当前 $S$ 中有多少个区间包含他
- 所有区间 $[L,R]$ 满足跨过中点且不包含他，显然这样的区间数量 $\le\omega(V)$

如果存在包含他的大区间，该节点的答案为 $(r-l+1)(r-l+2)/2$；

否则把合法区间分为三类，包含于左子节点的，包含于右子节点的，和跨过中点的。跨过中点的可以双指针求出。

时间复杂度为 $O((n+q)(\sqrt V+\omega(V)\log n))$。

:::info[代码]
```cpp
#include<bits/stdc++.h>
constexpr int rSiz=1<<21;
char rBuf[rSiz],*p1=rBuf,*p2=rBuf;
#define gc() (p1==p2&&(p2=(p1=rBuf)+fread(rBuf,1,rSiz,stdin),p1==p2)?EOF:*p1++)
template<class T>void rd(T&x){
	char ch=gc();
	for(;ch<'0'||ch>'9';ch=gc());
	for(x=0;ch>='0'&&ch<='9';ch=gc())
		x=(x<<1)+(x<<3)+(ch^48);
}
constexpr int _=1e5+5,__=2e6+5;
int n,q,a[_];
#define mid ((l+r)>>1)
long long t[_<<2],w[_<<2],s[_<<2];int c[_<<2],d[_<<2];
std::vector<std::pair<int,int> >e[_<<2];
long long calc(int x){return 1ll*x*(x+1)/2;}
void Bld(int x,int l,int r){
	s[x]=calc(r-l+1);if(l==r)return;
	Bld(x<<1,l,mid);Bld(x<<1|1,mid+1,r);
}
void Pup(int x){
	if(c[x])t[x]=s[x];
	else t[x]=t[x<<1]+t[x<<1|1]+w[x];
}
void Add(int x,int v){c[x]+=v;d[x]+=v;Pup(x);}
void Pdn(int x){if(d[x])Add(x<<1,d[x]),Add(x<<1|1,d[x]),d[x]=0;}
void Chg(int x,int l,int r,int L,int R,bool o){
	if(L<=l&&r<=R){
		Add(x,o?1:-1);
		Pup(x);return;
	}
	Pdn(x);
	if(L<=mid)Chg(x<<1,l,mid,L,R,o);
	if(R>mid)Chg(x<<1|1,mid+1,r,L,R,o);
	if(L<=mid&&R>mid&&(L>l||R<r)){
		if(o)e[x].push_back({L,R});
		else for(int i=0;i<(int)e[x].size();++i)
			if(e[x][i].first==L&&e[x][i].second==R){
				e[x].erase(e[x].begin()+i);
				break;
			}
		std::sort(e[x].begin(),e[x].end());
		int p=mid;w[x]=0;
		for(auto pr:e[x]){
			int u=std::min(r,pr.second);
			if(u>p)w[x]+=1ll*(u-p)*(mid-std::max(l,pr.first)+1),p=u;
		}
	}
	Pup(x);
}
long long Qry(int x,int l,int r,int L,int R){
	if(L<=l&&r<=R)return t[x];
	Pdn(x);
	if(R<=mid)return Qry(x<<1,l,mid,L,R);
	if(L>mid)return Qry(x<<1|1,mid+1,r,L,R);
	long long val=0;
	if(L<=mid||R>mid){
		if(c[x]){
			val=1ll*(std::min(R,r)-mid)*(mid-std::max(L,l)+1);
		}
		else{
			int p=mid;
			for(auto pr:e[x]){
				int u=std::min(pr.second,std::min(r,R));
				if(u>p)val+=1ll*(u-p)*(mid-std::max(pr.first,std::max(l,L))+1),p=u;
			}
		}
	}
	val+=Qry(x<<1,l,mid,L,R)+Qry(x<<1|1,mid+1,r,L,R);
	return val;
}
std::set<std::pair<int,int> >b[__];
std::map<int,int>mp;int cnt;
void W(int x,int l,int r,bool o){
	if(o)b[x].insert({r,l});
	else b[x].erase({r,l});
	Chg(1,1,n,l,r,o);
}
void Ins(int i,int x){
	if(!mp.count(x)){
		mp[x]=++cnt;
		x=cnt;W(x,i,i,1);
		return;
	}
	x=mp[x];
	int l=i,r=i;
	auto it=b[x].lower_bound({i,0});
	if(it!=b[x].end()){
		if((it->second)==i+1)r=it->first;
	}
	if(it!=b[x].begin()){
		--it;
		if(it->first==i-1)l=it->second;
	}
	if(l<i)W(x,l,i-1,0);
	if(i<r)W(x,i+1,r,0);
	W(x,l,r,1);
}
void Del(int i,int x){
	x=mp[x];
	auto it=b[x].lower_bound({i,0});
	int l=it->second,r=it->first;
	W(x,l,r,0);
	if(l<i)W(x,l,i-1,1);
	if(i<r)W(x,i+1,r,1);
}
void Upd(int i,int v){
	for(int j=2;j*j<=a[i];++j)if(a[i]%j==0){
		Del(i,j);
		for(;a[i]%j==0;a[i]/=j);
	}
	if(a[i]>1)Del(i,a[i]);
	a[i]=v;
	for(int j=2;j*j<=v;++j)if(v%j==0){
		Ins(i,j);
		for(;v%j==0;v/=j);
	}
	if(v>1)Ins(i,v);
}
int main(){
	rd(n),rd(q);
	Bld(1,1,n);
	for(int i=1,x;i<=n;++i)rd(x),Upd(i,x);
	for(int o,x,y;q;--q){
		rd(o),rd(x),rd(y);
		if(o&1)Upd(x,y);
		else printf("%lld\n",Qry(1,1,n,x,y));
	}
}
```
:::
