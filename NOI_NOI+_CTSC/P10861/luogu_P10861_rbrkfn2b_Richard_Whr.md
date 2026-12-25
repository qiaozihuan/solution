状态设计很套路，$f_{j,i}$ 表示已经划分了 $j$ 段，到 $i$ 的最小代价。

转移也很简单，枚举最后一段选什么：

$$f_{j,i}=\min\limits_{k=0}^{i-1}f_{j-1,k}+w(k+1,i)$$

$w(l,r)$ 表示区间内子区间异或值为 $d$ 的数量，形式化就是：

$w(l,r)=\sum\limits_{j=l-1}^{r-1}\sum\limits_{i=j+1}^{r}[s_j \oplus s_i=d]$

先不管怎么快速求这个东西，因为能快速求也没用，这个 dp 现在是 $O(n^2m)$ 的。

考虑优化，搜索一下只有决策单调性了。

考虑证明 $w$ 函数满足四边形不等式即相交优于包含： 

$$w(a,c)+w(b,d) \le w(b,c)+w(a,d),\forall a < b < c < d$$

考虑将合法的 $(i,j),s_i \oplus s_j = d$ 点对拍到坐标系上，那么一次查询实际上是查询矩形区域内点对数量，基本等价于面积。

看回到刚刚那个不等式，发现相交的面积比包含的面积少了左下角和右上角两部分，因此一定更优，四边形不等式成立。

这下只要能快速求 $w$ 这个函数，就能通过分治决策单调性，做到 $O(n\log n)$，具体实现不再赘述，如有需要可以看 [CF833B The Bakery](https://www.luogu.com.cn/problem/CF833B)。

上面这个题还可以给你第二个启发是用类似莫队的方法维护函数增量求解。

由于每次移动指针的时候右端点固定，只移动左端点，次数与分治区间长度同阶。

分治到下一层的时候两个端点都会最多移动当前区间长度，也和分治区间长度同阶。

复杂度正确，至于具体怎么做就简单了，开个桶记录每种值出现次数即可。

总复杂度 $O(n \log n \times m)$ 可过。

用 wqs 二分是否 $m$ 可以更大？？感觉有点凸性。


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5+10,V=2e6+10,Inf=1e12;
int f[N],g[N];
int buc[V];
int a[N],s[N];
int n,m,d;
int L=1,R=0;
int res;

inline void add(int i)
{
	res+=buc[s[i]^d];
	buc[s[i]]++;
}

inline void del(int i)
{
	buc[s[i]]--;
	res-=buc[s[i]^d];
}

inline int W(int l,int r)
{
	while(R<r) add(++R);
	while(L>l) add(--L);
	while(R>r) del(R--);
	while(L<l) del(L++);
	return res;
}

inline void solve(int l,int r,int L,int R)
{
	if(l>r || L>R) return;
	int i=l+r>>1,opt=L,minv=Inf;
	for(int j=L;j<=min(i-1,R);j++)
	{
		int v=g[j]+W(j,i);
		if(v<minv) minv=v,opt=j;
	}
	f[i]=minv;
	solve(l,i-1,L,opt),solve(i+1,r,opt,R);
}

signed main()
{
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	
	cin>>n>>m>>d;
	for(int i=1;i<=n;i++) cin>>a[i],s[i]=s[i-1]^a[i];
		
	memset(f,0x3f,sizeof f),f[0]=0;
	
	int res=Inf;
	for(int i=1;i<=m;i++)
	{
		memcpy(g,f,sizeof f),memset(f,0x3f,sizeof f);
		solve(1,n,0,n-1);
		res=min(res,f[n]);
	}
	
	cout<<res<<"\n";
	
	return 0; 
}
```
