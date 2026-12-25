kruskal 重构是我能想到最好时限并且不需要啥 ds 基础的做法，只用到了树状数组和并查集。

注意到每次一次拆边，分成连通块 $L,R$，贡献 $2|V_L||V_R|c_{e_i}$。

相当于对于每一个点对，一个点在 $V_L$，一个点在 $V_R$，都贡献了 $2c_{e_i}$。

这也是这个点对唯一一次贡献。

考虑对于任意点对，二者只在变得不连通的那一次贡献边权的两倍，即两个点的简单路径上第一个删掉的边边权的两倍。

为了最大化点权和，我们贪心就是尽量贡献大边权。

所以先删除大边权再删除小边权，发现此时对于每个点对都优秀。

此时疲劳度已经确定。

所以删除顺序就是边权从大到小第一关键字，编号从小到大第二关键字。

出题人显然为了让这道题不黄，所以缝合了一个炭之魔女沙耶，让这个题蓝了起来。

如果离线可以倒着并查集做。

不过由于在线（我是不会告诉你我想完离线才发现强制在线的）。

所以我们要换做法（事后发现似乎在线比离线更好写？）。

考虑虽然修改是在线的，但是删边是可以离线的啊！

我们还是回想离线的过程，倒着跑去连边，我们尝试思考 kruskal 重构树去连边，每次不是直接连，而是新建一个节点，分别连两个节点所在连通块的根作为儿子。

惊人的一幕出现了，最后的 kruskal 重构树竟然让把原先的树压成了一条链！而且每次连边相当于对链上的两个区间首位相连。

所以问题转化成了链上问题。

每次断边就是计算左右两个儿子所代表区间大小，然后分别进行区间加，再配合单点修改，可以拆成询问单点权值，单点减，单点加，全局和随便维护，树状数组就可以了！

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
struct edge{
	int u,v,w;
	int t;
}e[100009];
bool cmp(edge u,edge v){
	return u.w==v.w?u.t>v.t:u.w<v.w;
}
int n; 
int fa[200009];
int getfa(int t){
	if(t==fa[t]){
		return t;
	}
	return fa[t]=getfa(fa[t]);
}
int ls[200009],rs[200009];
int p[100009];
int inn;
int l[200009],r[200009];
void dfs(int t){
	if(!t){
		return;
	}
	if(t>n){
		l[t]=inn+1;
		dfs(ls[t-n]);
		dfs(rs[t-n]);
		r[t]=inn;
	}else if(t<=n){
		p[t]=++inn; 
		l[t]=r[t]=inn;
	}
}
struct szsz{
	int f[100009];
	int lowbit(int t){
		return t&(-t); 
	}
	void ps(int t,int k){
		while(t<=n){
			f[t]+=k;
			t+=lowbit(t);
		}
	}
	int qq(int t){
		int ans;
		ans=0;
		while(t){
			ans+=f[t];
			t-=lowbit(t);
		}
		return ans;
	}
	void plus(int l,int r,int k){
		ps(l,k),ps(r+1,-k);
	}
	int query(int t){
		return qq(t);
	}
}f;
signed main(){
	cin>>n;
	for(int i=1;i<n;i++){
		cin>>e[i].u>>e[i].v>>e[i].w;
		e[i].t=i;
	}
	sort(e+1,e+n,cmp);
	for(int i=1;i<=2*n-1;i++){
		fa[i]=i;
	}
	for(int i=1;i<n;i++){
		ls[i]=getfa(e[i].u);
		rs[i]=getfa(e[i].v);
		fa[ls[i]]=i+n;
		fa[rs[i]]=i+n;
	}
	dfs(2*n-1);
	int sum;
	sum=0;
	int x;
	x=0;
	int ans;
	ans=0;
	for(int i=n-1;i>=1;i--){
		int u,v;
		u=ls[i],v=rs[i];
		int L,R;
		L=r[u]-l[u]+1,R=r[v]-l[v]+1;
		f.plus(l[u],r[u],R*e[i].w);
		f.plus(l[v],r[v],L*e[i].w);
		sum+=2*L*R*e[i].w;
		int t,w;
		cin>>t>>w;
		t^=x,w^=x;
		t=p[t];
		int g;
		g=f.query(t);
		sum-=g;
		f.plus(t,t,w-g);
		sum+=w;
		x=sum;
		ans^=sum;
	}
	cout<<ans;
	return 0;
}
```
