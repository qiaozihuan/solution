~~模拟赛的 T2 赛时写出来了，然后睡着了，距离正解仅差两行~~

虽然是一道 XCPC 的题目，但是我们还是从一些暴力开始讲起

:::success[如果 $n$ 很小]
我们可以发现这是一个图论建模问题，我们将 $A$ 比 $B$ 强可以转化为 $A$ 连出一条指向 $B$ 的有向边。那我们就将找到一个最短的序列转化为找到最短路，那么不可达是答案为 $-1$ 的充要条件。

我们使用建边最坏是有 $O(n^2)$ 量级的边数的稠密图。我们提前预处理最短路，使用 Floyd 即可做到 $O(n^3)$ 的复杂度，对于每次询问是 $O(1)$ 的。

:::

:::success[如果数据保证在有解时则答案很小]

我们先将这个给定的比赛成绩变成一条单向的链，我们以下称数字 $i$ 在第 $j$ 个链的位置为 $id_{i,j}$。

我们可以预处理出一个类似于 dp 的数组，设 $f_{i,j,k}$ 为从第 $i$ 个点出发走了 $j$ 次能到达第 $k$ 个比赛的后多少名。

这个状态的来源是，当你在某个链上时你可以直接以 1 的代价，到达这个链当前位置的所有后缀位置。

注意！！！这里的定义是能到达，并非下一步能到达，这一点在赋初值中体现：

我们发现答案是一定大于零的，因为题目中保证了对于每次询问 $x \neq y$ 因此我们令 $\forall_{i,k} f_{i,1,k}=id_{i,k}$。

但是如果读者仔细思考后会发现我们这个初值设的不一定对，因为有可能出现以下情况
```
4 2
4 1 2 3
4 3 2 1
```
你发现其实对于 $1$ 而言，$f_{1,1,2}$ 应当是 $2$ 但是我们赋值为 $4$ 这显然是比较劣的。但是其不会造成影响。

这个也是最核心的一个想法，建议先自行思考。

我们稍后再讲。

那么我们每次便可以进行转移。

因为我们在某个大小的操作后，能到达的某条链上的位置一定是一个后缀，我们每次转移一定是能往前走就一定往前走，但是转移的时候不一样。

我们可以枚举在第 $i$ 条链上转移到第 $j$ 条上。出发点是 $s$，此时的代价是 $k$ 我们显然有转移式：

$f_{x,k,j}=\min_{f_{x,k-1,i}\le y\le n} f_{a_{i,y},1,j}$

这里注意我们在转移时将路径拆分成了两部分一个是长度为 $k-1$，一个长度为 $1$。因此需要注意的是枚举的左下标应该是走了这条 $k-1$ 长的路径后所能到达的最小下标。


:::info[为什么错误的初值不会有影响]

观察后发现这种情况下，$1$ 能在 $1$ 次操作到达的第 $2$ 条链上的点我们在第 $1$ 条上已经可以到达。

我们最后不关心对于每一个链上的答案，我们只要知道有没有存在一个链，我们可以从 $x$ 到达这条链上 $y$ 前面以及他本身的位置。

而由于正确的位置的后缀我们在另外一条链上已经能跳到，因此边不受影响。

而在转移上我们在取最小值时是用具体数字作为下标，因此如果赋值出错的地方所带来的转移一定能在另外一条正确的链上转移。

:::

:::success[一个对于第二种情况的优化]
我们发现枚举进行转移是 $O(Vn^2m^2)$ 的复杂度，其中 $V$ 是合法答案的值域。

我们不难发现上述转移中枚举的链上的位置是后缀，因此可以利用后缀和状物优化成 $O(Vnm^2)$。

:::
:::success[正解]
其实我们对第二种情况进行了一定优化后，对于经验丰富的读者已经会了这道题。

我们发现每次转移中对于已经转移好的 $f$ 数组只用到了当前代价减一的情况和代价为一的情况，这显然是非常浪费的。

我们发现这个答案是可合并的，所以直接倍增就可以。

时间复杂度 $O(n\log n m^2)$，空间也是 $O(n\log n m^2)$ 的，也可以优化，但是已经足以通过此题了。

最后就是无解是的情况，因为我们至多进行 $n$ 次操作，所以只需要随便找一个大于 $n$ 的答案判断是否可达就行。
:::

:::success[AC Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
const int M=6;
const int L=19;
const int INF=0x3f3f3f3f;
int a[M][N];
int f[N][L][M];
int suf[L][M][N][M];
int lg[N];
int n,m,q;
int id[N][M];
void init(int x){
	for(int i=1;i<=m;i++){
		for(int j=n;j>=1;j--){
			for(int k=1;k<=m;k++){
				suf[x][i][j][k]=min(suf[x][i][j+1][k],f[a[i][j]][x][k]);
			}
		}
	}
}
void ST(){
	for(int i=1;i<=lg[n]+2;i++){
		for(int j=1;j<=n;j++){
			for(int y=1;y<=m;y++){
				f[j][i][y]=f[j][i-1][y];
			}
			for(int x=1;x<=m;x++){
				for(int y=1;y<=m;y++){
					f[j][i][y]=min(f[j][i][y],suf[i-1][x][f[j][i-1][x]+1][y]);
				}
			}
		}
		init(i);
	}
}
int query(int k,int j,int i,int l){
	return suf[i][k][l][j];
}
int solve(int x,int y){
	bool flag=1;
	for(int i=1;i<=m;i++){
		if(f[x][lg[n]+2][i]<=id[y][i]){
			flag=0;
		}
	}
	if(flag){
		return -1;
	}
	int minn[M],num[M];
	for(int i=1;i<=m;i++){
		minn[i]=id[x][i];
	} 
	int ans=1;
	for(int i=lg[n]+1;i>=0;i--){
		int flag=1;
		for(int j=1;j<=m;j++){
			for(int k=1;k<=m;k++){
				if(query(k,j,i,minn[k])<=id[y][j]){
					flag=0;
				}
			}
		}
		if(flag){
			for(int j=1;j<=m;j++){
				num[j]=minn[j];
			}
			ans+=1<<i;
			for(int j=1;j<=m;j++){
				for(int k=1;k<=m;k++){
					minn[j]=min(minn[j],query(k,j,i,num[k]));
				}
			}
		}
	}
	for(int i=1;i<=m;i++){
		if(minn[i]<=id[y][i]){
			return ans;
		}
	}
	return ans+1;
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	for(int i=2;i<N;i++){
		lg[i]=lg[i/2]+1;
	}
	memset(f,0x3f,sizeof(f));
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		for(int j=1;j<=n;j++){
			cin>>a[i][j];
			f[a[i][j]][0][i]=j;
			id[a[i][j]][i]=j;
		}
	}
	memset(suf,0x3f,sizeof(suf));
	init(0);
	ST();
	cin>>q;
	while(q--){
		int x,y;
		cin>>x>>y;
		cout<<solve(x,y)<<'\n';
	}
	return 0;
}
```
