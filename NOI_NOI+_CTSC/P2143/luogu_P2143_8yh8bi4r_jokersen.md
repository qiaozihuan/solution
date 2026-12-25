考虑 Kruskal 求 MST 的过程：

>按边权从小到大排序，若一条边的左右端点不连通则加入这条边。

可以发现，这个过程中可能生成不同的 MST 的情况在于同一边权的边可以相互替换。

假设按顺序处理到边权为 $w$ 的边。

若这条边左右两端不连通，则一定可以加入。

若这条边左右两端被边权 $=w$ 的边连通，则可以替换那条边，也可以加入。

若这条边左右两端被边权 $<w$ 的边连通，则不可以替换那条边，不能加入。

在处理边权为 $w$ 的边时只加入边权为 $<w$ 的边，这样：可以加入 $\lrArr$ 左右两端不连通。

求出每条边能否加入 MST 后就处理完了“最小”的限制，对于生成树的限制可以使用矩阵树定理解决。

```cpp
#include<bits/stdc++.h>
#define N 105
using namespace std;
const int P=31011;
class Mat{
	private:
		int a[N][N];
	public:
		Mat(){memset(a,0,sizeof a);}
		int* operator[](const int& x){return a[x];}
		int det(int n){
			int res=1;bool f=false;
			for(int i=1;i<=n;i++)
				for(int j=i+1;j<=n;j++){
					while(a[i][i]){
						long long t=a[j][i]/a[i][i];
						for(int k=i;k<=n;k++)
							a[j][k]=(a[j][k]-t*a[i][k])%P;
						swap(a[i],a[j]),f^=1;
					}
					swap(a[i],a[j]),f^=1;
				}
			for(int i=1;i<=n;i++)
				res=1ll*res*a[i][i]%P;
			return ((f?-res:res)+P)%P;
		}
}a;int n,m,fa[N];
map<int,vector<pair<int,int>>>ed;
int find(int x){
	return fa[x]?fa[x]=find(fa[x]):x;
}
int main(){
	scanf("%d%d",&n,&m);
	for(int i=1,u,v,w;i<=m;i++)
		scanf("%d%d%d",&u,&v,&w),
		ed[w].push_back({u,v});
	for(auto p:ed){
		for(auto [u,v]:p.second){
			u=find(u),v=find(v);
			if(u^v)
				a[u][u]++,a[v][v]++,
				a[u][v]--,a[v][u]--;
		}
		for(auto [u,v]:p.second){
			u=find(u),v=find(v);
			if(u^v) fa[u]=v;
		}
	}
	printf("%d",a.det(n-1));
	return 0;
}
```
