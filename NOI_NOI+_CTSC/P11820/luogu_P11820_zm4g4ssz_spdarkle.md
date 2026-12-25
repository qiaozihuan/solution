一个简单的贪心是：

考虑将所有人按 $r$ 排序。

从小到大扫，对于扫到的尚未操作的 $r_i$，将 $i$ 以及当前存在的每个器材（$l\le r_i$ 且没有操作的）对应的 $r$ 最大的元素取出来操作，将时间分配为当前尚未分配的时间里 $\le r$ 的最大值。

可以使用 `map,set` 等做到 $O(n\log n)$。

注意到这样写会 WA 三个点，原因是 $r$ 相同且 $p$ 相同的元素这样处理是有问题的。

于是在 $r$ 相同时按 $l$ 从大到小排即可解决——优先将大编号分配给 $l$ 更大的。

```cpp
/*
考虑一个贪心：
i:1->maxday
加入当前天加入的元素
将当前尚未放置的每个器材的r最小的放进去
很可惜这是错的，可以适当延后等一些人一起放。
那么稍微修正一下，到不得不放的时候再放，不然就拖着
那么我们只需要支持如下操作：
1. 加入若干人，每个器材分组按r排序
2. 检查当前天是否不得不放。	
*/
#include<bits/stdc++.h>
using namespace std;
#define N 1050500
#define mk make_pair
#define pr pair<int,int>
map<int,int>ud,lst;
multiset<pr >a[N];
set<int>ap;
void add(pr val,int k){
	if(a[k].empty())ap.insert(k);
	a[k].insert(val);
}
void del(int k,pr zd){
	a[k].erase(a[k].find(zd));
	if(a[k].empty())ap.erase(k);
}
int find(int x){
	if(ud[x]==0){
		ud[x]=1;
		lst[x]=x-1;
		return x;
	}
	return lst[x]=find(lst[x]);
}
int n,m,vis[N],k,l[N],r[N],p[N],idl[N],idr[N],ans,f[N],lsh[N],tot;
signed main(){
	// freopen("1.in","r",stdin);
	ios::sync_with_stdio(false);cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;++i)cin>>l[i]>>r[i]>>p[i],idl[i]=idr[i]=i,lsh[i]=p[i];
	sort(lsh+1,lsh+n+1);m=unique(lsh+1,lsh+n+1)-lsh-1;
	for(int i=1;i<=n;++i)p[i]=lower_bound(lsh+1,lsh+m+1,p[i])-lsh;
	sort(idl+1,idl+n+1,[](int a,int b){return l[a]<l[b];});
	sort(idr+1,idr+n+1,[](int a,int b){return r[a]==r[b]?l[a]>l[b]:r[a]<r[b];});
	for(int i=1,t=1;i<=n;++i){
		int j=i;
		while(j<n&&r[idr[j+1]]==r[idr[i]])++j;
		while(t<=n&&l[idl[t]]<=r[idr[i]])add(mk(r[idl[t]],idl[t]),p[idl[t]]),++t;
		for(int k=i;k<=j;++k){
			if(vis[idr[k]])continue;
			++ans;
			int tim=find(r[idr[k]]);
			// while(ud[tim]!=0)--tim;
			if(tim<l[idr[k]]){
				cout<<"NIE\n";
				return 0;
			}
			auto it=a[p[idr[k]]].find(mk(r[idr[k]],idr[k]));
			vis[idr[k]]=1;f[idr[k]]=tim;ud[tim]=1;
			del(p[idr[k]],*it);
			vector<int>now;
			for(auto x:ap)if(x!=p[idr[k]])now.push_back(x);
			for(auto x:now){
				if(a[x].begin()->first<tim){
					cout<<"NIE\n";return 0;
				}
				vis[a[x].begin()->second]=1;
				f[a[x].begin()->second]=tim;
				del(x,*a[x].begin());
			}
			// for(int x=1;x<=m;++x)if(x!=p[idr[k]]&&!a[x].empty()){
			// 	auto it=a[x].begin();
			// 	if((*it).first<tim){
			// 		cout<<"NIE\n";return 0;
			// 	}
			// 	vis[it->second]=1;f[it->second]=tim;
			// 	a[x].erase(it);
			// }
		}
		i=j;
	}
	cout<<ans<<"\n";
	for(int i=1;i<=n;++i)cout<<f[i]<<"\n";
}
```
