🐖

第一眼看上了神秘不知道什么玩意。

仔细想想其实还好。

因为我们只需要考虑四连通的点，可以状压一下。

但是这样是错的，因为上面和左面的信息对于后续更新毫无作用，反而是当前点左下会影响下方，右上会影响右方，这才是我们实际要维护的。

具体统计有哪些可以统计是繁琐的，不妨令空地为 $0$，这样多于一个点要么全选，要么选三个，两种情况肯定是会更好做的。

难点在于状态定义，想好了状态之后转移就简单了，记得检查转移条件是否成立。

:::info[]

```cpp
#include <bits/stdc++.h>
using namespace std;

int n,m;
int f[1005][1005][18];
int ans=1e9;
int a[1005][1005];

signed main() {
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	memset(f,0x3f,sizeof(f));
	cin>>n>>m;
	for (int i=1;i<=n;i++){
		for (int j=1;j<=m;j++){
			char c;
			cin>>c;
			if (c=='.'){
				continue;
			}
			a[i][j]=(int)(c-'0');
		}
	}
	for (int i=0;i<16;i++){
		f[1][1][i]=0;
	}
	for (int i=1;i<=n;i++){
		for (int j=1;j<=m;j++){
			for (int s=0;s<16;s++){
				if (f[i][j][s]==f[0][0][0]){
					continue;
				}
				for (int t=0;t<16;t++){
					if (j==m){
						break;
					}
					if (!(s&2)){
						continue;
					}
					if (!!(s&1)+!!(t&2)+!!(t&4)<2){
						continue;
					}
					if ((!(s&4)) != (!(t&8))){
						continue;
					}
					int cnt=0;
					if (t&1){
						cnt+=a[i-1][j+2];
					}
					if (t&2){
						cnt+=a[i][j+2];
					}
					if (t&4){
						cnt+=a[i+1][j+1];
					}
					f[i][j+1][t]=min(f[i][j+1][t],f[i][j][s]+cnt);
				}
				for (int t=0;t<16;t++){
					if (i==n){
						break;
					}
					if (!(s&4)){
						continue;
					}
					if (!!(s&8)+!!(t&2)+!!(t&4)<2){
						continue;
					}
					if ((!(s&2))!=(!(t&1))){
						continue;
					}
					int cnt=0;
					if (t&2){
						cnt+=a[i+1][j+1];
					}
					if (t&4){
						cnt+=a[i+2][j];
					}
					if (t&8){
						cnt+=a[i+2][j-1];
					}
					f[i+1][j][t]=min(f[i+1][j][t],f[i][j][s]+cnt);
				}
			}
		}
	}
	for (int i=0;i<16;i++){
		ans=min(ans,f[n][m][i]);
	}
	cout<<ans;
	return 0;
}
```
