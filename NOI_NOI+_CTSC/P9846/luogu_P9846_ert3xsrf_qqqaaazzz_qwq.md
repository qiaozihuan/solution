难道这样不是更好做吗？111

设 $f_{l,r,k}$ 表示填好了 $(l,r)$ 的答案，目前用了 $k$ 条边，最大答案是多少？

这样转移的话，你当前的状态能不能继续下去就一目了然了，额外定义 $n+i$ 表示完全包含了 $i$。

这样复杂度是显然的 $\Theta(n^3)$，见代码：

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
/*
by qqqaaazzz
*/
int n;
int a[410];
vector<int> v[410];
int f[410][410];//滚动数组优化 
int g[410][410];
int dis[410][410];
int able[410][410];//(i,j) 这样的时候，最多填多少条边？ 

void init(int d,int rt,int D,int fa){
	dis[rt][d] = D;
	for (auto i : v[d]){
		if(i!=fa) init(i,rt,D+1,d);
	}
}
int turn(int x){
	if(x<=n) return x;
	return x-n;
}
int find(int d,int fa){
	int res = 1;
	for (auto i : v[d]){
		if(i!=fa) res += find(i,d);
	}
	return res;
}

signed main()
{
	int t;
	cin >> t;
	while(t--){
		cin >> n;
		for (int i=1;i<=n;i++) cin >> a[i];
		for (int i=1;i<=n+1;i++) v[i].clear();
		++n;
		
		for (int i=1;i<=n-1;i++){
			int x,y;
			cin >> x >> y;
			v[x].push_back(y);
			v[y].push_back(x);
		}
		if(n==2){
			cout << a[1] << "\n";
			continue;
		}
		
		for (int i=1;i<=n;i++){
			init(i,i,0,0);//预处理所有点对的距离 
		}
		
		for (int i=1;i<=2*n;i++) for (int j=1;j<=2*n;j++) f[i][j] = -1e18;
		
		for (int i=1;i<=2*n;i++){
			for (int j=1;j<=2*n;j++){
				if(dis[turn(i)][turn(j)]<=1) continue;//不行
				f[i][j] = 0;
				
				able[i][j] = n-1;
				
				if(i<=n){
					int fa = 0;
					for (auto k : v[i]) if(dis[k][turn(j)]<dis[i][turn(j)]) fa = k;
					able[i][j] -= find(i,fa);
				}
				if(j<=n){
					int fa = 0;
					for (auto k : v[j]) if(dis[k][turn(i)]<dis[j][turn(i)]) fa = k;
					able[i][j] -= find(j,fa);
				}
			}
		}
		int ans = 0;
		for (int t=0;t<=n;t++){
			for (int i=1;i<=2*n;i++) for (int j=1;j<=2*n;j++) g[i][j] = -1e18;
			for (int i=1;i<=2*n;i++){
				for (int j=1;j<=2*n;j++){
					//目前是 (i,j)
					
					//不扩展 (i,j) 
					if(t+1<=able[i][j]) g[i][j] = max(g[i][j],f[i][j]);
					
					//扩展一步，也可以当场结束 
					if(i<=n){
						g[n+i][j] = max(g[n+i][j],f[i][j]+a[t+1]);
						for (auto k : v[i]){
							if(dis[k][turn(j)]>dis[i][turn(j)]){
								g[k][j] = max(g[k][j],f[i][j]+a[t+1]);
							}
						}
					}
					if(j<=n){
						g[i][n+j] = max(g[i][n+j],f[i][j]+a[t+1]);
						for (auto k : v[j]){
							if(dis[k][turn(i)]>dis[j][turn(i)]){
								g[i][k] = max(g[i][k],f[i][j]+a[t+1]);
							}
						}
					}
					ans = max(ans,f[i][j]);
				}
			}
			for (int i=1;i<=2*n;i++){
				for (int j=1;j<=2*n;j++){
					f[i][j] = g[i][j];
				}
			}
		}
		cout << ans << "\n";
	}
	return 0;
}
```
