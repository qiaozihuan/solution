[题目传送门](https://www.luogu.com.cn/problem/P11970)

赛时被 T1 坑害了，导致 T3 没时间看了，赛后补题发现这是一道很有趣的思维题。

出题人题解已经写得很好了，可惜没有代码，于是本蒟蒻写这篇文章主要讲一讲代码细节，顺便理一理关键思路。

# 分析
首先如果直接按照题意来写，那么需要扫描每一个条边，然后求出对应的 $\sum_{u \neq v} v l_{u, v}$ 和 $\sum_{u \neq v} v r_{u, v}$。也就是要 $O(1)$ 直接算出具体的值，这显得有些无从下手，因为从一个点出发得到的三角形变化万千，一个朴素的想法就是直接遍历所有三角形然后求答案，但这样子就变成 $O(n^2)$ 的了。

思考上述做法为什么慢，因为每个三角形会被许多条边遍历到，但是每次只能算一次贡献，很浪费时间。那么如果可以一次性求出每一个三角形所产生的所有贡献，就只需要 $O(n)$ 的复杂度就可以解决此问题，想到这里其实这个问题就不算很难了。因为一个三角形只有三条边（废话），所以思考每一条边的贡献是不费时间的。

在叙述之前，有必要说明几个笔者自己定义的概念为了方便表达，有些概念的表述可能并不是十分准确，还请读者谅解。首先 对于一条多边形的弦 $AB$ 定义 $\overset{\large{\frown}}{AB}$ 表示从点 $A$ 到点 $B$ 顺时针经过的边所构成的集合，比如说 $\overset{\large{\frown}}{25}=\left\{e_2,e_3,e_4\right\}$，再比如 $\overset{\large{\frown}}{52}=\left\{e_5,e_6,\cdots ,e_n,e_1\right\}$。入边指穿进三角形的那一条边，左出边与题目中的 $\tt L$ 相符，右出边则与 $\tt R$ 相符。

我们考虑一个多边形内部的三角形 $\triangle
XYZ$，并且规定 $\overset{\large{\frown}}{XY}$ 需要包含点 $1$ 和点 $n$，其实就是边 $XY$ 包住的多边形的部分是要跨过 $e_n$ 的。接下来只需要枚举哪一条边是入边，另外两条边谁左谁右就很显然了，这样子穿过这个三角形的方式就唯一确定了（上述描述可能不太好理解，可以参考下图）。

![](https://cdn.luogu.com.cn/upload/image_hosting/nk7xle0o.png)

看着图就好理解点 $X$，$Y$，$Z$ 还有 $1$ 和 $n$ 的关系，中间的点的编号用省略号表示，说简单点就是 $1$ 
到 $n$ 顺时针走一圈依次会经过点 $X$，$Z$，$Y$。

接下来考虑入边：
1. 如果入边为 $XY$，那么左出边为 $XZ$，右出边为 $YZ$，$\overset{\large{\frown}}{XZ}$ 会对 $\overset{\large{\frown}}{XY}$ 的 $\tt L$ 贡献增加 $\sum_{i=X}^{Z-1} i$，而 $\overset{\large{\frown}}{YZ}$ 会对 $\overset{\large{\frown}}{XY}$ 的 $\tt R$ 贡献增加 $\sum_{i=Z}^{Y-1} i$，这样我们就会发现由于点是顺时针编号的所以说受影响的区间是连续的，就是区间（这里的编号指的是边的下标）$[Y,n]$ 和区间 $[1,X-1]$，而且有贡献作用的区间也是连续的，$\sum_{i=X}^{Z-1} i$ 和 $\sum_{i=Z}^{Y-1} i$ 就可以等差数列直接算出来，然后修改就直接差分一下就可以了。
2. 如果入边为 $XZ$，那么左出边为 $YZ$，右出边为 $XY$，$\tt L$ 贡献值为 $\overset{\large{\frown}}{YZ}$ 产生的 $\sum_{i=Z}^{Y-1} i$，$\tt R$ 贡献值为 $\overset{\large{\frown}}{XY}$ 产生的 $\sum_{i=Y}^{n} i+\sum_{i=1}^{x-1} i$。需要修改的区间为 $[X,Z-1]$。
3. 如果入边为 $YZ$，那么左出边为 $XY$，右出边为 $XZ$，$\tt L$ 贡献值为 $\overset{\large{\frown}}{XY}$ 产生的 $\sum_{i=Y}^{n} i+\sum_{i=1}^{x-1} i$，$\tt R$ 贡献值为 $\overset{\large{\frown}}{XZ}$ 产生的 $\sum_{i=X}^{Z-1} i$。需要修改的区间为 $[Z,Y-1]$。

现在只剩下一个问题就是如何不重不漏的遍历所有的三角形，此处参考[出题人题解](https://www.luogu.com.cn/article/ujt0mwlh)，简单地说就是从三角形 $\triangle
1nZ$ 出发递归所有三角形，上面这篇题解已经讲的很详细了，此处不再多赘述。至于什么时候取次大值，什么时候取次小值我们可以在递归时候传一个参数表示，具体实现可以参考下面的代码。

# 代码实现
```cpp
#include<bits/stdc++.h>
#define dc(x,y) (ll)(x+y)*(y-x+1)/2
using namespace std;
typedef long long ll;
const int N=1e6+10;
int n,u,v,maxx[N][2],minn[N][2];
//maxx0表示最大值，maxx1表示次大值，minn0表示最小值，minn1表示次小值
//蒟蒻没有想到什么直接求解次大值的方法，就把最大值也求出来了
ll ansl[N],ansr[N];//分别表示L的贡献和R的贡献的差分数组

void solve(int x,int y,int op)
//x，y和后面的z同上述分析，op就是参数，op为0表示取次小值，否则为次大值
{
	if(y-x<=1) return;//只有一条边不构成三角形
	int z=op?maxx[x][1]:minn[y][1];
	ll a1=dc(x,z-1),a2=dc(z,y-1),a3=dc(y,n)+dc(1,x-1);//a1,a2,a3分别为XZ，YZ和XY的贡献
	ansl[1]+=a1,ansl[x]-=a1,ansl[y]+=a1;
	ansr[1]+=a2,ansr[x]-=a2,ansr[y]+=a2;
	ansl[x]+=a2,ansl[z]-=a2;
	ansr[x]+=a3,ansr[z]-=a3;
	ansl[z]+=a3,ansl[y]-=a3;
	ansr[z]+=a1,ansr[y]-=a1;
	solve(x,z,0);solve(z,y,1);
//注意xz和zy顺序不能换保证了每次solve的x<y，区间修改才是正确的
}

int main()
{
	scanf("%d",&n);
	for(int i=1;i<=n;i++)
	{
		maxx[i][0]=max(i%n+1,(i-1+n)%n?(i-1+n)%n:n),maxx[i][1]=min(i%n+1,(i-1+n)%n?(i-1+n)%n:n);
		minn[i][0]=maxx[i][1],minn[i][1]=maxx[i][0];
	}//在图中加入u到u%n+1的边，把初始值设置为这个点的前后两个点
	for(int i=1;i<=n-3;i++)
	{
		scanf("%d%d",&u,&v);
		if(v>maxx[u][0]) maxx[u][1]=maxx[u][0],maxx[u][0]=v;//修改最大值
		else if(v>maxx[u][1]) maxx[u][1]=v;//否则修改次大值
		if(u>maxx[v][0]) maxx[v][1]=maxx[v][0],maxx[v][0]=u;
		else if(u>maxx[v][1]) maxx[v][1]=u;
		if(v<minn[u][0]) minn[u][1]=minn[u][0],minn[u][0]=v;
		else if(v<minn[u][1]) minn[u][1]=v;
		if(u<minn[v][0]) minn[v][1]=minn[v][0],minn[v][0]=u;
		else if(u<minn[v][1]) minn[v][1]=u;
	}
	solve(1,n,0);
	for(int i=1;i<=n;i++) ansl[i]+=ansl[i-1],ansr[i]+=ansr[i-1];
	for(int i=1;i<=n;i++) printf("%lld %lld\n",ansl[i],ansr[i]);
	return 0;
}
```
