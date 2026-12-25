首先一个最最最暴力的想法，先把查询的字符串全拼起来（以下记为 $sp$），然后和每个 $s_i$ 去比对 $\text{LCP}$。

看到求最长公共前缀，就不难想到可以用字典树。于是有了一个不是那么暴力的暴力：对于每个 $s_i$，把它在字典树上走过的点 $cc_p$ 加一（经过它的字符串数量）；再把 $sp$ 丢到字典树上跑，累加经过的每个点的 $cc$。这个读者不难~~感性理解~~证明是对的。

在整棵树上跑依旧很暴力，于是我们可以对字典树从上到下进行一个累加，只需查询 $sp$ 最后一个经过的 $cc$ 非 $0$ 的点就行。

不过显然，这种方法就凭字符串拼接一点就会超时，现在的关键就是如何快速找到这最后一个点。

仔细观察一下，$sp$ 每个字符所对应的字典树节点 $cc$ 是否为 $0$ 是有**单调性**的（有点拗口呢可以自行断句理解一下）。于是我们可以愉快的~~进行一个分的二~~二分，每次判断 $sp$ 当前的前缀是否在线段树上出现（可以用一个 `map` 记录字典树前缀哈希值），找到最后面的一个就行。

那么如何避免字符串拼接呢？

~~（说句闲话：我模拟赛时就是独独没想到这一点，诶不然就可以切一道 T4 了）~~

记录每个 $t_i$ 的哈希值和前缀哈希值，每次二分到一个下标，就将整串（完全出现在这个下标之前的部分）的哈希值累过来，然后单独加上（不是加法，就是表示哈希值的拼接）最后多出来的部分。~~有点像分块呢。~~ 可以在二分前预处理整串的前缀哈希值，二分中 `upper_bound` 一下。

::::success[代码 ~~但因为差一点就想到正解有点急所以码风飘逸~~]
```
//双哈希所有的哈希数组都要开两个还要取模，可读性没自然溢出强，所以我就放了自然溢出的代码啦 qwq
#include <bits/stdc++.h>
using namespace std;
const int N=2e5+3;
#define int unsigned long long
int n,m,q,hs[N],B[N],sz[N];
string s[N];
vector<int>ss[N];
unordered_map<int,int>mp;
struct trie{
	int a[N][26],cc[N],fa[N],tot;
	void add(string s){
		int nw=0;
		for(int p=0,t,j=0;j<s.size();j++){
			t=s[j]-'a';nw=nw*131+s[j];
			if(!a[p][t]) a[p][t]=++tot,fa[tot]=p;
			p=a[p][t];
			cc[p]++,mp[nw]=p;
		}
	}
	void upd(){ for(int p=1;p<=tot;p++) cc[p]+=cc[fa[p]]; }
}tr;
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;int maxx=0;
	for(int i=1;i<=n;i++){
		string ss;cin>>ss;
		int sz=ss.size();
		tr.add(ss);maxx=max(maxx,sz);
	}
	cin>>m;
	B[0]=1;
	for(int i=1;i<N;i++) B[i]=B[i-1]*131;
	for(int i=1;i<=m;i++){
		cin>>s[i];sz[i]=s[i].size();
		ss[i].push_back(0);
		for(int j=0;j<sz[i];j++) ss[i].push_back(ss[i].back()*131+s[i][j]);
		hs[i]=ss[i][sz[i]];
	}
	tr.upd();cin>>q;
	while(q--){
		int k,x;cin>>k;
		vector<int>v,hss,szz;
		hss.push_back(0),szz.push_back(0);
		for(int j=0;j<k;j++){
			cin>>x;
			v.push_back(x);
		}
		for(auto x:v) hss.push_back(hss.back()*B[sz[x]]+hs[x]),szz.push_back(szz.back()+sz[x]);
		int l=1,r=szz.back(),res=0;
		while(l<=r){
			int mid=(l+r)>>1;
			int p=upper_bound(szz.begin()+1,szz.end(),mid)-szz.begin()-1;
			int hh=hss[p];
			if(szz[p]<mid) hh=hh*B[mid-szz[p]]+ss[v[p]][mid-szz[p]];
			if(mp.find(hh)!=mp.end()) res=hh,l=mid+1;
			else r=mid-1;
		}
		cout<<tr.cc[mp[res]]<<"\n";
	}
	return 0;
}
```
::::

---
最后警示后人一下，这题似乎卡单哈希，不卡双哈希和……自然溢出……
