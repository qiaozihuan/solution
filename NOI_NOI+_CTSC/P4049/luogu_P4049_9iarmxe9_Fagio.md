首先三维可以直接变成两维，因为总和不变。

然后考虑两种合金材料能组成的合金是哪些。

显然，如果用坐标轴上的点 $(a_i,b_i)$ 来代表一种合金和两个金属含量的话，两种合金材料能合成的合金材料一定都在这两个点之间的线段上。

三个点呢？显然是这三个点所形成的三角形内部的点。

然后可以发现，其实要问的就是包住这所有点的最小点数的凸包。

可以注意到对于一个凸包上的边，里面的所有点一定都在这个边的同一侧，所以判断一下是不是每个点都在这条边的同一侧来判断这条边能不能要。

最后跑出能要的边就可以用 Floyd 求最小环，最小环的求法就是跑 Floyd 最短路然后看最小的 $f_{i,i}$。

代码：

```c++
#include<bits/stdc++.h>
using namespace std;
const double eps=1e-8;
const int inf=0x3f3f3f3f;
int n,m,g[505][505];
double a[505],b[505],d[505],e[505];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>m>>n;
	memset(g,0x3f,sizeof g);
	for(int i=1;i<=m;i++){
		double c;
		cin>>a[i]>>b[i]>>c;
	}
	for(int i=1;i<=n;i++){
		double f;
		cin>>d[i]>>e[i]>>f;
	}
	for(int i=1;i<=m;i++){
		int flag=1;
		for(int j=1;j<=n;j++){
			if(fabs(d[j]-a[i])>eps||fabs(e[j]-b[i])>eps){
				flag=0;
				break;
			}
		}
		if(flag){
			cout<<1;
			return 0;
		}
	}
	for(int i=1;i<=m;i++){
		for(int j=1;j<=m;j++){
			if(i==j) continue;
			int flag=1;
			int online=1;
			for(int k=1;k<=n;k++){
				double cr=(a[j]-a[i])*(e[k]-b[i])-(b[j]-b[i])*(d[k]-a[i]);
				if(cr<-eps) flag=0;
				if(fabs(cr)>eps) online=0;
			}
			if(!flag) continue;
			if(online){
				double dx=a[j]-a[i],dy=b[j]-b[i];
				double len2=dx*dx+dy*dy;
				if(len2<eps*eps) continue;
				int cover=1;
				for(int k=1;k<=n;k++){
					double t=((d[k]-a[i])*dx+(e[k]-b[i])*dy)/len2;
					if(t<-eps||t>1+eps){
						cover=0;
						break;
					}
				}
				if(!cover) continue;
			}
			g[i][j]=1;
		}
	}
	for(int k=1;k<=m;k++){
		for(int i=1;i<=m;i++){
			for(int j=1;j<=m;j++){
				g[i][j]=min(g[i][j],g[i][k]+g[k][j]);
			}
		}
	}
	int ans=inf;
	for(int i=1;i<=m;i++){
		ans=min(ans,g[i][i]);
	}
	if(ans==inf) cout<<-1;
	else cout<<ans;
	return 0;
}
```
