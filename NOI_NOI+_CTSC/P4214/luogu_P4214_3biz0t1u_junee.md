# P4214 题解

## 前置知识

边双，哈希。

## 题目分析

非常好的神仙题，使我的脑子旋转。

首先注意到题目条件，**每个节点最多可以连接 3 条管道**，这个条件非常突兀，实际上仔细想一想会发现，这个条件告诉我们最大流 $\le 3$！

考虑把最大流转化为最小割。

思考最小割四种取值什么时候会取到？

1.当两个点不连通时，可知最小割为 0。

2.当最小割为 1 时，即割掉一个边就会断，很容易让我们想到边双里的桥，求一次边双即可。

这里给出一个 dfs 序求边双的代码。

```
void dfs(int u,int from){
	stk[++tt]=u;
	instk[u]=1;
	st[u]=1;
	for(int i=h[u];~i;i=ne[i]){
		int j=e[i];
		if(i==(from^1)||bre[i])continue;
		if(!st[j]){
			dfs(j,i);
			s[u]+=s[j];
		}
		else if(instk[j])s[u]++,s[j]--;
	}
	instk[u]=0;
	if(!s[u]){
		cnt++;
		int y;
		do{
			y=stk[tt--];
			id[y]=cnt;
		}while(y!=u);
	}
}
```

3.当最小割为 2 时，其实就是多割掉一条边。

发现 $m$ 比较小，考虑暴力割边再求边双，如果割成两个边双则最小割为 2，考虑用哈希 $O(1)$ 判断即可。

4.当最小割为 3 怎么判断？非前面三种不就是这种情况。

## Code

```
#include<iostream>
#include<iomanip>
#include<cstring>
#include<algorithm>
#include<cmath>
#include<random>
#include<chrono>
using namespace std;
mt19937_64 rnd(chrono::steady_clock::now().time_since_epoch().count());
typedef long long LL;
typedef unsigned long long ULL;
const int N=1e4+10,base=13331;
int h[N],e[N*2],ne[N*2],idx;
int n,m; 
int fa[N];
ULL hsh[N];
int st[N],bre[N],s[N],instk[N],stk[N],id[N],tt,cnt;
int ans=0;
void add(int a,int b){
	e[idx]=b,ne[idx]=h[a],h[a]=idx++;
}
int find(int x){
	if(fa[x]!=x)fa[x]=find(fa[x]);
	return fa[x];
}
void merge(int x,int y){
	x=find(x),y=find(y);
	if(x!=y)fa[x]=y;
}
void dfs(int u,int from){
	stk[++tt]=u;
	instk[u]=1;
	st[u]=1;
	for(int i=h[u];~i;i=ne[i]){
		int j=e[i];
		if(i==(from^1)||bre[i])continue;
		if(!st[j]){
			dfs(j,i);
			s[u]+=s[j];
		}
		else if(instk[j])s[u]++,s[j]--;
	}
	instk[u]=0;
	if(!s[u]){
		cnt++;
		int y;
		do{
			y=stk[tt--];
			id[y]=cnt;
		}while(y!=u);
	}
}
void clear(){
	cnt=tt=0;
	for(int i=1;i<=n;i++)st[i]=s[i]=instk[i]=0;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++)fa[i]=i,h[i]=-1;
	while(m--){
		int a,b;
		cin>>a>>b;
		add(a,b),add(b,a);
		merge(a,b);
	}
	for(int i=0;i<idx;i+=2){
		bre[i]=bre[i^1]=1;
		clear();
		for(int j=1;j<=n;j++)
			if(!st[j])dfs(j,-1);
		for(int j=1;j<=n;j++)hsh[j]=hsh[j]*base+id[j];
		bre[i]=bre[i^1]=0;
	}
	clear();
	for(int i=1;i<=n;i++){
		if(!st[i])dfs(i,-1);
	}
	for(int i=1;i<=n;i++){
		for(int j=i+1;j<=n;j++){
			if(find(i)!=find(j))continue;
			if(id[i]!=id[j])ans++;
			else if(hsh[i]!=hsh[j])ans+=2;
			else ans+=3;
		}
	}
	cout<<ans;
	return 0;
}
```
