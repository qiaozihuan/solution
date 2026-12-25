# 题解：P6105 [Ynoi2010] y-fast trie

## 题意简述

维护一个支持插入、删除的集合，每次插入或删除后，输出里面的两个元素之和模 $C$ 的最大值，$1 \le n \le5\times 10^5$。

## 分析

首先可以把每个 $x$ 都提前模 $C$。

然后分类讨论：

- $i+j \ge C$：选择最大值和非严格次大值即可。
- $i+j \lt C$：对于每个 $i$，每次二分查找小于等于 $C-i$ 的最大数，需要考虑的是插入和删除，这样每次可能会涉及到 $O(|S|)$ 个元素的配对，重新想一下，假设修改的是 $x$，那么这些和 $x$ 配对的大部分都不会是答案，因为 $x$ 只会和能匹配到的最大的匹配，所以只有 $x \to y$ 且 $y \to x$，这才是有可能是优的，我们只需要维护这种双向数对即可，每次加入的时候直接匹配 $x$，删除 $x$ 的时候匹配 $x$ 原本的匹配，所有数对用懒删除大根堆维护即可。

## 细节

用一个 `map` 就可以维护每一类值的匹配，注意一下挑出的数对是同一个数的情况即可。

有个地方调了很久，发现是 `map` 的用法不熟悉，找次大值需要使用 `rbegin()` 的 `next` 而不是 `perv`。

## 代码

::::success[代码]
```
#include <bits/stdc++.h>
#define int long long
#define pii pair<int,int>
using namespace std;
using Clock=chrono::steady_clock;
Clock::time_point ST,ED;
#define TIME_START ST=Clock::now()
#define TIME_END ED=Clock::now(); cerr<<fixed<<setprecision(3)<<"\nTime: "<<chrono::duration<double,milli>(ED-ST).count()<<" ms"<<"\n"
constexpr int N=5e5+5;
constexpr int inf=1e18;
//constexpr int mod=0;


int n,C;
map<int,int> mp;
priority_queue<array<int,3>> q; 
int add(int a,int b){
	return a+b>=C?a+b-C:a+b;
}
void solve() {
	cin>>n>>C;
	for(int i=1,op,x,lt=0,tmp; i<=n; i++) {
		cin>>op>>x,x^=lt,tmp=x%C;
		if(op==1) {
			mp[tmp]++;
			auto it=mp.lower_bound(C-tmp);
			if(it==mp.begin())goto query;
			else {
				auto pt=prev(it);
				int ttmp=pt->first;
				if(ttmp==tmp&&pt->second==1) {
					if(pt==mp.begin())goto query;
					pt=prev(pt),ttmp=pt->first;
					q.push({add(ttmp,tmp),tmp,ttmp});
				} else q.push({add(ttmp,tmp),tmp,ttmp});
			}
		} else {
			auto it=mp.find(tmp);mp[tmp]--;
			if(it->second==0)mp.erase(it);
			it=mp.lower_bound(C-tmp);
			if(it==mp.begin())goto query;
			else {
				auto pt=prev(it);
				it=mp.lower_bound(C-pt->first);
				if(it==mp.begin())goto query;
				else {
					it=prev(it);
					if(it->first==pt->first&&it->second==1) {
						if(it==mp.begin())goto query;
						it=prev(it);
						q.push({add(pt->first,it->first),pt->first,it->first});
					} else q.push({add(pt->first,it->first),pt->first,it->first});
				}
			}
		}
query:
		if(mp.empty()||(mp.size()==1&&mp.begin()->second==1)) {
			cout<<"EE\n";
			lt=0;
		} else {
			auto it=mp.rbegin();
			if(it->second==1)lt=add(it->first,next(it)->first);
			else lt=add(it->first,it->first);
			while(q.size()) {
				auto [res,a,b]=q.top();
				q.pop();
				if(mp.count(a)&&mp.count(b)&&(a!=b||mp[a]>1)) {
					lt=max(lt,res),q.push({res,a,b});
					break;
				}
			}
			cout<<lt<<"\n";
		}
	}



}

signed main() {
	int T=1;
	cin.tie(0)->sync_with_stdio(false);
#if __linux__

#else
//	freopen("input.in","r",stdin);
//	freopen(".txt","w",stdout);
#endif
	TIME_START;
//	cin>>T;
	while(T--)solve();
	TIME_END;
}
/*
100 10
1 2
1 6
1 7
2 2
1 2
2 2
1 1
2 7
*/
```
::::
