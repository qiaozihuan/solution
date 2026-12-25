疯狂STL，赛时一遍打过。

## 思路

我们可将相撞分为 $6$ 类。

![](https://cdn.luogu.com.cn/upload/image_hosting/p2hs2e8b.png)

（示意图）

对于 $6$ 类相撞单独考虑，以第一种 E,S 为例，只有在同一副对角线上的点才可能相撞，于是就对每一条副对角线都开一个 set 维护其点集，按某个坐标排序（比如这里可以用横坐标）。

因为我们一开始并不知道每个点应该是如何相撞，一个点也应该是消失于第一次相撞，这样对于某一次相撞，若它的点已经在之前的相撞中消失了，就不能记算了。因此，我们应该对于相撞时间从小到大处理。

我们再用一个 set 维护**所有**相撞，动态维护每种类型的相撞，按相撞时间排序。再以 E,S 举例，将每条副对角线的 set **相邻的**，可以撞在一起的放入 set 中，因为如上所述，不相邻的相撞得在相邻的算完之后才轮得到它。

每次就把维护所有相撞的 set 的第一个值取出，此时这个相撞的两个点都会没掉，那就得删掉它们在每一类相撞的 set 中对应的点与其对应产生的相撞。

可能会有同时相撞的，处理 set 第一个值时就先把当前所有与最小值相等的都取出再进行后续处理。

要注意算迎头相撞时相撞时间应除以 $2$。

建议：若对东南西北不太敏感，打的时候直接换成上下左右写可能会好想不少。

## AC code
```cpp
#include<bits/stdc++.h>
//#define int long long
#define ll long long
#define ull unsigned long long
#define f(i,j,n) for(int i=j;i<=n;i++)
#define F(i,n,j) for(int i=n;i>=j;i--)
#define updmax(a,b) a=max(a,b)
#define updmin(a,b) a=min(a,b)
#define pb push_back
using namespace std;
namespace fsd{
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,MAXSIZE,stdin),p1==p2)?EOF:*p1++)
	const int MAXSIZE=1<<20;
	char buf[MAXSIZE],*p1,*p2;
	inline int read(){
		int ak=0,ioi=1;char c=gc();
		while(!isdigit(c)){if(c=='-')ioi=-1;c=gc();}
		while(isdigit(c))ak=ak*10+(c^48),c=gc();
		return ak*ioi;
	}
	inline char readc(){
		char p=gc();
		while(!((p<='z'&&p>='a')||(p<='Z'&&p>='A'))){p=gc();}
		return p;
	}
}
using namespace fsd;
const int N=2e5+10;
map<int,int> mpdr,mpdl,mpdu,mplr;
int n,x[N],y[N];
char opt[N];
set<pair<int,pair<int,int> > >AL;
struct SE{
	set<pair<int,int> > s;
	char FR;
	bool isy=0;
	int isq=1;
	void insert(pair<int,int> t){
		s.insert(t);
	}
	void erase(int I){
		set<pair<int,int> >::iterator it;
		if(isy)it=s.lower_bound({y[I],0});
		else it=s.lower_bound({x[I],0});
		if(it!=s.begin()&&opt[I]!=FR&&opt[(*prev(it)).second]==FR)AL.erase({((*it).first-(*prev(it)).first)/isq,{(*prev(it)).second,(*it).second}});
		if(next(it)!=s.end()&&opt[I]==FR&&opt[(*next(it)).second]!=FR)AL.erase({((*next(it)).first-(*it).first)/isq,{(*it).second,(*next(it)).second}});
		if(it!=s.begin()&&next(it)!=s.end()&&opt[(*prev(it)).second]==FR&&opt[(*next(it)).second]!=FR)AL.insert({((*next(it)).first-(*prev(it)).first)/isq,{(*prev(it)).second,(*next(it)).second}});
		s.erase(it);
	}
	void build(){
		for(auto it=s.begin();it!=s.end();it++){
			if(it!=s.begin()){
				if(opt[(*prev(it)).second]==FR&&opt[(*it).second]!=FR){
					AL.insert({((*it).first-(*prev(it)).first)/isq,{(*prev(it)).second,(*it).second}});
				}
			}
		}
	}
}sdr[N],sdl[N],sur[N],sul[N],sdu[N],slr[N];
bool nal[N];
void insert(int i){
	if(opt[i]=='D'||opt[i]=='R')sdr[mpdl[x[i]+y[i]]].insert({x[i],i});
	if(opt[i]=='D'||opt[i]=='L')sdl[mpdr[x[i]-y[i]]].insert({x[i],i});
	if(opt[i]=='U'||opt[i]=='R')sur[mpdr[x[i]-y[i]]].insert({x[i],i});
	if(opt[i]=='U'||opt[i]=='L')sul[mpdl[x[i]+y[i]]].insert({x[i],i});
	if(opt[i]=='D'||opt[i]=='U')sdu[mpdu[y[i]]].insert({x[i],i});
	if(opt[i]=='L'||opt[i]=='R')slr[mplr[x[i]]].insert({y[i],i});
}
void erase(int i){
	nal[i]=1;
	if(opt[i]=='D'||opt[i]=='R')sdr[mpdl[x[i]+y[i]]].erase(i);
	if(opt[i]=='D'||opt[i]=='L')sdl[mpdr[x[i]-y[i]]].erase(i);
	if(opt[i]=='U'||opt[i]=='R')sur[mpdr[x[i]-y[i]]].erase(i);
	if(opt[i]=='U'||opt[i]=='L')sul[mpdl[x[i]+y[i]]].erase(i);
	if(opt[i]=='D'||opt[i]=='U')sdu[mpdu[y[i]]].erase(i);
	if(opt[i]=='L'||opt[i]=='R')slr[mplr[x[i]]].erase(i);
}
void gs(){
	n=read();
	f(i,1,n)y[i]=read(),x[i]=read(),opt[i]=readc();
	f(i,1,n){
		opt[i]=
		(
			opt[i]=='N'?'U':
			opt[i]=='S'?'D':
			opt[i]=='E'?'R':
			'L'
		);
	}
	f(i,1,n)if(!mpdr.count(x[i]-y[i]))mpdr[x[i]-y[i]]=mpdr.size()+1;
	f(i,1,n)if(!mpdl.count(x[i]+y[i]))mpdl[x[i]+y[i]]=mpdl.size()+1;
	f(i,1,n)if(!mpdu.count(y[i]))mpdu[y[i]]=mpdu.size()+1;
	f(i,1,n)if(!mplr.count(x[i]))mplr[x[i]]=mplr.size()+1;
	for(auto v:mpdr)sdl[v.second].FR='D',sur[v.second].FR='R';
	for(auto v:mpdl)sdr[v.second].FR='D',sul[v.second].FR='L';
	for(auto v:mpdu)sdu[v.second].FR='D',sdu[v.second].isq=2;
	for(auto v:mplr)slr[v.second].FR='R',slr[v.second].isy=slr[v.second].isq=2;
	f(i,1,n)insert(i);
	for(auto v:mpdr)sdl[v.second].build(),sur[v.second].build();
	for(auto v:mpdl)sdr[v.second].build(),sul[v.second].build();
	for(auto v:mpdu)sdu[v.second].build();
	for(auto v:mplr)slr[v.second].build();
	while(!AL.empty()){
		set<int> Dl;
		int V;
		do{
			auto v=*AL.begin();AL.erase(AL.begin());
			V=v.first;
			Dl.insert(v.second.first),Dl.insert(v.second.second);
		}while(!AL.empty()&&(*AL.begin()).first==V);
		for(auto v:Dl)erase(v);
	}
	f(i,1,n)if(!nal[i])printf("%d\n",i);
}
#define XQZ
signed main(){
#ifndef XQZ
	freopen("sea.in","r",stdin);
	freopen("sea.out","w",stdout);
#endif
#ifdef NXD
	int t=0;cin>>t;while(t--)
#endif
		gs();
	return 0;
}
//啊?????????????????????????
```
