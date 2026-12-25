upd on 2026.11.18：笑点解析：转移方程的 max 写成 min 了，我错了。

::::info[闲话]
很抱歉我听不来这首歌。感觉除了动漫主题曲以及可爱日语歌之外没有我能听的歌了。
::::


---
首先我们需要转化一下题意。

可以把小车变得更形象一点：

![](https://cdn.luogu.com.cn/upload/image_hosting/2f4iyzxv.png)

要把这些块塞在一个宽度为 $2$ 的道路中并且最小化道路长度。

先考虑同一个车道上的块，不妨是右车道。左转块称为 $A$，右转块称为 $B$。

可以得出几个结论：

1. $A$ 与 $A$ 结合不影响左右边界形状，且代价最低，这样结合一定不劣。
2. 我们发现对于 $A$ 的其中一个缺口，只能由 $B$ 来填，而无法用左车道的块来填。而如果填上一个 $B$，$B$ 没有对道路长度产生贡献，所以这样填一定是不劣的。

对于一个车道的摆放方式就是：所有相邻的 $A$ 缩在一起，并与下一个 $B$ 结合。对于剩下的 $B$ 依然保持原样。

那么可以把这些块缩起来提前计算掉一些贡献。

剩下的块就会长这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/enyv3q8t.png)

把右车道的块称作 $RX$ 和 $RY$，左车道的块称作 $LX$ 和 $LY$。

于是变成了配对，$RX$ 可以与 $LY$ 产生一个 $-1$ 的贡献，$RY$ 可以与 $LX$ 或 $LY$ 产生一个 $-1$ 的贡献。

特别的，对于上面的把块缩起来的操作，末尾可能会剩下一个 $A$。发现 $A$ 只能与 $LY$ 产生贡献，与 $RX$ 性质相同，那么我们将它当作 $RX$。

为了方便不妨将这些块转化成 $01$。

$RX$ 为 $1$，$RY$ 为 $0$，$LX$ 为 $0$，$LY$ 为 $1$。右车道的块的序列为 $a$，左车道的块的序列为 $b$。

这样就有了一个 $O(nm)$ 的类似于 LCS 的动态规划：

$$
f_{i,j} = \begin{cases}
  f_{i-1,j-1}+1 & a_{i} \le b_{j}  \\
  \max(f_{i-1,j},f_{i,j-1}) & a_{i} > b_{j}  \\
\end{cases}
$$

可以进行一个[基于位运算的优化](https://www.cnblogs.com/-Wallace-/p/bit-lcs.html)，优化到 $O(\frac{nm}{\omega})$。

::::success[代码]
```cpp
/*
——我们的时间，就这样开始了。
海风吹拂着面颊……纯白色的羽毛从天空中降下。

我们手牵着手仰望着天空，立下要去恋爱的誓言————
*/
#include<bits/stdc++.h>
using namespace std;
const int N=4e5+5;
typedef unsigned long long ull;
int u;
struct bitset{}p[2],f,g;  //贺了一个bitset
int n,m,ans;
int a[200010],b[200010];
int lena,lenb;
char sa[200010],sb[200010];
signed main(){
	int t;
	cin>>t;
	while(t--){
		ans=0;
		cin>>n>>m;
		p[0].clear(),p[1].clear();
		f.clear(),g.clear();
		u=n/64+1;
		lena=0,lenb=0;
		for(int i=1;i<=n;i++)cin>>sa[i];
		for(int i=1;i<=m;i++)cin>>sb[i];
		for(int i=1;i<=n;i++){
			if(sa[i]=='L')ans++;
			else ans+=2;
		}
		for(int i=1;i<=m;i++){
			if(sb[i]=='R')ans++;
			else ans+=2;
		}
		int x=0;
		for(int i=1;i<=n;i++){
			if(sa[i]=='R'){
				if(x)ans--;
				else x=1;
			}
			else {
				if(x)a[++lena]=1,x=0,ans--;
				else a[++lena]=0;
			}
		}
		if(x==1)x=0,a[++lena]=1;
		for(int i=1;i<=m;i++){
			if(sb[i]=='L'){
				if(x)ans--;
				else x=1;
			}
			else {
				if(x)b[++lenb]=0,x=0,ans--;
				else b[++lenb]=1;
			}
		}
		if(x==1)x=0,b[++lenb]=0;
		for(int i=1;i<=lena;i++){
			if(a[i]==0)p[0].set(i),p[1].set(i);
			else p[1].set(i);
		}
		for(int i=1;i<=lenb;i++){
			(g=f)|=p[b[i]];
			f.shift(),f.set(0);
			((f=g-f)^=g)&=g;
		}
		cout<<ans-f.count()<<'\n';
	}
	return 0;
}
```
::::
