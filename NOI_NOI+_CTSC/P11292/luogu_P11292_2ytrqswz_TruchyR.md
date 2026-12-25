这个复杂度怎么能开一秒的。

## 问题转化

在去年这道题被放在校内模拟赛的时候我是不知道这个 trick 的。

数量的平方和可以变成**同时选两个链，链外的点随便染，链内的染成一个颜色**的方案数。

问题在于不知道链外点的数量，因为选的链可能有交且交集大小未知。

## 状态设计

下文的 $l$ 指的是要求链长的**边数**而不是点数。

有向无环图所以可以求拓扑序。考虑从拓扑序从后往前做。

$f_{i,x,y,k}$ 表示两条链的起点是 $i$，链的**边数**分别是 $x$ 和 $y$，钦定两条链重合了 $k$ 个点的方案数。

我们先进行一些预处理：
- $a_{i,k}$ 表示从 $i$ 出发沿**原图**走 $k$ 条边的方案数。
- $c_{i,k}$ 表示从 $i$ 出发沿**反图**走 $k$ 条边的方案数。
- $b_{i,j,k}$ 表示从 $i$ 出发沿**原图**走 $k$ 条边到达 $j$ 的方案数。

在拓扑上做是容易的，瓶颈是计算 $b$，复杂度 $O(nmk)=O(n^3l)$。

暴力转移是容易的：

- $k=1$，只钦定了这个交点，后面随便走，$f_{i,x,y,1}=a_{i,x}\times a_{i,y}$。
- $k>1$，考虑下一个交点是 $j$，从 $j$ 开始两条链边数分别是 $x'$ 和 $y'$。
  - 那么 $i$ 到 $j$ 中间就可以随便走，$f_{i,x,y,k}\leftarrow f_{j,x',y',k-1}\times b_{i,j,x-x'}\times b_{i,j,y-y'}$。

最后设 $res_{k}$ 为**钦定**交 $k$ 个点的方案数。

- $k=0$，随便选两条链即可，即 $res_0=\left(\sum\limits_{i=1}^{n} a_{i,l}\right)^2$。
- $k>0$，枚举最后一个相交的点为 $i$，从 $j$ 开始两条链边数分别是 $x$ 和 $y$。
  - 那么 $i$ 前两条链还有 $l-x$ 和 $l-y$ 条边，$res_k\leftarrow f_{i,x,y,k}\times c_{i,l-x}\times c_{i,l-y}$。

简单容斥一下就可以得到**恰好**交 $k$ 个点的方案数，依然记为 $res_k$。

那么交了 $k$ 个点链外就剩 $n-(2l+1-k)$ 个点，再加上链自己算一个点。

愉快地 $ans\leftarrow res_k\times k^{2n-2l}$ 就好啦。

::::info[部分实现]
```cpp
for(int I=1;I<=n;I++){
	int i=b[I];// i
	for(int x=0;x<=l;x++){for(int y=0;y<=l;y++){// k=1
		f[i][x][y][1]=ga[i][x]*ga[i][y]%mod;}}
	for(int J=1;J<I;J++){// k>1
		int j=b[J];// j
		for(int xj=0;xj<l;xj++) for(int yj=0;yj<l;yj++) //x y
		for(int xi=xj+1;xi<=l;xi++) for(int yi=yj+1;yi<=l;yi++) //x' y'
		for(int k=2;k<=l+1;k++){ // k
			int w=f[j][xj][yj][k-1];if(!w) continue;
			f[i][xi][yi][k]=(f[i][xi][yi][k]+w*(gb[i][j][xi-xj]*gb[i][j][yi-yj]%mod))%mod; 
		}
	}
	for(int k=1;k<=l+1;k++) for(int x=0;x<=l;x++) for(int y=0;y<=l;y++) // k>0 
		res[k]=(res[k]+f[i][x][y][k]*(gc[i][l-x]*gc[i][l-y]%mod))%mod;
}
for(int i=1;i<=n;i++) for(int j=1;j<=n;j++){// k=0
	res[0]=(res[0]+ga[i][l]*ga[j][l])%mod;}
int ans=0;
for(int i=l+1;i>=0;i--){
	int cnt=res[i];
	for(int j=i+1,o=-1;j<=l+1;j++,o=-o)
		cnt=(cnt+mod+o*(res[j]*C[j][i]%mod))%mod;
	int cal=n-((l+1)*2-i)+1;
	if(cal>=0) ans=(ans+qp[cal]*cnt)%mod; 
}
```
::::

一算转移的复杂度，$O(n^2l^5)$，优化空间很大，但也有 $68$ 分了。

## 如何优化

容斥先放着，我们光枚举 $x,y,x',y'$ 就要耗费 $O(l^4)$，这太浪费了，考虑优化。

下称 $f_{j,x',y',k-1}\rightarrow A_{x',y'}$，$f_{i,x,y,k}\rightarrow B_{x,y}$，$b_{i,j,k}\rightarrow w_k$。

发现转移系数比较特别，$x-x'$ 和 $y-y'$ 是独立的。

那么固定 $y$，对于每个 $y'$ 在这一维上的转移系数都是 $w_{y-y'}$。

这时就可以处理出 $p_{x'}=\sum\limits_{y'=0}^{y-1} A_{x',y'}\times w_{y-y'}$。

最后再枚举 $x$，我们就有 $B_{x,y}=\sum\limits_{x'=0}^{x-1} p_{x'}\times w_{x-x'}$。

这样我们成功从复杂度上扣掉了一个 $l$，可喜可贺！

::::info[部分实现]
```cpp
for(int k=2;k<=l+1;k++){
	for(int xj=1;xj<=l;xj++){// y=xj
		for(int xi=1;xi<=l;xi++){// x=xi
			c[xi-1]=0;//p
			for(int yj=0;yj<xj;yj++)// x'=x-1 y'=yj
				c[xi-1]=(c[xi-1]+f[j][xi-1][yj][k-1]*gb[i][j][xj-yj])%mod;
			for(int yi=0;yi<xi;yi++)// x'=yi y'=[0,y)
				f[i][xi][xj][k]=(f[i][xi][xj][k]+c[yi]*gb[i][j][xi-yi])%mod;
		}
	}
}
```
::::

现在转移的复杂度是 $O(n^2l^4)$，可以拿下 $76$ 分。

那现在我们只能对容斥那一维下手了，交点数量不能记到状态里。

初始没有交点，有 $n-2l-1$ 个点可以随便染，这个方案数记为 $s$。

每多一个交点，我们就多一个点可以随便染。

假设有一个方案**恰好**有 $p$ 个交点，那这个方案对答案的贡献就是 $s\times k^p$。

转移的时候可能只**钦定**了 $0\leq p'\leq p$ 个点，那么钦定的方案数就是 $C_{p}^{p'}$。

考虑拆掉 $k^p$，有 $k^p=(1+(k-1))^p=\sum\limits_{i=0}^{p} C_p^i\times (k-1)^i$。

前面组合数的形式和钦定方案一样，所以把一个钦定 $p'$ 个点的方案数对答案的贡献记为 $s\times (k-1)^{p'}$ 总贡献就是对的。

所以转移的时候带个系数 $k-1$ 就是对的，记交点数的那一维就可以扔了。

复杂度又扣掉一个 $l$，现在总复杂度是 $O(n^3l+n^2l^3)$，足以通过。

实现的时候有些细节，以及需要卡常。

::::info[完整代码]
```cpp
#include<bits/stdc++.h>
#define MX 305
#define MK 25
#define LL long long
#define INF 8000000000000000000ll
#define md(x) ((x)>INF)?((x)%mod):(x)
#define GP pair<int,int>
#define MP make_pair
using namespace std;
const int mod=998244353;int read();
int n,p,np,l,m,b[MX],d[MX];LL f[MX][MK][MK],c[MX];
LL ga[MX][MK],gb[MX][MX][MK],gc[MX][MK];
vector<GP> v[MX];vector<int> g[MX];queue<int> q;
LL qpow(LL x,int y){
	LL z=1;while(y){
		if(y&1) z=z*x%mod;
		x=x*x%mod;y>>=1;
	}return z;
}
signed main(){
	//这里输入的颜色数k记为p 
	read();n=read();p=read();l=read()-1;m=read();
	if(l>n-1){printf("0\n");return 0;}
	for(int i=1;i<=m;i++){
		int x=read();int y=read();int z=read();
		v[x].emplace_back(MP(y,z));
		g[y].emplace_back(x);d[x]++;
	} m=0;np=qpow(p,mod-2);
	for(int i=1;i<=n;i++)
		if(!d[i]) q.push(i);
	while(q.size()){//计算反图的拓扑序 
		int t=q.front();q.pop();
		ga[t][0]=1;b[++m]=t;
		for(int j=1;j<=l;j++){//预处理a 
			for(auto I:v[t]){
				int i=I.first,w=I.second;
				ga[t][j]=(ga[t][j]+ga[i][j-1]*w)%mod;
			}
		}
		for(auto i:g[t]){
			if(!(--d[i])) q.push(i);}
	}
	for(int I=1;I<=n;I++){//预处理b 
		int t=b[I];gb[t][t][0]=1;
		for(auto J:v[t]){
			int i=J.first,w=J.second;
			for(int K=1,k=b[1];K<I;k=b[++K]){for(int j=1;j<=l;j++){
				gb[t][k][j]=md(gb[t][k][j]+gb[i][k][j-1]*w);}}
		}
		for(int K=1,k=b[1];K<I;k=b[++K]){for(int j=1;j<=l;j++){
			gb[t][k][j]%=mod;}}
	}
	for(int I=n;I>=1;I--){//预处理c 
		int i=b[I];gc[i][0]=1;
		for(auto J:v[i]){
			int j=J.first,w=J.second;
			for(int k=1;k<=l;k++){
				gc[j][k]=(gc[j][k]+gc[i][k-1]*w)%mod;
			}
		}
	}
	LL res=0;
	for(int i=1;i<=n;i++) for(int j=1;j<=n;j++){//k=0
		res=(res+ga[i][l]*ga[j][l])%mod;}
	for(int I=1;I<=n;I++){
		int i=b[I];
		for(int x=0;x<=l;x++){for(int y=0;y<=l;y++){//k=1
			f[i][x][y]=ga[i][x]*ga[i][y]%mod;}}
		for(int J=1;J<I;J++){
			int j=b[J];
			for(int xj=1;xj<=l;xj++){// y=xj
				for(int xi=1;xi<=l;xi++){// x=xi
					c[xi-1]=0;//p
					for(int yj=0;yj<xj;yj++)// x'=x-1 y'=yj
						c[xi-1]=(c[xi-1]+f[j][xi-1][yj]*gb[i][j][xj-yj])%mod;
					for(int yi=0;yi<xi;yi++)// x'=yi y'=[0,y)
						f[i][xi][xj]=(f[i][xi][xj]+c[yi]*gb[i][j][xi-yi])%mod;
				}
			}
		}
		for(int x=0;x<=l;x++) for(int y=0;y<=l;y++){
			f[i][x][y]=f[i][x][y]*(p-1)%mod;//系数可以放在一起乘 
			res=(res+f[i][x][y]*(gc[i][l-x]*gc[i][l-y]%mod))%mod;//计入答案 
		}
	}
	int qp=n-(l*2+1);//没有交点的系数，可以提出来最后乘 
	if(qp>0) while(qp){qp--,res=res*p%mod;}
	if(qp<0) while(qp){qp++,res=res*np%mod;}
	printf("%lld\n",res);
	return 0;
}
int read(){
	int Ca=0;char Cr=' ';int Cf=1;
	while(Cr<'0' || Cr>'9'){Cr=getchar();if(Cr=='-'){Cf=-1;}}
	while(Cr>='0' && Cr<='9'){Ca=Ca*10+Cr-48;Cr=getchar();}
	return Ca*Cf;
}
```
::::
