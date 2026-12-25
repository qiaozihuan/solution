### 思路：

由题可知，由 $(i,j)$ 可以走到 $(i+r,j+c),(i+r,j-c),(i+c,j+r),(i+c,j-r)$。

那么考虑建图，现在相当于要在一个有向图中，找出最少的路径，使得这些路径经过了所有的点，即**最小路径覆盖**问题。

考虑将 $i$ 点拆为 $(i,i + n \times m)$，那么若要连边，则由 $i$ 向 $j + n \times m$ 连边，这样就得到了二分图。

那么**最小路径覆盖**就等于**原图的结点数**减去**新图的最大匹配数**。

跑匈牙利即可。

### 证明：

首先有将点 $i$ 拆为 $(i,i+ n \times m)$，若有 $x \to i + n \times m,i \to y + n \times m$，相当于 $i$ 前面连着 $x$ 后面连着 $y$。

在开始时，一个匹配都没有，即假设每个点就是一条路径，总共有 $n$ 条。

若现在 $(x,y + n \times m)$ 匹配上了，那么相当于将 $x$ 处的路径与 $y$ 处的路径合并。

那么我们每次在二分图里找一条匹配边就相当于把两条路径合成了一条路径，也就相当于路径数减少了 $1$。

所以找到了几条匹配边，路径数就减少了多少。

所以有**最小路径覆盖**等于**原图的结点数**减去**新图的最大匹配数**。

### 完整代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef double db;
const int N=2505,M=55;
inline int read(){
    int x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')
          f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=(x<<1)+(x<<3)+(c^48);
        c=getchar();
    }
    return x*f;
}
inline void write(int x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
inline char get_char(){
	char c;
    c=getchar();
    while(c!='.'&&c!='x')
	  c=getchar();
    return c;
}
int n,m,r,c,cnt,id,ans;
int a[N],f[N];
int A[M][M];
bool F[M][M];
vector<int> E[N];
inline bool check(int x,int y){
//	cerr<<x<<' '<<y<<'\n';
	if(x<1||x>n||y<1||y>m)
	  return 0;
	if(!F[x][y])
	  return 0;
	return 1;
}
inline void add(int u,int v){
//	cerr<<u<<' '<<v<<'\n';
	E[u].push_back(v);
}
inline bool dfs(int u){
	for(auto v:E[u]){
		if(f[v]==id)
		  continue;
		f[v]=id;
		if(!a[v]||dfs(a[v])){
			a[v]=u;
			return 1;
		} 
	}
	return 0;
}
inline void Match(){
	for(int i=1;i<=cnt;i++){
		id=i;
		if(dfs(i))
		  ans--;
	}
}
int main(){
	n=read(),m=read(),r=read(),c=read();
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			A[i][j]=++cnt;
			if(get_char()=='.'){
				F[i][j]=1;
				ans++;
			}
		}
		getchar();
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(!F[i][j])
			  continue;
			if(check(i+r,j+c))
			  add(A[i][j],A[i+r][j+c]);
			if(check(i+r,j-c))
			  add(A[i][j],A[i+r][j-c]);
			if(check(i+c,j+r))
			  add(A[i][j],A[i+c][j+r]);
			if(check(i+c,j-r))
			  add(A[i][j],A[i+c][j-r]);
		}
	}
	Match();
	write(ans);
	return 0;
}
```
