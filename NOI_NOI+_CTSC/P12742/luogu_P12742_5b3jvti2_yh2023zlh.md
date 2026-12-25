思维链清晰但是细节极多的一道题。

### SOLUTION
如果直接求，我们发现一次询问的答案要从原邻接矩阵剔除两行两列然后求 $d$ 次方。时间复杂度显然很劣，不可取。

于是考虑直接预处理原矩阵的 $d$ 次方。令 $z_{i,j,k}$ 为矩阵 $k$ 次方的第 $i$ 行 $j$ 列。

然后分讨，剔除不合法的情况，有以下两种：
![](https://cdn.luogu.com.cn/upload/image_hosting/qbuk7vsv.png)
然后令 $ans_{i,j,k}$ 为只经过 $i,j$ 一次的 $i,j$ 间的长度为 $k$ 的路径数（也就是询问 $(u,v,d)$ 的答案），第一种情况很好表达，数量为：

- $\underset{l}{\sum}{z_{i,i,l}×ans_{i,j,k-l}}$

对于第二种情况，再引入一个数组 $f_{i,j,k}$，表示起点与终点为 $i$ 且只经过两次 $i$，长度为 $k$，经过 $j$ 的路径数量。于是路径数量表达为：

- $\underset{l}{\sum}{z_{i,j,l}×(ans_{j,j,k-l}-f_{j,i,k-l})}$

考虑 $f$ 的转移。

![](https://cdn.luogu.com.cn/upload/image_hosting/u1u5rrol.png)

发现还不够完备，于是再引入一个 $h_{i,j,k}$，表示起点与终点为 $i$ ，长度为 $k$，经过 $j$ 的路径数量（就是去掉了 $f$ 定义中的“只经过两次”）。

路径数量表达为：

- $\underset{l,u}{\sum}ans_{i,j,l}\times h_{j,i,u}\times ans_{j,i,k-l-u}$

我们还需转移 $h$，分别讨论最后一次从 $i$ 出发有没有经过 $j$，得到转移式：

- $\underset{l}{\sum}f_{i,j,l}\times z_{i,i,k-1}+h_{i,j,k-l}\times (ans_{i,i,l}-f_{i,j,l})$

至此转移全部完备。（你很难想象我花了多久）

### DETAILS
注意到，上述式子中有一个需要枚举两个变量转移，是复杂度瓶颈。观察其形式可以发现，对于每个相同的 $k-l$ 做了很多重复计算，于是考虑令 $cnt_{i,j,k}=\underset{u}{\sum}h_{j,i,u}\times ans_{j,i,k-u}$ 并转移它，调用时枚举一个变量 $l$，每次加上 $ans_{i,j,l}\times cnt_{i,j,k-l}$ 即可。

对于 10s 的时限，即使不加这个优化也可通过。
### CODE
时间复杂度 $O(n^2d^2)$，最大点跑了 1.2s。
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=107;
int n,m,mod,u,v,q,d;
ll a[N][N],z[N][N][57],ans[N][N][57];
ll f[N][N][57],h[N][N][57],cnt[N][N][57];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m>>mod;
	for(int i=1;i<=m;i++){
		cin>>u>>v,a[u][v]=1,z[u][v][1]=1;
	}
	for(int x=2;x<=50;x++){
		for(int k=1;k<=n;k++){
			for(int i=1;i<=n;i++){
				if(!a[i][k]) continue;
				for(int j=1;j<=n;j++){
					z[i][j][x]+=z[k][j][x-1],z[i][j][x]%=mod;
				}
			}
		}
	}
	for(int k=1;k<=50;k++){
		for(int i=1;i<=n;i++){
			for(int j=1;j<=n;j++){
				ans[i][j][k]=z[i][j][k];
				for(int l=1;l<k;l++){
					ans[i][j][k]-=z[i][i][k-l]*ans[i][j][l];
					ans[i][j][k]%=mod;
				}
				for(int l=1;l<k&&i!=j;l++){
					ans[i][j][k]-=z[i][j][k-l]*
					(ans[j][j][l]-f[j][i][l])%mod;
				}
				ans[i][j][k]=(ans[i][j][k]%mod+mod)%mod;
				for(int l=1;l<=k;l++){
					if(i==j){
						f[i][j][k]+=ans[i][j][l]*
						(f[i][j][k-l]+(k==l))%mod;
						continue;
					}
					f[i][j][k]+=ans[i][j][l]*cnt[i][j][k-l]%mod;
					f[i][j][k]+=ans[i][j][l]*ans[j][i][k-l]%mod;
				}
				f[i][j][k]=((f[i][j][k]%mod)+mod)%mod;
				for(int l=1;l<k;l++){
					h[i][j][k]+=f[i][j][l]*z[i][i][k-l]%mod;
					h[i][j][k]+=h[i][j][k-l]*
					(ans[i][i][l]-f[i][j][l])%mod;
				}
				h[i][j][k]+=f[i][j][k]+mod,h[i][j][k]%=mod;
				for(int l=1;l<k;l++){
					cnt[i][j][k]+=(z[j][j][l]-h[j][i][l])*
					ans[j][i][k-l]%mod;
				}
				cnt[i][j][k]%=mod;
			}
		}
	}
	cin>>q;
	for(int i=1;i<=q;i++){
		cin>>u>>v>>d;
		cout<<ans[u][v][d]<<'\n';
	}
	return 0;
}
```
