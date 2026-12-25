急了。

考虑一个数 $x$ 如何可能成为答案。

- 所有区间都不包含 $x$。

- 所有 $<x$ 的非负数，有 $\le k$ 个元素不是在所有区间都出现的。

那么 $x$ 可能成为 $ans_k$。

那我们如何处理这些东西呢？

考虑处理每个区间是困难的，所以对于每个数考虑。

对于一个数 $w$，它在序列里的出现拿出来，组成序列 $p_w:\{pos_1,pos_2,\dots\}$，还是不太好看，正难则反，我们记录 $cnt_w$ 表示有多少个区间不包含 $w$。

那么对于 $w$ 我们只需要维护 $[1,pos_1-1],[pos_1+1,pos_2-1]\dots$ 这些区间就好，判断有多少个区间被包含在里面。

这个东西咋做？扫描线维护一下。具体来说，就是树状数组维护每个查询区间的左端点，然后对于每个数字的每个区间，扫描到右端点的时候，查询一下左端点就好。

有了 $cnt_w$ 之后，最后暴力统计一下就好，记得要取前缀 $\max$，不然会出问题。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n,m;
int a[2000005];
struct node{
	int tree[2000005];
	inline int lowbit(int x){
		return x&(-x);
	}
	inline void add(int p,int x){
		for (int i=p;i<=n;i+=lowbit(i)){
			tree[i]+=x;
		}
		return;
	}
	inline int ask(int p){
		int res=0;
		for (int i=p;i;i-=lowbit(i)){
			res+=tree[i];
		}
		return res;
	}
}T;
vector<int>q[2000005];
vector<int>p[2000005];
vector<pair<int,int> >ask[2000005];
int cnt[2000005];
int ans[2000005];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	memset(ans,-1,sizeof(ans));
	cin>>n>>m;
	for (int i=1;i<=n;i++){
		cin>>a[i];
		p[a[i]].push_back(i);
	}
	for (int i=1;i<=m;i++){
		int l,r;
		cin>>l>>r;
		q[r].push_back(l);
	}
	for (int i=0;i<=2*n;i++){
		if (!p[i].size()){
			cnt[i]=m;
			continue;
		}
		int l;
		int r=p[i][0];
		if (r!=1){
			ask[r-1].push_back(make_pair(1,i));
		}
		for (int j=1;j<p[i].size();j++){
			l=r;
			r=p[i][j];
			ask[r-1].push_back(make_pair(l+1,i));
		}
		if (r!=n){
			ask[n].push_back(make_pair(r+1,i)); 
		}
	}
	int now=0;
	for (int i=1;i<=n;i++){
		for (int j=0;j<q[i].size();j++){
			T.add(q[i][j],1);
			now++;
		}
		for (int j=0;j<ask[i].size();j++){
			int l=ask[i][j].first;
			int id=ask[i][j].second;
			int w=now-T.ask(l-1);
			cnt[id]+=w;
		}
	}
	int sum=0;
	for (int i=0;i<=2*n;i++){
		if (cnt[i]==m){
			ans[sum]=max(ans[sum],i);
		}
		if (cnt[i]!=0){
			sum++;
		}
	}
	for (int i=1;i<=n;i++){
        ans[i]=max(ans[i],ans[i-1]);
    }
    for (int i=0;i<=n;i++){
        cout<<ans[i]<<'\n';
    }

	
	return 0;
}
```
