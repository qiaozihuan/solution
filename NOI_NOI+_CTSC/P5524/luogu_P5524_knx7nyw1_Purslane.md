# Solution

这是我做过的最简单的 Ynoi。感觉是普及 T4 难度？

考虑倒着扫描线。对于 $3$ 操作，我们追根溯源，不断模拟 $1$ 操作找到每个时刻我们想询问的位置**原来**在哪里，如果被一个区间 $2$ 覆盖了，那么可以直接停止，因为之前再怎么修改，都不会对这个点产生影响。

最开始给每个数赋一个互不相同的标号，用来区分。

考虑用一个 `set` 维护**当前哪些原始标号有未处理的操作 $3$**，并且以他们目前在序列中的顺序（`pair` 中的第一关键字）排序。

然后对于操作 $1$，我们暴力修改两个位置。

对于操作 $2$，暴力找这个区间内存在的数。这样暴力的总次数就等于操作 $3$ 的总次数。

然后用一个 BIT 维护当前所有操作 $3$ 的答案。单点修改区间查询。

复杂度 $O(n \log n)$。有点卡常。但是你记录一下哪些数在 `set` 里面哪些不在就可以减小常数，足以通过本题。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=1e6+10;
int n,m,q,flg[MAXN],ori[MAXN],op[MAXN],l[MAXN],r[MAXN],v[MAXN];
vector<int> tmp[MAXN];
vector<pair<int,int>> qr[MAXN];
set<pair<int,int>> st;
ll tr[MAXN],ans[MAXN];
void update(int pos,ll v) {
	while(pos<=m) tr[pos]+=v,pos+=pos&-pos;
	return ;
}
ll query(int pos) {
	ll ans=0;
	while(pos) ans+=tr[pos],pos-=pos&-pos;
	return ans;	
}
int read(void) {
	int s=0;char ch=getchar();
	while(ch<'0'||ch>'9') ch=getchar();
	while(ch>='0'&&ch<='9') s=(s<<1)+(s<<3)+(ch^48),ch=getchar();
	return s;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	n=read(),m=read(),q=read();
	ffor(i,1,n) ori[i]=i;
	ffor(i,1,m) {
		op[i]=read();
		if(op[i]==1) l[i]=read(),r[i]=read(),swap(ori[l[i]],ori[r[i]]);
		if(op[i]==2) l[i]=read(),r[i]=read(),v[i]=read();
		if(op[i]==3) l[i]=read();
	}
	ffor(i,1,q) {
		int l=read(),r=read();
		qr[l].push_back({r,i});	
	}
	roff(i,m,1) {
		if(op[i]==1) {
			if(flg[l[i]]) st.erase({l[i],ori[l[i]]}),st.insert({r[i],ori[l[i]]});	
			if(flg[r[i]]) st.erase({r[i],ori[r[i]]}),st.insert({l[i],ori[r[i]]});
			swap(flg[l[i]],flg[r[i]]),swap(ori[l[i]],ori[r[i]]);
		}
		else if(op[i]==2) {
			vector<int> del;
			auto it=st.lower_bound({l[i],0});
			while(it!=st.end()&&it->first<=r[i]) {
				int id=it->second;
				for(auto pos:tmp[id]) update(pos,v[i]);
				tmp[id].clear(),flg[it->first]=0; del.push_back(it->first);
				it++;	
			}
			for(auto id:del) st.erase({id,ori[id]});
		}
		else {
			tmp[ori[l[i]]].push_back(i);
			if(flg[l[i]]==0) flg[l[i]]=1,st.insert({l[i],ori[l[i]]});
		}
		for(auto pr:qr[i]) ans[pr.second]=query(pr.first);
	}
	ffor(i,1,q) printf("%lld\n",ans[i]);
	return 0;
}
```
