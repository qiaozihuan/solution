## P9527 [JOISC2022] 洒水器 题解

#### 题目描述 

给定一颗树，有两种操作。

- ``` 1 x d w ``` 表示给距离```x```小于等于```d```的节点乘上```w```。

- ```2 x``` 表示查询节点```x``` 模```L```的值。

#### 分析

对于一个节点，如果 $d=1$，那么我们可以通过如下方法优化。

我们把权值节点设置为 $0,1$ 两个不同的数组，$0$ 表示这个数本身的标记，而 $1$ 表示这个节点的儿子有多少标记。

很明显，能通过找到自己和父亲的值来很快计算出答案，也能利用这个来很快标记。类推一下，就可以得出算法。

简单来说，如果一个地方标记为距离为 $d$，则标记其 $d$ 的儿子和其 $d-1$ 的儿子，然后标记父亲 $d-1$，$d-2$ 的孩子，以此类推。

#### code


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int maxn=2e5+10;

int w[maxn][42];
vector<int> v[maxn];
int fa[maxn],arr[maxn];
int vis[maxn];
int n,m,mod;
void dfs(int x,int f){
	vis[x]=true;
	for(int i=0;i<=40;i++){
		w[x][i]=1;
	}
	fa[x]=f;
	for(int k:v[x]){
		if(!vis[k]) dfs(k,x);
	}
}
void insert(int x,int da,int dep){
	if(dep==0){
		w[x][dep]=w[x][dep]*da%mod;
		return;
	}else if(x==1){
		for(int i=0;i<=dep;i++){
			w[x][i]=w[x][i]*da%mod;
		}
	}else{
		w[x][dep]=w[x][dep]*da%mod;
		w[x][dep-1]=w[x][dep-1]*da%mod;
		insert(fa[x],da,dep-1);
	}
}
int find(int x,int dep){
	if(dep>40) return 1;
	else if(x==0) return 1;
	else return find(fa[x],dep+1)%mod*w[x][dep]%mod;
}
signed main(){
	freopen("trees.in","r",stdin);
	freopen("trees.out","w",stdout);
	scanf("%lld%lld",&n,&mod);
	int a,b;
	for(int i=1;i<n;i++){
		scanf("%lld%lld",&a,&b);
		v[a].push_back(b);
		v[b].push_back(a);
	}
	for(int i=1;i<=n;i++){
		scanf("%lld",&arr[i]);
	}
	
	dfs(1,0);
	scanf("%lld",&m);
	int c,d;
	int cnt=0;
	for(int i=1;i<=m;i++){
		scanf("%lld%lld",&a,&b);
		if(a==1){
			scanf("%lld%lld",&c,&d);
			c=c%mod;
			insert(b,d,c);
		}else{
			printf("%lld\n",find(b,0)*arr[b]%mod);
		}
	}
}







```
