吉诺可爱捏，九鸟可爱捏！

首先有个很显然的 $\frac{n^2}2$，我们把所有点对问一遍，那么 $(u,v)$ 有边当且仅当询问 $(u,v)$ 的答案是所有询问 $(u,*)$ 或者 $(v,*)$ 的最大值。

考虑优化，直接优化应该很困难，挖掘一下性质：

- 一个结点 $x$ 是叶子当且仅当询问 $(1,x)$ 是询问 $(1,*)$ 的最小值。
- 假如 $x$ 是叶子，询问 $(x,*)$ 即可知道所有以 $x$ 为根的子树大小。

按照这个思路询问一下，子树大小这个信息很有用啊，考虑从下往上询问，即按照子树大小从小到大来确定父亲。

我们维护一个还没有确定父亲的列表，每次加入一个点就在这个列表里面去找，次数差不多刚好是 $\frac{n^2}4$ 的，因为次数是叶子数乘上非叶子数。

咋直接确定两点之间是否有连边，其实很简单，假如我们加入了 $u$ 想判断 $v$ 是否是 $u$ 的儿子，只需要判断询问 $(u,v)$ 的答案是否是 $siz_v\times (n-siz_v)$ 即可。

直接写会 [挂一个点](https://www.luogu.com.cn/record/263019750)。加点剪枝即可。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=4e3+5;
int qwq[N];
int p[N];
set<int> st;

int query(int u,int v);

map<pair<int,int>,int> mp;
int ask(int x,int y){
	if(mp[{x,y}]) return mp[{x,y}];
	return mp[{x,y}]=query(x,y);
}

bool cmp(int x,int y){
	return qwq[x]<qwq[y];
}

vector<pair<int,int>> guess(int n){
	vector<pair<int,int>> res;
	int rt=1;
	qwq[1]=n*(n-1)/2;
	for(int i=2;i<=n;i++){
		int x=ask(1,i);
		if(x<qwq[1]) qwq[1]=x,rt=i;
	}
	for(int i=2;i<=n;i++) if(i!=rt) qwq[i]=ask(rt,i);
	qwq[rt]=n;
	for(int i=1;i<=n;i++) p[i]=i;
	sort(p+1,p+n+1,cmp);
	for(int i=1;i<=n;i++){
		if(qwq[p[i]]==1){
			st.insert(p[i]);
			continue;
		}
		vector<int> er;
		for(int j:st){
			int x=ask(p[i],j);
			if(x!=qwq[j]*(n-qwq[j])) continue;
			res.emplace_back(p[i],j);
			er.emplace_back(j);
		}
		for(int j:er) st.erase(j);
		st.insert(p[i]);
	}
	return res;
}
```
