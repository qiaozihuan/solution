考虑倍增，设计 $f_{i,j,l,k}$ 表示从 $i$ 比赛中排名第 $k$ 的开始，吊打序列长度为 $2^l$，最多吊打到 $j$ 比赛中的第几名。

转移：$f_{i,p,k,l}=\min(f_{j,p,k-1,f_{i,j,k-1,l}})$。

查询的时候判一下 $1$，否则正常倍增判断即可。（$ans$ 至多为 $n$）

总复杂度 $O(nm^3\log n+qm^2\log n)$。

```cpp
#include<bits/stdc++.h>
#define mid ((l+r)>>1)
using namespace std;
int a[6][100005],b[100005][6];
int f[6][6][21][100005];
signed main(){
	memset(f,1,sizeof(f));
	int n,m; cin>>n>>m;
	for(int i=1;i<=m;i++) for(int j=1;j<=n;j++) cin>>a[i][j],b[a[i][j]][i]=j;
	for(int i=1;i<=m;i++){
		for(int j=1;j<=m;j++){
			int minv=n+1;
			for(int k=n;k>=1;k--){
				int rpos=a[i][k];
				minv=min(minv,b[rpos][j]);
				f[i][j][0][k]=minv;
			}
		}
	}
	for(int k=1;k<=20;k++){
		for(int l=1;l<=n;l++){
			for(int i=1;i<=m;i++){
				for(int j=1;j<=m;j++){
					for(int p=1;p<=m;p++){
						f[i][p][k][l]=min(f[i][p][k][l],f[j][p][k-1][f[i][j][k-1][l]]);
					}
				}
			}
		}
	}
	int q; cin>>q;
	while(q--){
		int x,y; cin>>x>>y;
		int ok=0;
		int p[m+1]; for(int i=1;i<=m;i++) p[i]=b[x][i],ok|=(b[x][i]<=b[y][i]);
		if(ok){
			cout<<1<<"\n";
			continue;
		}
		int num=0;
		for(int j=20;j>=0;j--){
			int np[m+1]; for(int i=1;i<=m;i++) np[i]=1e9;
			for(int i=1;i<=m;i++){
				for(int k=1;k<=m;k++){
					np[k]=min(np[k],f[i][k][j][p[i]]);
				}
			}
			int ok=0;
			for(int i=1;i<=m;i++) ok|=(np[i]<=b[y][i]);
			if(!ok){
				num+=(1<<j);
				for(int i=1;i<=m;i++) p[i]=np[i];
			}
		}
		if(num>1e6) cout<<-1<<"\n";
		else cout<<num+2<<"\n";
	}
	return 0;
}
```
