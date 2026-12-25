先考虑下方的一个 `0` 状物。枚举左右端点 $l,r$，从下往上扫，维护最下方的 $l\sim r$ 均为空的行。如果 $l$ 或 $r$ 列此时被占据，那么将目前维护的这个行去掉。这样，我们就可以算出第 $i$ 行，$l\sim r$ 列往下的最大 `0`。记为 $f_{i,l,r}$。

上面一半可以用类似方式求出。接下来，对于每行，我们要求 $l'\leq l,r\leq r'$ 的最大 $f_{i,l,r}$。可以使用二维前缀和解决。

然而这样空间会爆。考虑先对每行做二维前缀和，这样枚举上面一半的时候就不用再记录了。

需要用 `unsigned short` 存 $f_{i,l,r}$。时空复杂度均为 $O(n^3)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
unsigned short maxd[305][305][305];
int gd[305][305],gu[305][305];
bool ok[305][305][305];
bool vis[305][305][305];
char c[305][305];
signed main(){
	int n; cin>>n;
	for(int i=1;i<=n;i++){
		scanf("%s",c[i]+1);
		for(int j=1;j<=n;j++){
			if(c[i][j]=='.'){
				ok[i][j][j]=1;
				for(int k=j+1;k<=n;k++){
					ok[i][j][k]=ok[i][j][k-1]&(c[i][k]=='.');
				} 
			}
		}
	}
	for(int j=1;j<=n;j++){
		for(int i=1;i<=n;i++) if(c[i][j]=='.') gu[i][j]=gu[i-1][j]+1;
		for(int i=n;i>=1;i--) if(c[i][j]=='.') gd[i][j]=gd[i+1][j]+1;
	}
	for(int j=1;j<=n;j++){
		for(int k=j+2;k<=n;k++){
			int it=n;
			for(int i=n-1;i>=1;i--){
				while(it>i&&(it>=i+min(gd[i][j],gd[i][k])||!ok[it][j][k])) it--;
				if(it>i+1&&ok[i][j][k]) maxd[i][j][k]=(k-j-1)*(it-i-1),vis[i][j][k]=1;
			}
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			for(int k=n;k>=j+1;k--){
				maxd[i][j][k-1]=max(maxd[i][j][k-1],maxd[i][j][k]);
				vis[i][j][k-1]|=vis[i][j][k];
				maxd[i][j+1][k]=max(maxd[i][j+1][k],maxd[i][j][k]);
				vis[i][j+1][k]|=vis[i][j][k];
			}
		}
	}
	int maxv=-1;
	for(int j=1;j<=n;j++){
		for(int k=j+2;k<=n;k++){
			int it=1;
			for(int i=2;i<=n;i++){
				while(it<i&&(it<=i-min(gu[i][j],gu[i][k])||!ok[it][j][k])) it++;
				if(it<i-1&&ok[i][j][k]){
					if(vis[i][j][k]!=0){
						maxv=max(maxv,(int)1*maxd[i][j][k]*(k-j-1)*(i-it-1));
					}
				}
			}
		}
	}
	cout<<maxv;
	return 0;
}
```
