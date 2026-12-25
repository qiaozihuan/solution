## 一
---

记对于点 $(x,y)$，其正上，下，左，右的关键点数为 $dt,dd,dl,dt$。首先明确我们要求的就是

$$ans=\sum_{x=1}^{n} \sum_{y=1}^{m} C_{dx}^k\cdot C_{dy}^k\cdot C_{dt}^k\cdot C_{dd}^k$$
---
正确性显然，其他题解已经足够详细，不再赘述，下面主要讲讲具体做法。

## 二
---
显然，只有与关键点在同行同列的点才会对答案有贡献，那么我们可以离散化，其实我们只需要对第二维离散化即可。

考虑扫描线的离线做法，按照第一维从小到大排序，相同时第二维从小到大排序。这样保证了 $x$ 相同的点在 $y$ 升序的同时编号连续。容易发现我们只要考虑两个相邻的 $x$ 相同的点之间的贡献即可。

直接做可能被斜正方形的构图给卡成 $O(n^2)$，现在考虑优化这个过程。用树状树组可以快速求得。因为这两个相邻点间无其他点，因此 $C_{dt}^k\cdot C_{dd}^k$ 是不变的。树状树组中维护的是前 $i$ 行的前缀贡献。

整理算法流程：找出 $x$ 相同的连续段，用类似双指针的思想维护 $C_{dt}^k\cdot C_{dd}^k$ 的值，再用树状树组求值，相乘。考虑如何加入这一段点的贡献，对于 $x$ 相同的每个点，先删去原来这个点这一行在树状树组的贡献，在计算新贡献，加上。

总时间复杂度 $O(n\log_2n)$。

特别注意取模的问题，我一开始用无符号整形自然溢出，但挂了不少点，后来改成长整型并对 $2147483648$ 才通过。

## 三
---
```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#define ll long long
using namespace std;

ll n,m,mod=2147483648ll;
int w,k,cnt;
ll ans;
int h[100005];
int hh[100005];
ll xx[100005];
ll C[100005][15];
ll tree[100005];
struct node{ll x,y;}a[100005];

inline void in(ll &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

inline bool cmp(node p,node q){return p.x==q.x?p.y<q.y:p.x<q.x;} 

inline void add(int x,ll k){while(x<=cnt) tree[x]=(tree[x]+k)%mod,x+=x&-x;return ;}
inline ll ask(int x){ll s=0;while(x) s=(s+tree[x])%mod,x^=x&-x;return s;}

int main(){
	in(n),in(m);
	scanf("%d",&w);
	for(int i=1;i<=w;i++){
		in(a[i].x),in(a[i].y);
		a[i].x++,a[i].y++;
		xx[i]=a[i].y;
	}
	scanf("%d",&k);
	sort(xx+1,xx+1+w);
	cnt=unique(xx+1,xx+1+w)-xx-1;
	for(int i=1;i<=w;i++) a[i].y=lower_bound(xx+1,xx+1+cnt,a[i].y)-xx,h[a[i].y]++;
	sort(a+1,a+1+w,cmp);
	C[0][0]=C[1][0]=C[1][1]=1;
	for(int i=2;i<=w;i++){
		C[i][0]=1;
		for(int j=1;j<=k;j++) C[i][j]=(C[i-1][j]+C[i-1][j-1])%mod;
	}
	for(int l=1;l<=w;l++){
		int r=l;
		while(a[l].x==a[r].x&&r<=w) r++;
		r--;
		ll s=0;
		for(int i=l+1;i<=r;i++)
			s=(s+(ask(a[i].y-1)-ask(a[i-1].y)+mod)%mod*C[i-l][k]%mod*C[r-i+1][k]%mod)%mod;
		ans+=s;
		for(int i=l;i<=r;i++){
			ll tt=C[hh[a[i].y]][k]*C[h[a[i].y]-hh[a[i].y]][k]%mod;
			add(a[i].y,-tt);
			tt=C[hh[a[i].y]+1][k]*C[h[a[i].y]-hh[a[i].y]-1][k]%mod;
			hh[a[i].y]++;
			add(a[i].y,tt);
		}
		l=r;
	}
	printf("%lld\n",(ans%mod+mod)%mod);
	
	return 0;
}
```
