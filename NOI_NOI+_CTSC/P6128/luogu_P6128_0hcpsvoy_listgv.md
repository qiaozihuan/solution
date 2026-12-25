题意：给一个二维网格，要在上面铺导线，线要平行于网格线，只能在每个格子正中间拐弯，不能交叉。有的格子扣掉不能放导线。最终要形成若干个回路，问方案数。

这种东西直接上插头 dp（好像还不到插头 dp），注意到行数极小而列数巨大，扣掉的格子数量也不多，大部分列都是完整的，所以把完整列的转移矩阵算出来然后大力快速幂就可以了。剩下的不完整列暴力转移即可。

然后这种中间一断一断的矩阵快速幂用向量乘矩阵 trick 优化即可。

:::info[不会 dp 的看这里]
用 $2^{n+1}$ 个状态表示轮廓线上每一个位置是不是伸出来一个没接上的头，如下（线段表示伸出来一个头，方块表示没有）

![](https://cdn.luogu.com.cn/upload/image_hosting/iren5sbr.webp)

现在正在考虑打圈的格子里要填什么，填完之后插头是什么样，这个根据情况大分讨即可。上图对应情况如下：

![](https://cdn.luogu.com.cn/upload/image_hosting/vi2nq7yk.webp)![](https://cdn.luogu.com.cn/upload/image_hosting/ck0imhcp.webp)

如果一行转移完了，就把状态集体挪一个位置，如下：

![](https://cdn.luogu.com.cn/upload/image_hosting/po66pan4.webp)

单行转移复杂度 $O(2^nn)$。
:::

:::info[不会求转移矩阵的看这里]
假设我们要求一个状态到另外一堆状态的方案数，就把这个状态的初始方案数设为 $1$，剩下设为 $0$，然后暴力跑一行 dp 即可。

总复杂度 $O(2^{2n}n)$。
:::

:::info[不会向量乘矩阵 trick 的看这里]
由于我们的 dp 数组是一维的，可以看作一个向量，记作 $B$，转移矩阵是 $A$，则我们要得到的是 $B\times A^p$。

我们考虑把转移矩阵 $A$ 的各个需要用到的幂次都预处理出来，就是 $A^2,A^4,\dots,A^{2^{30}}$，则结果转化为 $B\times(A^{p_1}\times\dots\times A^{p_q})$，拆开就是 $B\times A^{p_1}\times\dots\times A^{p_q}$。由于向量乘矩阵复杂度远低于常规矩乘，单次总复杂度为 $O(2^{2n}\log m)$。

预处理复杂度 $O(2^{3n}\log m)$。
:::

总复杂度 $O(2^{3n}\log m+2^{2n}(n+k\log m)+2^nnk)$。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define usg unsigned
const int mod=1e9+7;
int n,m,t;
pair<int,int>p[105];
bool a[15];
int f[1<<9|5],ff[1<<9|5],gg[1<<9|5],to[35][1<<9|5][1<<9|5];
__int128 h[1<<9|5],mt[1<<9|5][1<<9|5];
void add(int &a,const int &b){(a+=b)>=mod?a-=mod:0;}
void dp(){
	for(usg i=0;i<1<<m+1;++i)ff[i]=i&1?0:f[i>>1];
	for(usg i=0;i<m;++i){
		usg bit=1<<i^1<<i+1,j;
		for(j=0;j<1<<m+1;++j)gg[j]=0;
		if(a[i]){
			usg mask=(1<<m+1)-1^bit;
			j=0;do{
				j=j-1&mask;
				gg[j]=ff[j];
			}while(j);
		}else{
			for(j=0;j<(1<<m+1);++j){
				if((j>>i&1)^(j>>i+1&1))add(gg[j],ff[j]);
				add(gg[j^bit],ff[j]);
			}
		}
		for(j=0;j<(1<<m+1);++j)ff[j]=gg[j];
	}
	for(usg i=0;i<1<<m;++i)f[i]=ff[i];
}
void mul(int x){
	if(x<=0)return;
	for(int i=30;i>=0;--i)if(x>>i&1){
		for(usg j=0;j<1<<m;++j)h[j]=0;
		for(usg j=0;j<1<<m;++j){
			if(!f[j])continue;
			for(usg k=0;k<1<<m;++k)h[k]+=f[j]*to[i][j][k];
		}
		for(usg j=0;j<1<<m;++j)f[j]=h[j]%mod;
	}
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>m>>t;
	swap(n,m);
	for(usg i=0;i<1<<m;++i){
		for(usg j=0;j<1<<m;++j)f[j]=0;
		f[i]=1;
		dp();
		for(int j=0;j<1<<m;++j)to[0][i][j]=f[j];
	}
	for(usg o=0;o<30;){
		for(usg i=0;i<1<<m;++i)for(usg j=0;j<1<<m;++j)mt[i][j]=0;
		for(usg i=0;i<1<<m;++i)for(usg j=0;j<1<<m;++j){
			if(!to[o][i][j])continue;
			for(usg k=0;k<1<<m;++k)mt[i][k]+=to[o][i][j]*to[o][j][k];
		}++o;
		for(usg i=0;i<1<<m;++i)for(usg j=0;j<1<<m;++j)to[o][i][j]=mt[i][j]%mod;
	}
	for(int i=1;i<=t;++i)cin>>p[i].second>>p[i].first;
	sort(p+1,p+1+t);
	for(usg i=0;i<(1<<m);++i)f[i]=0;
	f[0]=1;
	for(int i=1;i<=t;++i){
		if(p[i].first!=p[i-1].first){
			mul(p[i].first-p[i-1].first-1);
			for(int j=0;j<m;++j)a[j]=0;
			int j=i;
			while(p[j].first==p[i].first)a[p[j++].second-1]=1;
			dp();
		}
	}
	mul(n-p[t].first);
	cout<<f[0];
	return 0;
}
```
:::
