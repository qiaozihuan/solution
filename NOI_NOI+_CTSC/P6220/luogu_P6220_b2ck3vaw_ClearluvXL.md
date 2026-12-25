# Skandi

## 题目解读

这个题目的解释简直是依托答辩啊。

其实就是，现在给一张 $n\times m$ 的矩阵。其中是 1 的点可以向右扩张 1，也可以向下扩张 1，直到跑到边界或者遇到另一个原本是 1 的点，就停止。问最少需要多少次操作可以把整个图全部变成 1。给出数据保证一定有解。

## 思路

很明显，每一个是 0 的点最多只会被两种情况染色，从左和从上。那么我们假设这个点从左边会被第 $i$ 个点染色，向上会被第 $j$ 个点染色。那么我们将 $i,j$ 连一个边。左边的点放左边，上面的点放右边的话，那么这道题就变成了一个最小点覆盖的问题了。

为什么是一个最小点覆盖的问题呢？其实我们每一条边都代表了一个 0 格，那么要求使用最小的操作来使得全图变 1，不就是使得每一条边至少有一个端点被选上的最小选择方案吗？所以这题是一个最小点覆盖。

根据一个著名的定理，**二分图的最小点覆盖 = 二分图的最大匹配**。所以此时就能得出操作最少的次数了。

麻烦的是输出方案。也就是最小的点覆盖集合。

那么先求出二分图的最大匹配。

然后，按照求最小点覆盖的方式，将左侧没有匹配的点再求一次增广路，并标记路途中的点。左边没有被标记的点和右边标记了的点即为最小点覆盖中的点。

最小点覆盖集中左边的点，对应操作为 `DESNO`。右边的点，对应操作为 `DOLJE`。

所以建议先去预习或者打一遍最大匹配和求最小点覆盖的板子。

## 代码

```c++
#include<bits/stdc++.h>
#define endl '\n' 

using namespace std;

const int N=510;
const int INF=0x3f3f3f3f;

typedef long long ll;
typedef pair<int,int> pii;

int n,m;
int a[N][N];

int id(int x,int y){
	return (x-1)*m+y;
}//end

int l[N][N],up[N][N];

vector<int> e[N*N];

void add(int u,int v){
	e[u].push_back(v);
}//end

void build(){
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(a[i][j]==0) continue;
			int pos=j;
			while(j<m&&a[i][j+1]==0){
				++j;
				l[i][j]=id(i,pos);
			}
		}
	}
	for(int j=1;j<=m;j++){
		for(int i=1;i<=n;i++){
			if(a[i][j]==0) continue;
			int pos=i;
			while(i<n&&a[i+1][j]==0){
				++i;
				up[i][j]=id(pos,j);
			}
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(a[i][j]==1) continue;
			add(l[i][j],up[i][j]);
		}
	}
}//end

int visl[N*N],visr[N*N],nowidx;
int match[N*N];

bool mat[N*N];//左边匹配点 

bool dfs(int x){
	visl[x]=nowidx;
	for(int y:e[x]){
		if(visr[y]==nowidx) continue;
		visr[y]=nowidx;
		if(!match[y]||dfs(match[y])){
			match[y]=x;
			return true; 
		}
	}
	return false;
}//end

map<int,string> ys;

int main(){
	ios::sync_with_stdio(0);
	
	ys[0]="DESNO"; ys[1]="DOLJE";
	
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			char x; cin>>x;
			a[i][j]=x-'0';	
		}
	} 
	
	build();
	
	int ans=0;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			++nowidx;
			if(dfs(id(i,j))){
				ans++;
				mat[id(i,j)]=1;
			}
		}
	}
	
	cout<<ans<<endl;
	
	++nowidx;
	
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(!mat[id(i,j)]){
				dfs(id(i,j));
			}
		}
	}
	
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			int nowid=id(i,j);
			if(visl[nowid]!=nowidx){
				cout<<i<<" "<<j<<" "<<ys[0]<<endl;
			}
			if(visr[nowid]==nowidx){
				cout<<i<<" "<<j<<" "<<ys[1]<<endl;
			}
		}
	}
	
	
	return 0;
}//end
```
