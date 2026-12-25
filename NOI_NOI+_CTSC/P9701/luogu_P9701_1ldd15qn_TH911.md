> [题目传送门](https://www.luogu.com.cn/problem/P9701)
>
> [看看吧求求了/kel](https://www.cnblogs.com/TH911/p/-/P9701)

# 题意分析

以下记 $(u,v,w)$ 得到的边为特殊边，$\vert x-y\vert$ 得到的边为朴素边。

无向图最小生成树，考虑 Brouvka；但是发现点数 $n\leq10^9$，不可做。

容易发现有用的点只有 $\mathcal O(m)$ 个：如果点 $x,x-1$ 均没有被特殊边链接，则 $x,x-1$ 在最小生成树里的形态一定是通过边权为 $1$ 的朴素边连接的。

所以可以缩点，缩到 $\mathcal O(m)$ 个有效点后再考虑如何 Brouvka。

此时每个点 $x$ 代表一个区间 $[l_x,r_x]$ 内的点，不妨令其单调不降，令 $i<j$，$i,j$ 的距离 $\operatorname{dist}(i,j)=l_j-r_i$。

如果一个点 $x$ 不是特殊点，那么有其贡献为 $r_x-l_x$，这一部分可以先计入答案。

之后就只有 Brouvka，考虑从一个点 $u$ 连向其他连通块的所有边里找最小边。

特殊边是容易的，对于朴素边，考虑其实只有两条是有效的。即里 $u$ 最近的不在同一个连通块，也没有特殊边的点。

维护两个指针，暴力跳的复杂度是 $\mathcal O(m)$ 的，复杂度会炸掉，考虑优化。

考虑每次都暴力跳，其实很多是重复的，在每一轮 Brouvka 开始时，提前维护好 $\textit{pre}_x,\textit{suf}_x$ 表示 $[1,x),(x,n]$ 中里 $x$ 最近的不在同一连通块里的点。这可以 $\mathcal O(m)$ 递推。

还需要处理没有特殊边，这个可以暴力跳，因为这样的点一共只有 $\mathcal O(m)$ 个，每一轮的总复杂度 $\mathcal O(m)$。

空间无脑开 $10$ 倍即可，时间复杂度 $\mathcal O(m\alpha(m)\log m)$，精细实现可以去掉 $\alpha(m)$。

# AC 代码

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
#include<unordered_set>
using namespace std;
typedef long long ll;
constexpr const int N=1e6,inf=0x3f3f3f3f;
int n;
struct node{
	int l,r;
	bool flag;
}a[N+1];
vector<pair<int,int>>g[N+1];
unordered_set<int>eg[N+1];
int id(int pos){
	int l=1,r=n;
	while(l<=r){
		int mid=l+r>>1;
		if(pos<a[mid].l){
			r=mid-1;
		}else if(pos<=a[mid].r){
			return mid;
		}else{
			l=mid+1;
		}
	}
}
void build(vector<tuple<int,int,int>>e){
	vector<int>pos;
	for(auto &[u,v,w]:e){
		if(u>v){
			swap(u,v);
		}
		pos.push_back(u);
		pos.push_back(v);
	}
	sort(pos.begin(),pos.end());
	pos.resize(unique(pos.begin(),pos.end())-pos.begin());
	int cnt=0;
	for(int i=0;i+1<pos.size();i++){
		a[++cnt]={pos[i],pos[i],false};
		if(pos[i]+1<=pos[i+1]-1){
			a[++cnt]={pos[i]+1,pos[i+1]-1,true};
		}
	}
	a[++cnt]={pos.back(),pos.back(),false};
	n=cnt;
	for(int i=1;i<=n;i++){
		g[i].resize(0);
		eg[i].clear();
	}
	for(auto [u,v,w]:e){
		u=id(u),v=id(v);
		if(u!=v){
			g[u].push_back({v,w});
			g[v].push_back({u,w});
			eg[u].insert(v);
			eg[v].insert(u);
		}
	}
}
struct dsu{
	int f[N+1],size[N+1];
	
	int find(int x){
		if(f[x]!=x){
			return f[x]=find(f[x]);
		}
		return x;
	}
	void build(int n){
		for(int i=1;i<=n;i++){
			f[i]=i;
			size[i]=1;
		}
	}
	void merge(int x,int y){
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
int dist(int i,int j){
	if(!(1<=i&&i<=n&&1<=j&&j<=n)){
		return inf;
	}
	if(a[i].l>a[j].l){
		swap(i,j);
	}
	return a[j].l-a[i].r;
}
ll Brouvka(){
	ll ans=0;
	int last=n;
	dsu.build(n);
	static int l[N+1],r[N+1];
	while(true){
		static int Min[N+1],id[N+1];
		fill(Min+1,Min+n+1,inf);
		fill(id+1,id+n+1,0);
		
		for(int x=1;x<=n;x++){
			if(dsu.find(x)==dsu.find(x-1)){
				l[x]=l[x-1];
			}else{
				l[x]=x-1;
			}
		}
		r[n+1]=0;
		for(int x=n;1<=x;x--){
			if(dsu.find(x)==dsu.find(x+1)){
				r[x]=r[x+1];
			}else{
				r[x]=x+1;
			}
		}
		
		for(int u=1;u<=n;u++){
			for(auto [v,w]:g[u]){
				if(dsu.find(u)==dsu.find(v)){
					continue;
				}
				if(w<Min[dsu.find(u)]){
					Min[dsu.find(u)]=w;
					id[dsu.find(u)]=dsu.find(v);
				}
			}
			int p=u;
			while(0<p&&(dsu.find(p)==dsu.find(u)||eg[u].count(p))){
				if(dsu.find(p)==dsu.find(u)){
					p=l[p];
				}else{
					p--;
				}
			}
			if(dist(p,u)<Min[dsu.find(u)]){
				Min[dsu.find(u)]=dist(p,u);
				id[dsu.find(u)]=dsu.find(p);
			}
			p=u;
			while(p<n+1&&(dsu.find(p)==dsu.find(u)||eg[u].count(p))){
				if(dsu.find(p)==dsu.find(u)){
					p=r[p];
				}else{
					p++;
				}
			}
			if(dist(p,u)<Min[dsu.find(u)]){
				Min[dsu.find(u)]=dist(p,u);
				id[dsu.find(u)]=dsu.find(p);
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
	return ans;
}
int main(){
	/*freopen("test.in","r",stdin);
	freopen("test.out","w",stdout);*/
	
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	
	int T;
	cin>>T;
	while(T--){
		int m;
		cin>>n>>m;
		vector<tuple<int,int,int>>e(m);
		bool flag=true;
		for(auto &[u,v,w]:e){
			cin>>u>>v>>w;
			if(u==1&&v==n||u==n&&v==1){
				flag=false;
			}
		}
		if(flag){
			e.push_back({n,1,n-1});
		}
		build(e);
		ll ans=0;
		for(int i=1;i<=n;i++){
			ans+=a[i].flag*(a[i].r-a[i].l);
		}
		ans+=Brouvka();
		cout<<ans<<'\n';
	}
	
	cout.flush();
	
	/*fclose(stdin);
	fclose(stdout);*/
	return 0;
}
/*
1
5 3
1 2 5
2 3 4
1 5 0

4
*/
```
