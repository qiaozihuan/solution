## P9607 [CERC2019] Be Geeks!

写给不喜欢冗长代码的人，由于别的题解代码我认为较难理解，所以有了这篇题解，随手一写就是最优榜第一页。

## 题意

- 设 $ A $ 是一个非空正整数序列，$ A=(a_1, a_2, \dots, a_N) $。
- $ G(i, j)=\gcd (a_i, a_{i+1}, \dots, a_j) $，其中 $1\le i\le j\le N $。
- $ M(i, j)=\max (a_i, a_{i+1}, \dots, a_j)$，其中 $1\le i\le j\le N $。
- $ P(i, j)=G(i, j)\times M(i, j)$，其中 $1\le i\le j\le N $。
- $ F(A)=\sum P(i, j)[1\le i\le j\le N] $。

现在给了你 $ A $（以下称之为 $ a $），求 $ F(A)\bmod 1\,000\,000\,007 $ 的值。

## 分析

区间 $ \max $ 加区间贡献，可以用笛卡尔树求解，但是我更喜欢它的另一个名字——**极值分治**（极值分治的过程本质上就是在建笛卡尔树）。

对于一个区间 $ [l,r] $，找到最大值的位置 $ mid $，计算包含下标 $ mid $ 的区间答案，这样当前计算的所有区间的 $ M(i, j) $ 均等于 $ a_{mid} $，对于 $ \gcd $ 的部分，详见下文。对于剩下的答案（不包含 $ mid $ 的区间），递归分治 $ [l,mid-1] $ 和 $ [mid+1,r] $ 即可。

讲完整体思路，到了具体实现。数据结构采用可以 $ O(1) $ 静态查询的 st 表来处理区间 $ \max $ 和 区间 $ \gcd $，尽量减小常数。重点还是在确定最大值后计算区间答案。有一个简单的性质，区间 $ \gcd $ 的变化次数不会超过 $ \log V $ 次，其中 $ V $ 为元素的值域。简单证明一下，**每次 $ \gcd $ 变化都至少会变为原来的二分之一**，因为最小的质因数是 $ 2 $。利用这个性质和 $ \gcd $ 的单调递减性，在左半区间用二分求出很多个分别连续的最长段 $ [i,j] $ 使得对于在区间中所有的 $ k $，$ \gcd(a_{k},a_{k+1}, \cdots , a_{mid}) \ \  ( k \in [i,j] )$ 均相等，最重要的是这样的最长段一定不超过 $ \log V $ 个；同样地，在右半区间也干一次这种操作。最后用  $ O( \log^2 V ) $ 的时间暴力计算左半区间的小段和右半区间小段互相造成的贡献。枚举小段，在左边枚举到的小段中取区间左边界 $ i $，右小段取右边界 $ j $，这样不仅 $ M(i, j) $ 是**唯一且确定**的了，$ G(i,j) $ 也是**确定**的了，我们能**快速计算**出答案。详见代码，有点难解释清楚，当然如果能自己想到如何计算就更好了。总的平均时间复杂度大概在 $ O(n \cdot \log n \cdot \log V) $，最坏也只能被卡到 $ O(n \cdot \log^2 V) $，随便过二十万的数据范围。

## 代码

没有刻意压行，总计行数不算注释 34 行，应该是题解里短的。

```cpp
#include <iostream>
#include <map>
using namespace std;

const int N=2e5+5,mod=1e9+7; map<int,int>m1,m2;
int n,a[N],lg[N],st[N][20],g[N][20],ans;
int _gcd(int x,int y){ return y?_gcd(y,x%y):x; }
int _get(int x,int y){ return a[x]<a[y]?y:x; }
int rmq(int l,int r){ int k=lg[r-l+1]; return _get(st[l][k],st[r-(1<<k)+1][k]); }
int gcd(int l,int r){ int k=lg[r-l+1]; return _gcd(g[l][k],g[r-(1<<k)+1][k]); }
int get(int typ,int p,int l,int r,int x){ int mid;
	if(!typ) while(l<r) mid=l+r>>1,gcd(mid,p)==x?r=mid:l=mid+1;
	else while(l<r) mid=l+r+1>>1,gcd(p,mid)==x?l=mid:r=mid-1;
	return typ?l:r;
}
void solve(int l,int r){
	if(l>r) return ; if(l==r) return ans=(ans+1ll*a[l]*a[l]%mod)%mod,void();
	int mid=rmq(l,r); solve(l,mid-1),solve(mid+1,r);
	for(int i=mid,j;i>=l;i=j-1) j=get(0,mid,l,i,gcd(i,mid)),m1[gcd(i,mid)]=i-j+1;
	for(int i=mid,j;i<=r;i=j+1) j=get(1,mid,i,r,gcd(mid,i)),m2[gcd(mid,i)]=j-i+1;
  //    维护每个小段的gcd值和段长（即可作为边界的点的数量）
	for(auto x:m1) for(auto y:m2) ans=(ans+1ll*a[mid]*_gcd(x.first,y.first)%mod*x.second%mod*y.second%mod)%mod;
  //    计算答案，乘法原理。first为gcd值，second为段长，或者说取值数量。
  //    a[mid]即M(i,j),区间最大值。gcd(x.first,y.first)就是两半区间边界“并”起来之后的总gcd
	m1.clear(),m2.clear();
}
int main(){
	scanf("%d",&n),lg[0]=-1;
	for(int i=1;i<=n;i++)
		scanf("%d",a+i),lg[i]=lg[i>>1]+1,
		st[i][0]=i,g[i][0]=a[i];
	for(int j=1;(1<<j)<=n;j++)
		for(int i=1;i+(1<<j)-1<=n;i++)
			st[i][j]=_get(st[i][j-1],st[i+(1<<j-1)][j-1]),
			g[i][j]=_gcd(g[i][j-1],g[i+(1<<j-1)][j-1]);
	return solve(1,n),printf("%lld",ans),0;
}
```
