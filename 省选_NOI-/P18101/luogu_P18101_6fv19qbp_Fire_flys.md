AFO 之前写的最后一篇题解了，本场比赛也是主播的最后一场在洛谷上打的比赛了。

套路题。类似的还有[这个题](https://www.luogu.com.cn/problem/P8512)。

题意就是有一个操作序列，然后选出编号在 $[l,r]$ 的操作进行模拟。最后问你有多少种颜色在序列里。

那么做 ynoi 的经验告诉我们，这种题要离线询问，然后把询问挂到右端点上，然后扫描所有操作，然后通过一些方法来计算左端点到当前右端点的贡献。因为某个位置当前的颜色只和最后一次染的颜色有关。

这个题甚至还更简单了，因为它每次给你的操作染的都是不同的颜色，然后染色也是前后缀。

你发现时间戳在 $l$ 之前的操作都不能算，所以你考虑每次推平 $[l_i,r_i]$ 的时候在时间戳 $i$ 这里打个标记，代表这里出现了一种颜色。然后把前面那些被 $[l_i,r_i]$ 覆盖的那些区间的标记全部清掉，然后答案只需要找时间戳在 $[l_i,r_i]$ 的标记数量即可。

树状数组加 odt 即可简单维护。

::::info[参考代码]
```
#include<bits/stdc++.h>
using namespace std;
#define pii pair<int,int>
const int N=5e5+10;
struct odt{
	int l,r,id;
	mutable int v;
};
bool operator < (const odt &x,const odt &y){
	return x.l<y.l;
}
#define iter std::set<odt>::iterator
set<odt> s;
int t[N],n,m,q;
inline int lowbit(int x){
	return x&(-x);
}
inline void update(int x,int d){
	if(x==0)return;
	for(;x<=m;x+=lowbit(x))t[x]+=d;
}
int ask(int x){
	int res=0;
	for(;x;x-=lowbit(x))res+=t[x];
	return res;
}
inline iter split(int pos){
	if(pos>n)return s.end();
	iter it=s.lower_bound({pos,-1,-1});
	if(it!=s.end()&&(*it).l==pos)return it;
	it--;
	auto tmp=(*it);
	int l=tmp.l,r=tmp.r,v=tmp.v,id=tmp.id;
	s.erase(it);
	s.insert({l,pos-1,id,v});
	return s.insert({pos,r,id,v}).first;
}
inline void change(int l,int r,int x){
	iter itr=split(r+1),itl=split(l);
	for(auto it=itl;it!=itr;it++){
		int id=(*it).id;
		if(it==itl&&itl!=s.begin()&&(*prev(itl)).id==id)continue;
		if(next(it)==itr&&itr!=s.end()&&(*itr).id==id)continue;
		update(id,-1);
	}
	s.erase(itl,itr);
	s.insert({l,r,x,x});
	update(x,1);
}
vector<pii> vec[N];
int x[N],op[N],ans[N];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>m>>q;
	s.insert({1,n,0,0});
	for(int i=1;i<=m;i++)cin>>op[i]>>x[i];
	for(int i=1,l,r;i<=q;i++){
		cin>>l>>r;
		vec[r].push_back({l,i});
	}
	for(int i=1;i<=m;i++){
		if(!op[i])change(1,x[i],i);
		else change(x[i],n,i);
		for(auto tmp:vec[i]){
			int l=tmp.first,id=tmp.second;
			ans[id]=ask(i)-ask(l-1);
		}
	}
	for(int i=1;i<=q;i++)cout<<ans[i]<<"\n";
	return 0;
}

```

::::
