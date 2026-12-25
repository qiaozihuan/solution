# Solution

这也太难了吧。参考了 Wuyanru 的题解（其实都是自己想的，但是最关键的一步“意识到它是贪心”是从题解中得到的。。。）。 /bx

首先要做一些基础的贪心。

比如我们不管他们要使用哪种器材，只是让每个人都能在健身房里呆着，最少用多少天。

做法实际上是简单的：扫描时间线，维护一个 `set` 表示当前需要健身的人，动态加人。如果有一个人到达时间上界了，就将 `set` 清空。正确性显然。

考虑加上不同的器材。还是考虑使用类似的方法，如果两个人使用的器材一样，但是时间上界不一样，显然贪心的时候取出时间上界最小的那个人即可。（证明也是显然的，因为上界越大越容易赶上后面的“便车”）。

但是，如何处理上界相同且器材相同的情况呢。这时候看起来没有优劣之分。

考虑强行修改使得上界互不相同。注意到 $l$ 越小，他就能有更多的机会，所以我们在 $r$ 相同时让对应 $l$ 更小的减一即可。

常数有点大，不过能过。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e6+10;
int n,k,ans,lsh[MAXN],tot,x[MAXN],tp[MAXN];
struct LIM {int l,r,id;}t[MAXN];
vector<LIM> lim[MAXN];
vector<LIM> fin;
map<int,vector<LIM>> add,del;
set<pair<int,int>> alive[MAXN];
set<int> cur;
void insert(int id,int u,int idx) {
	alive[id].insert({u,idx});
	if(alive[id].size()==1) cur.insert(id);
	return ;	
}
void ddel(int id,int u,int idx) {
	alive[id].erase({u,idx});
	if(alive[id].size()==0) cur.erase(id);
	return ;
}
void deal(int t) {
	set<int> occ,prev;
	sort(lim[t].begin(),lim[t].end(),[](LIM A,LIM B) {
		return A.l>B.l;	
	});
	for(auto pr:lim[t]) {
		int l=pr.l,r=pr.r,id=pr.id;
		if(occ.find(r)==occ.end()) {
			occ.insert(r),prev.insert(r-1);
			fin.push_back({l,r,id});
		}
		else {
			while(1) {
				auto it=--prev.lower_bound(r);
				if(occ.find(*it)!=occ.end()) {prev.erase(it);continue ;}
				if(l>*it) return cout<<"NIE",exit(0);
				r=*it,prev.insert(r-1);
				break ;
			}
			fin.push_back({l,r,id}),occ.insert(r);
		}
	}
	vector<LIM>().swap(lim[t]);
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>k;
	ffor(i,1,n) cin>>t[i].l>>t[i].r>>tp[i],t[i].id=i,lsh[++tot]=tp[i];
	sort(lsh+1,lsh+tot+1),tot=unique(lsh+1,lsh+tot+1)-lsh-1;
	ffor(i,1,n) tp[i]=lower_bound(lsh+1,lsh+tot+1,tp[i])-lsh,lim[tp[i]].push_back(t[i]);
	ffor(i,1,tot) deal(i);
	set<int> kt;
	for(auto pr:fin) add[pr.l].push_back(pr),del[pr.r].push_back(pr),kt.insert(pr.l),kt.insert(pr.r);
	for(auto id:kt) {
		int tt=id;
		if(add.count(id)) for(auto pr:add[id]) insert(tp[pr.id],pr.r,pr.id);
		int flg=0;
		if(del.count(id)) for(auto pr:del[id]) if(alive[tp[pr.id]].find({pr.r,pr.id})!=alive[tp[pr.id]].end()) flg=1;
		if(flg) {
			ans++;
			vector<pair<int,pair<int,int>>> del;
			for(auto id:cur) del.push_back({id,*alive[id].begin()});
			for(auto id:del) {
				x[id.second.second]=tt;
				ddel(id.first,id.second.first,id.second.second);
			}
		}
	}
	cout<<ans<<'\n';
	ffor(i,1,n) cout<<x[i]<<'\n';
	return 0;
}
```
