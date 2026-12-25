简要题意：给出一条边带权的树，多次查询一条链上权值的最长不下降子序列长度。

设 $f_{i,j}$ 表示考虑了若干元素，第一个值 $\ge i$，最后一个值 $\le j$ 的最长不下降子序列长度。

状态这样设是为了能 $\mathcal O(V^3)$ 合并，等价于做了一个前缀、后缀 $\max$ 优化。

假设要合并两个部分，记接在在前面的为 $l$、后面的为 $r$，转移式为

$$
f_{i,j}=\max_{k}(l_{i,k}+r_{k,j})
$$

这等价于 $(\max,+)$ 矩阵乘法，具有结合律。

那么问题变为静态树上半群查询，用倍增可以简单地做到 $\mathcal O((n+q)V^3\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;enum{N=30005};
int n,q,ans,d[N],fa[20][N];vector<pair<int,int>>s[N];
struct Data{
	int a[5][5];Data(){memset(a,0,100);}
	Data operator+(const Data &x){
		Data v;for(int i=0;i<5;i++) for(int j=i;j<5;j++)
			for(int k=i;k<=j;k++) v.a[i][j]=max(v.a[i][j],a[i][k]+x.a[k][j]);
		return v;
	}
}f[20][N],g[20][N];
void dfs(int x){
	d[x]=d[fa[0][x]]+1;for(auto [p,w]:s[x]) if(p^fa[0][x]){
		for(int i=0;i<=w;i++) for(int j=w;j<5;j++)
			f[0][p].a[i][j]=g[0][p].a[i][j]=1;fa[0][p]=x,dfs(p);
	}
}
int main(){
	scanf("%d",&n);for(int i=n,u,v,w;--i;) scanf("%d%d%d",&u,&v,&w),
		s[u].push_back({v,--w}),s[v].push_back({u,w});dfs(1);
	for(int i=1;1<<i<=n;i++) for(int j=1;j<=n;j++)
		fa[i][j]=fa[i-1][fa[i-1][j]],
		f[i][j]=f[i-1][j]+f[i-1][fa[i-1][j]],
		g[i][j]=g[i-1][fa[i-1][j]]+g[i-1][j];
	scanf("%d",&q);for(int x,y;q--;){scanf("%d%d",&x,&y);Data L,R;
		for(int i=15,v=abs(d[x]-d[y]);~i;v&1<<i?d[x]>d[y]?
			L=L+f[i][x],x=fa[i][x]:(R=g[i][y]+R,y=fa[i][y]):0,i--);
		for(int i=15,u,v;~i;(u=fa[i][x])^(v=fa[i][y])?L=L+f[i][x],R=g[i][y]+R,x=u,y=v:0,i--);
		if(x^y) L=L+f[0][x],R=g[0][y]+R;printf("%d\n",max((L+R).a[0][4],0));
	}
	return 0;
}
```
