## P6008 解题报告

## 前言

为数不多的独立做出来的蓝牌数数题。

可能因为这个题没有那么数数。

## 思路分析

首先看到连通块，想到并查集。

其次看到 $10^9+7$，想到 dp。

注意到可以以并查集合并的顺序来转移

设 $f_i$ 表示第 $i$ 个并查集内方案总数，$s_i$ 表示第 $i$ 个并查集中和 $i$ 直接连边的点集，则转移为：

$$f_i=1+\prod_{j \in s_i} f_j$$

目标答案为：

$$ans=\prod_{i} f_i$$

即所有连通块答案的积。

注意一下转移顺序就行了，感觉没什么细节。

  时间复杂度为 $O(nm \log n)$。

## 代码实现

```cpp

#include<bits/stdc++.h>
#define int long long
using namespace std;
const int mod=1e9+7;
int n,m,ans;
int id(int i,int j){
	return (i-1)*m+j;
}
char mp[1005][1005];
int fa[1000005],val[1000005],vis[1000005];
void init(){
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			fa[id(i,j)]=id(i,j); 
			val[id(i,j)]=1;
		}
	}
}
int find(int x){
	if(fa[x]==x) return x;
	else return fa[x]=find(fa[x]);
}
void merge(int x,int y){
	x=find(x);
	y=find(y);
	if(x==y) return;
	fa[y]=x;
	val[x]=(val[x]*val[y])%mod;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0); 
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>mp[i][j];
		}
	}
	init();
	for(int i=n-1;i>=2;i--){
		for(int j=2;j<m;j++){
			if(mp[i][j]=='#') continue;
			if(mp[i][j-1]==mp[i][j]) merge(id(i,j-1),id(i,j));
		}
		for(int j=2;j<m;j++){
			if(mp[i][j]=='#') continue;
			if(mp[i+1][j]==mp[i][j]) merge(id(i,j),id(i+1,j));
		}
		for(int j=2;j<m;j++){
			if(vis[find(id(i,j))]) continue;
			vis[find(id(i,j))]=1;
			val[find(id(i,j))]++;
		}
	}
	ans=1;
	for(int i=n-1;i>=2;i--){
		for(int j=2;j<m;j++){
			if(mp[i][j]=='#') continue;
			if(fa[id(i,j)]==id(i,j)){
				ans=ans*val[id(i,j)]%mod; 
			}
		}
	}
	cout<<ans;
	return 0;
}

```
