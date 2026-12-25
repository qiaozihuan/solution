> [题目传送门](https://www.luogu.com.cn/problem/P11134)
>
> [Ad.](https://www.cnblogs.com/TH911/p/-/P11134)

# 题意分析

考虑求最小生成树，但是不把图完全建出来，动态查询当前最优的边。

一般有多路增广 Kruskal 或者 Boruvka。

这道题不能用 Kruskal，因为不单调，考虑 Boruvka。

Boruvka 每次需要对于每个点 $u$ 找到最小的出边 $(u,v)$，但其实只需要保证 $u,v$ 有一个点找到了这条边即可。

考虑一种数据结构来维护。

边权为 $a_u+a_v+\vert b_u-b_v\vert$，将点按照 $b$ 排序后扫两次即可去除绝对值，以 $b_v<b_u$ 为例，不妨认为 $v<u$。

则此时 $v$ 的贡献为 $\textit{value}_v=a_v-b_v$，考虑扫的时候用一种数据结构来维护。形式化地，对于 $u$，需要查询：

$$
\min_{c_u\neq c_v\\\text{$u,v$ 相交}}\textit{value}_v
$$

考虑如何刻画 $[l_u,r_u],[l_v,r_v]$ 相交这个条件。

因为是区间，仍然考虑线段树。实际上就是查询 $[l_u,r_u]$ 内的「最小值」（因为有标号不同的限制，实际上有一点区别）。对于 $[l_v,r_v]$，会对整个区间作贡献。

考虑将 $[l_u,r_u]$ 拆分为 $\mathcal O(\log n)$ 个区间，构成拆分集 $S_u$。将 $[l_v,r_v]$ 也拆分为若干个区间，这些线段树节点及其所有祖先构成的集合为 $T_v$。

那么，$v$ 对 $u$ 有贡献当且仅当 $S_u\cap T_v\neq\varnothing$。如图：

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/3wlr0tve.webp)

蓝色为 $u$ 的拆分集 $S_u$，橙色为 $S_v$，红色/橙色共同构成 $T_v$。

查询的时候，如果 $S_u,T_v$ 有交，则 $v$ 的拆分集有某一个区间是 $S_u$ 某一节点的子区间，即有交。

因此只需要线段树维护区间 $\operatorname{chkmin}$ 和查询最小值。

但是还有 $c_u\neq c_v$，不在同一个连通块的限制。

考虑这至多涉及到 $2$ 种标号，所以维护最小值和标号不同的次小值（及其下标）即可。

但是如果维护了标号不同的次小值，则需要注意区间 $\operatorname{chkmin}$ 的时候，次小值实际上是不一定要被更新的。因为要保证标号不同，这里的 $\operatorname{chkmin}$ 和传统意义有一点区别，只是加入新的值的意思。

时间复杂度 $\mathcal O(n\log^2n)$。

# AC 代码

为了卡常，把 $\operatorname{chkmin}$ 和查询 $\min$ 合并了，并且合并标记的 `merge` 比较奇怪。

```cpp
//#include<bits/stdc++.h>
#include<algorithm>
#include<iostream>
#include<cstring>
#include<iomanip>
#include<cstdio>
#include<string>
#include<vector>
#include<cmath>
#include<ctime>
#include<deque>
#include<queue>
#include<stack>
#include<list>
using namespace std;

namespace IO{
    constexpr auto IO_maxn=1<<20;char IO_in[IO_maxn],IO_out[IO_maxn],*IO_p1=IO_in,*IO_p2=IO_in,*IO_p3=IO_out;
    inline void IO_flush(){fwrite(IO_out,1,IO_p3-IO_out,stdout);}
    inline char IO_getch(){return (IO_p1==IO_p2&&(IO_p2=(IO_p1=IO_in)+fread(IO_in,1,IO_maxn,stdin),IO_p1==IO_p2)?EOF:*IO_p1++);}
    inline void IO_putch(const char &IO_x){(IO_p3==IO_out+IO_maxn&&(IO_flush(),IO_p3=IO_out),*IO_p3++=(IO_x));}
    template<typename type>inline type IO_read(type &IO_x){IO_x=0;bool IO_flag(0);char IO_ch=IO_getch();while(!isdigit(IO_ch)){IO_flag^=IO_ch=='-',IO_ch=IO_getch();}while(isdigit(IO_ch)){IO_x=(IO_x<<1)+(IO_x<<3)+(IO_ch^48),IO_ch=IO_getch();}return IO_flag?IO_x=-IO_x:IO_x;}
    inline char IO_read(char &IO_x){do IO_x=IO_getch();while(isspace(IO_x));return IO_x;}
    inline void IO_read(char *IO_x){static char IO_ch;IO_read(IO_ch);do{*(IO_x++)=IO_ch;}while(!isspace(IO_ch=IO_getch())&&~IO_ch);}
    inline void IO_read(std::string &IO_x){static char IO_ch;IO_read(IO_ch),IO_x.clear();do{IO_x+=IO_ch;}while(!isspace(IO_ch=IO_getch())&&~IO_ch);}
    inline void IO_write(const char &IO_x){IO_putch(IO_x);}
    template<typename type>inline void IO_write(type *IO_x){while(*IO_x)IO_putch(*(IO_x++));}
    inline void IO_write(const std::string &IO_x){for(register int IO_i=0,IO_len=IO_x.length();IO_i<IO_len;++IO_i)IO_putch(IO_x[IO_i]);}
    template<typename type>inline void IO_write(type IO_x){if(IO_x<0)IO_x=-IO_x,IO_putch('-');static short IO_Stack[50],IO_top(0);do{IO_Stack[++IO_top]=IO_x%10,IO_x/=10;}while(IO_x);while(IO_top){IO_putch(IO_Stack[IO_top--]|48);}}
    struct IO_Basic{
        template<typename type>IO_Basic &operator>>(type &IO_x){IO_x=IO_read(IO_x);return (*this);}
        template<typename type>IO_Basic &operator<<(const type &IO_x){IO_write(IO_x);return (*this);}
    }IO_Cin,IO_Cout;
    class Flush{public:~Flush(){IO_flush();}}_;
}using namespace IO;
#define cin IO_Cin 
#define cout IO_Cout

typedef long long ll;
constexpr const int N=1e5,M=N<<1;
constexpr const ll inf=0x3f3f3f3f3f3f3f3f;
int n,l[N+1],r[N+1],a[N+1],b[N+1];
int m,tmp[M+1];
struct dsu{
	int f[N+1],size[N+1];
	
	int find(int x){
		if(f[x]!=x){
			return f[x]=find(f[x]);
		}
		return x;
	}
	inline void build(int n){
		for(int i=0;i<=n;i++){
			f[i]=i;
			size[i]=1;
		}
	}
	inline void merge(int x,int y){
		x=find(x),y=find(y);
		if(x==y){
			return;
		}
		if(size[x]<size[y]){
			f[x]=y;
			size[y]+=size[x];
		}else{
			f[y]=x;
			size[x]+=size[y];
		}
	}
}dsu;
struct segTree{
	struct node{
		int l,r;
		ll min1,min2;
		int id1,id2;
		ll tag1,tag2;
		int tagId1,tagId2;
	}t[M<<2|1];
	
	inline tuple<ll,ll,int,int> merge(const tuple<ll,ll,int,int> &L,const tuple<ll,ll,int,int> &R){
		auto [min1L,min2L,id1L,id2L]=L;
		auto [min1R,min2R,id1R,id2R]=R;
		ll min1,min2;
		int id1,id2;
		pair<ll,int>v[4]={{min1L,id1L},{min2L,id2L},{min1R,id1R},{min2R,id2R}};
		min2=inf,id2=0;
		if(min1L<min1R){
			min1=min1L;
			id1=id1L;
			if(min1R<min2&&dsu.f[id1R]!=dsu.f[id1]){
				min2=min1R;
				id2=id1R;
			}
			if(min2L<min2&&dsu.f[id2L]!=dsu.f[id1]){
				min2=min2L;
				id2=id2L;
			}
			if(min2R<min2&&dsu.f[id2R]!=dsu.f[id1]){
				min2=min2R;
				id2=id2R;
			}
		}else{
			min1=min1R;
			id1=id1R;
			if(min1L<min2&&dsu.f[id1L]!=dsu.f[id1]){
				min2=min1L;
				id2=id1L;
			}
			if(min2L<min2&&dsu.f[id2L]!=dsu.f[id1]){
				min2=min2L;
				id2=id2L;
			}
			if(min2R<min2&&dsu.f[id2R]!=dsu.f[id1]){
				min2=min2R;
				id2=id2R;
			}
		}
		return {min1,min2,id1,id2};
	}
	inline void up(int p){
		tie(t[p].min1,t[p].min2,t[p].id1,t[p].id2)=merge(
			{t[p<<1].min1,t[p<<1].min2,t[p<<1].id1,t[p<<1].id2},
			{t[p<<1|1].min1,t[p<<1|1].min2,t[p<<1|1].id1,t[p<<1|1].id2}
		);
	} 
	void build(int p,int l,int r){
		t[p]={l,r,inf,inf,0,0,inf,inf,0,0};
		if(l==r){
			return;
		}
		int mid=l+r>>1;
		build(p<<1,l,mid);
		build(p<<1|1,mid+1,r);
	}
	inline void downMin(int p,ll x,int id){
		tie(t[p].min1,t[p].min2,t[p].id1,t[p].id2)=merge(
			{t[p].min1,t[p].min2,t[p].id1,t[p].id2},
			{x,inf,id,0}
		);
		tie(t[p].tag1,t[p].tag2,t[p].tagId1,t[p].tagId2)=merge(
			{t[p].tag1,t[p].tag2,t[p].tagId1,t[p].tagId2},
			{x,inf,id,0}
		);
	}
	inline void down(int p){
		if(t[p].tag1!=inf){
			downMin(p<<1,t[p].tag1,t[p].tagId1);
			downMin(p<<1|1,t[p].tag1,t[p].tagId1);
			if(t[p].tag2!=inf){
				downMin(p<<1,t[p].tag2,t[p].tagId2);
				downMin(p<<1|1,t[p].tag2,t[p].tagId2);
			}
			t[p].tag1=t[p].tag2=inf;
			t[p].tagId1=t[p].tagId2=0;
		}
	}
	tuple<ll,ll,int,int> chkmin(int p,int l,int r,ll x,int id){
		if(l<=t[p].l&&t[p].r<=r){
			tuple<ll,ll,int,int> ans={t[p].min1,t[p].min2,t[p].id1,t[p].id2};
			downMin(p,x,id);
			return ans;
		}
		down(p);
		ll min1L=inf,min2L=inf,min1R=inf,min2R=inf;
		int id1L=0,id2L=0,id1R=0,id2R=0;
		if(l<=t[p<<1].r){
			tie(min1L,min2L,id1L,id2L)=chkmin(p<<1,l,r,x,id);
		}
		if(t[p<<1|1].l<=r){
			tie(min1R,min2R,id1R,id2R)=chkmin(p<<1|1,l,r,x,id);
		}
		auto ans=merge(
			{min1L,min2L,id1L,id2L},
			{min1R,min2R,id1R,id2R}
		);
		up(p);
		return ans;
	}
}t;
inline ll Boruvka(){
	ll ans=0;
	int last=n;
	dsu.build(n);
	while(true){
		for(int i=1;i<=n;i++){
			dsu.find(i);
		}
		static ll Min[N+1];
		static int id[N+1];
		memset(Min,0x3f,sizeof(Min));
		memset(id,0,sizeof(id));
		t.build(1,1,m);
		for(int u=1;u<=n;u++){
			auto [min1,min2,id1,id2]=t.chkmin(1,l[u],r[u],a[u]-b[u],u);
			int v;
			ll w;
			if(dsu.f[u]!=dsu.f[id1]){
				v=id1,w=min1;
			}else{
				v=id2,w=min2;
			}
			w+=a[u]+b[u];
			if(w<Min[dsu.f[u]]){
				Min[dsu.f[u]]=w;
				id[dsu.f[u]]=dsu.f[v];
			}
			if(w<Min[dsu.f[v]]){
				Min[dsu.f[v]]=w;
				id[dsu.f[v]]=dsu.f[u];
			}
		}
		t.build(1,1,m);
		for(int u=n;1<=u;u--){
			auto [min1,min2,id1,id2]=t.chkmin(1,l[u],r[u],a[u]+b[u],u);
			int v;
			ll w;
			if(dsu.f[u]!=dsu.f[id1]){
				v=id1,w=min1;
			}else{
				v=id2,w=min2;
			}
			w+=a[u]-b[u];
			if(w<Min[dsu.f[u]]){
				Min[dsu.f[u]]=w;
				id[dsu.f[u]]=dsu.f[v];
			}
			if(w<Min[dsu.f[v]]){
				Min[dsu.f[v]]=w;
				id[dsu.f[v]]=dsu.f[u];
			}
		}
		for(int x=1;x<=n;x++){
			if(dsu.find(x)==x){
				if(!id[x]){
					continue;
				}
				if(dsu.find(x)!=dsu.find(id[x])){
					dsu.merge(x,id[x]);
					ans+=Min[x];
				}
			}
		}
		int cnt=0;
		for(int i=1;i<=n;i++){
			cnt+=(dsu.find(i)==i);
		}
		if(cnt==last){
			break;
		}
		last=cnt;
	}
	if(last!=1){
		return -1;
	}
	return ans;
}
inline void discrete(){
	m=0;
	for(int i=1;i<=n;i++){
		tmp[++m]=l[i];
		tmp[++m]=r[i];
	}
	sort(tmp+1,tmp+m+1);
	m=unique(tmp+1,tmp+m+1)-tmp-1;
	for(int i=1;i<=n;i++){
		l[i]=lower_bound(tmp+1,tmp+m+1,l[i])-tmp;
		r[i]=lower_bound(tmp+1,tmp+m+1,r[i])-tmp;
	}
}
int main(){
	/*freopen("test.in","r",stdin);
	freopen("test.out","w",stdout);*/
	
//	ios::sync_with_stdio(false);
//	cin.tie(0);cout.tie(0);
	
	int T;
	cin>>T;
	while(T--){
		cin>>n;
		vector<tuple<int,int,int,int>>pl;
		for(int i=1;i<=n;i++){
			int l,r,a,b;
			cin>>l>>r>>a>>b;
			pl.push_back({l,r,a,b});
		}
		sort(pl.begin(),pl.end(),[](auto x,auto y){
			auto [lx,rx,ax,bx]=x;
			auto [ly,ry,ay,by]=y;
			return bx<by;
		});
		for(int i=1;i<=n;i++){
			tie(l[i],r[i],a[i],b[i])=pl[i-1];
		}
		discrete();
		cout<<Boruvka()<<'\n';
	}
	
//	cout.flush();
	 
	/*fclose(stdin);
	fclose(stdout);*/
	return 0;
}
/*
1
5
1 7 1 3
2 4 2 6
3 5 3 5
6 7 2 9
3 4 1 4

22
*/
```
