考虑三视图相同：

上：每个有箱子的位置至少有一个。

其他两个面：最大值和原来相同。

一个缩减的方式是把所有原来有箱子的地方全部变成一个箱子，每行和每列保证有一竖列箱子高为原来这一行（列）的最大值。

然后发现有的地方 $(i,j)$ 可以同时作为 $i$ 行和 $j$ 列的最大值，即 $i$ 行和 $j$ 列的最大值相同。

那么可以在这种点 $i$ 向 $j$ 连边，会构成一个二分图。如果当前的 $i$ 可以匹配，那么它就可以同时占 $i$ 行和 $j$ 列的最大值（再减少最大值的箱子数减一）。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,a[255][255],ga[255][255],vis[255],mat[255],mc[255],mr[255];
bool sp(int x){
    for(int i=1;i<=m;i++){
        if(ga[x][i]&&!vis[i]){
            vis[i]=1;
            if(!mat[i]||sp(mat[i])){
                mat[i]=x;
                return 1;
            }
        }
    }
    return 0;
}
signed main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) cin>>a[i][j];
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++) mc[i]=max(mc[i],a[i][j]);
	}
	for(int j=1;j<=m;j++){
		for(int i=1;i<=n;i++) mr[j]=max(mr[j],a[i][j]);
	}
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++){
		if(a[i][j]&&mc[i]==mr[j]){
			ga[i][j]=1;
		}
	}
	int lft=0;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++) lft+=(a[i][j]>0);
	}
	for(int i=1;i<=n;i++) if(mc[i]) lft+=mc[i]-1;
	for(int i=1;i<=m;i++) if(mr[i]) lft+=mr[i]-1;
	for(int i=1;i<=n;i++){
		if(!mc[i]) continue;
		for(int j=1;j<=m;j++) vis[j]=0;
		if(sp(i)) lft-=mc[i]-1;
	}
	int sum=0;
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) sum+=a[i][j];
	cout<<sum-lft;
}
```
