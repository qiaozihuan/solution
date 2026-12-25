这个题也是终于过了，我先是写了 $O(n\sqrt n+\frac{n^2}{w})$ 的分块套 `bitset`（26pts）再是写了 $O(n^\frac{5}{3})$ 的带修莫队（76pts，我的大样例跑了 3.8s，谁要是能卡过告诉我一声）。

当然以上做法如果 $n=10^5$ 是可以轻松过的，那我们还是稍微考虑一下本题可以通过的做法。

考虑一下离线做法：每 $\sqrt n$ 次操作为一组，没被影响到的颜色直接用扫描线做数点；每一组的修改只会影响 $O(\sqrt n)$ 个颜色，所以我们直接对单个颜色进行处理。

扫描线的话需要通过 $O(1)$ 修改 $O(\sqrt n)$ 查询的分块做到 $O(n\sqrt n)$；对于单个颜色处理我们总共需要进行 $O(n\sqrt n)$ 次的插入删除，$O(n\sqrt n)$ 的查询前驱或后继。由于我比较懒，所以直接用的压位 trie。总的复杂度是 $O(n\sqrt n\log_wn)$ 的，需要卡常。

代码跟实际说的略有出入（扫描线部分我的是 $O(1)$ 修改 $O(\sqrt\frac{n}{w})$ 查询）：

```cpp
#include<bits/stdc++.h>
using namespace std;
//此处省略快读
constexpr int N=3e5+5;
constexpr int C=670;
struct sqrt_data1{
	#define B 40
	unsigned long long b[(N>>6)+5];
	unsigned int c[(N>>6)/B+5],bl[(N>>6)+5];
	sqrt_data1(){for(int i=B;i<=(N>>6);++i)bl[i]=bl[i-B]+1;}
	inline void add(int x)noexcept{b[(x>>6)]|=(1ull<<(x&63)),++c[bl[x>>6]];}
	inline void sub(int x)noexcept{b[(x>>6)]&=~(1ull<<(x&63)),--c[bl[x>>6]];}
	inline void clear()noexcept{__builtin_memset(b,0,sizeof(b)),__builtin_memset(c,0,sizeof(c));}
	inline int query(int r,int ans=0)noexcept{
		return accumulate(c,c+bl[r>>6],0)+
		accumulate(b+bl[r>>6]*B,b+(r>>6),0,
		[](const int&x,const unsigned long long&y){return x+__builtin_popcountll(y);})+
		__builtin_popcountll(b[r>>6]<<(63^(r&63)));
	}
	#undef B
}b1;
struct trie{
	#define ctz(x) __builtin_ctz(x)
	#define clz(x) __builtin_clz(x)
	int ans;
	unsigned int a0,a1[1<<5],a2[1<<10],a3[1<<15],ak;
	inline void ins(const int x)noexcept{
		a0|=1u<<(x>>15),a1[x>>15]|=1u<<((x>>10)&31),a2[x>>10]|=1u<<((x>>5)&31),a3[x>>5]|=1u<<(x&31);
	}
	inline void era(const int x)noexcept{
		((a3[x>>5]>>(x&31))&1)?(
			(a3[x>>5]^=1u<<(x&31))?(1):(
				(a2[x>>10]^=1u<<((x>>5)&31))?(1):(
					(a1[x>>15]^=1u<<((x>>10)&31))?(1):(
						a0^=1u<<(x>>15)
					)
				)
			)
		):(1);
	}
	inline int pre(const int x)noexcept{
		if((ak=a3[x>>5]&((1u<<(x&31))-1))){
			return(x&~31u)|(31^clz(ak));
		}if((ak=a2[x>>10]&((1u<<((x>>5)&31))-1))){
			return ans=((x>>5)&~31u)|(31^clz(ak)),
			(ans<<5)|(31^clz(a3[ans]));
		}if((ak=a1[x>>15]&((1u<<((x>>10)&31))-1))){
			return ans=((x>>10)&~31u)|(31^clz(ak)),
			ans=(ans<<5)|(31^clz(a2[ans])),(ans<<5)|(31^clz(a3[ans]));
		}if((ak=a0&((1u<<(x>>15))-1))){
			return ans=((x>>15)&~31u)|(31^clz(ak)),
			ans=(ans<<5)|(31^clz(a1[ans])),ans=(ans<<5)|(31^clz(a2[ans])),(ans<<5)|(31^clz(a3[ans]));
		}return x;
	}
}t;
bitset<N+N>w,imp;
struct node{int op,x,y;}qu[N];
node*q;int qlen;
struct node2{int x,id;}s[N<<1];int top,sc[N<<1];
int n,m,bl[N],a[N],ans[N],su[N<<1],nowsu;
vector<node2>ask[N];
vector<int>vid[N<<1];
vector<int>im;
inline void work(){imp.reset(),b1.clear(),im.clear();
	for(int i=1;i<=m;++i){
		switch(q[i].op){
			case 1:imp.set(q[i].y),im.emplace_back(q[i].y);break;
			case 2:ask[q[i].x].emplace_back(node2{q[i].y,i});break;
			case 3:imp.set(a[q[i].x]),imp.set(q[i].y),im.emplace_back(a[q[i].x]),im.emplace_back(q[i].y);break;
		}
	}fill(su+1,su+(n+qlen)+1,n+1),sort(im.begin(),im.end()),im.erase(unique(im.begin(),im.end()),im.end());
	for(int i=n;i>=1;--i){
		(imp[a[i]])?(vid[a[i]].emplace_back(i),void()):(w[a[i]]?(b1.sub(su[a[i]]),su[a[i]]=i,b1.add(i)):(void()));
		for(auto it:ask[i])ans[it.id]=b1.query(it.x);
	}
	for(auto vnow:im){
		for(auto it:vid[vnow])t.ins(it);
		for(int i=1;i<=m;++i){
			switch(q[i].op){
				case 1:(q[i].y==vnow)?(w.flip(q[i].y)):(1);break;
				case 2:ans[i]+=w[vnow]&&(nowsu=t.pre(q[i].y+1),(q[i].x<=nowsu)&&(nowsu<=q[i].y));break;
				case 3:(q[i].y==vnow)?(vid[vnow].emplace_back(q[i].x),t.ins(q[i].x)):t.era(q[i].x);break;
			}
		}for(auto it:vid[vnow])t.era(it);vid[vnow].clear();
	}
	for(int i=1;i<=m;++i){
		switch(q[i].op){
			case 2:ask[q[i].x].pop_back(),cout<<ans[i]<<'\n',ans[i]=0;break;
			case 3:a[q[i].x]=q[i].y;break;
		}
	}
}
int main(){
	cin>>n>>qlen;for(int i=1;i<=n;++i)cin>>a[i],s[++top]=node2{a[i],i};w.set();
	for(int i=1;i<=qlen;++i){
		cin>>qu[i].op;
		switch(qu[i].op){
			case 1:cin>>qu[i].y,s[++top]=node2{qu[i].y,n+i};break;
			case 2:cin>>qu[i].x>>qu[i].y;break;
			case 3:cin>>qu[i].x>>qu[i].y,s[++top]=node2{qu[i].y,n+i};break;
		}
	}
	sort(s+1,s+top+1,[](node2&x,node2&y){return x.x<y.x;});
	for(int i=1,j=1,cnt=1;i<=top;++i)(s[i].x==s[j].x)?(sc[i]=cnt):(++cnt,j=i,sc[i]=cnt);
	for(int i=1;i<=top;++i)(s[i].id<=n)?(a[s[i].id]=sc[i]):(qu[s[i].id-n].y=sc[i]);
	for(int i=1;i<=qlen;i+=C)q=qu+(i-1),m=min(qlen,i+C-1)-i+1,work();
	return 0;
}
```
