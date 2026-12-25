$n\log^2n$ 人机分治做法。
## 题意
> 给你两个 $n$ 长的序列——$a,h$。  
> 令 $cab=\max(0,\max_{i=l}^r(h_i-a_i))$。  
> 求 $\sum_{l=1}^n\sum_{r=l}^n[\sum_{i=l}^r\max(0,h_i-a_i)-cab\ge k×(cab+\sum_{i=l}^r\max(0,a_i-h_i))]$。

## 转化题意：
- 我们发现 $a_i-h_i$ 长这样的式子都是定值，故令 $s_i=h_i-a_i$。  
那么原题其实相当于把 $s_i<0$ 的值设为 $k×s_i$。  
- 外层与 $0$ 取 $\max$ 时说明 $s_i$ 都是负数（不应该计入答案），然后代数证明一下式子发现确实不会被计入答案，所以这个特判可以直接省掉。
- 令 $qz_j$ 表示 $\sum_{i=1}^j s_i$。
### THE END
$\sum_{l=1}^n\sum_{r=l}^n[qz_r-qz_{l-1}-(k+1)×\max_{i=l}^r s_i\ge 0]$

## 处理
发现后面的 $\max$ 不好处理，灵活的分治直接出现。  
在分治区间 $[L,R]$ 计算 $L\le l\le mid < r \le R$ 的 $[l,r]$ 区间的贡献。

首先枚举 $r$，经典分讨：  
令 $[mid+1,r]$ 中最大值为 $pos$，由于 $r$ 是枚举的，所以 $pos$ 是定值。  
令 $hz_j=\max_{i=j}^{mid}s_i$。  
由于 $hz$ 数组是单调递减的，所以我们可以用一个指针给 $l$ 分成两个区间：
- $hz_l\le pos$ 的合法 $l$ 为 $[j,mid]$。  
- $hz_l> pos$ 的合法 $l$ 为 $[L,j-1]$。

前者 $qz_r-qz_{l-1}-(k+1)pos\ge 0$ 的 $l$ 可贡献答案。  
后者 $qz_r-qz_{l-1}-(k+1)hz_l\ge 0$ 的 $l$ 可贡献答案。

都化一下式子：

$qz_{l-1}\le qz_r-(k+1)pos$  
$qz_{l-1}+(k+1)hz_l\le qz_r$

所以我们可以在 $r$ 处先移动指针，然后统计答案：  
$\sum_{l=j}^{mid}[qz_{l-1}<qz_{r}-(k+1)pos]+\sum_{l=L}^{j-1}[qz_{l-1}+(k+1)hz_l\le qz_r]$

可以用两个值域线段树分别维护 $[j,mid]$ 的 $qz_{l-1}$ 处的 $l$ 的个数和 $[L,j-1]$ 的 $(qz_{l-1}+(k+1)hz_l)$ 处的 $l$ 的个数，查询时直接分别查询 $[-inf,qz_{r}-(k+1)pos]$ 和 $[-inf,qz_{r}]$ 的值。

我们直接在移动指针的时候修改一下线段树就可以了。

# 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int QAQ=2e5+7,inf=1e12;
struct xxx
{
	int sum[QAQ*40],ls[QAQ*40],rs[QAQ*40],cnt,gen;
	#define lp ls[p]
	#define rp rs[p]
	void qing() {cnt=0,gen=0;}
	void up(int p) {sum[p]=sum[lp]+sum[rp];}
	void jia(int &p,int l,int r,int x,int c)
	{
		if(!p) p=++cnt,ls[p]=rs[p]=sum[p]=0;
		if(l==r) return sum[p]+=c,void();
		int mid=(l+r)>>1;
		if(x<=mid) jia(lp,l,mid,x,c);
		else jia(rp,mid+1,r,x,c);
		up(p);
	}
	int cha(int p,int l,int r,int L,int R)
	{
		if(!p) return 0;
		if(sum[p]==0) return 0;
		if(l>=L&&r<=R) return sum[p];
		int mid=(l+r)>>1,da=0;
		if(L<=mid) da+=cha(lp,l,mid,L,R);
		if(mid+1<=R) da+=cha(rp,mid+1,r,L,R);
		return da;
	}
} t[2];
int n,k,a[QAQ],h[QAQ],s[QAQ],ans,ma[QAQ],qz[QAQ];
void chuli(int l,int r)
{
	if(l==r) return ans+=(s[l]==0),void();
	int mid=(l+r)>>1;
	chuli(l,mid),chuli(mid+1,r);
	
	
	
	ma[mid]=s[mid],ma[mid+1]=s[mid+1];
	for(int i=mid+2;i<=r;i++) ma[i]=max(ma[i-1],s[i]);
	for(int i=mid-1;i>=l;i--) ma[i]=max(ma[i+1],s[i]);
	
	
	
	t[0].qing(),t[1].qing();
	for(int i=l;i<=mid;i++)
		if(ma[i]>=0)
			t[1].jia(t[1].gen,-inf,inf,qz[i-1]+(k+1)*ma[i],1);
	
	
	
	int j=mid+1;
	for(int yb=mid+1;yb<=r;yb++)
	{
		while(j-1>=l&&ma[j-1]<=ma[yb])
		{
			j--,t[0].jia(t[0].gen,-inf,inf,qz[j-1],1);
			if(ma[j]>=0) t[1].jia(t[1].gen,-inf,inf,qz[j-1]+(k+1)*ma[j],-1);
		}
		int ji=ans;
		if(ma[yb]>=0) ans+=t[0].cha(t[0].gen,-inf,inf,-inf,qz[yb]-(k+1)*ma[yb]);
		ans+=t[1].cha(t[1].gen,-inf,inf,-inf,qz[yb]);
	}
}
int read()
{
	int x=0;
	char c=getchar();
	while(c<'0'||c>'9') c=getchar();
	while(c>='0'&&c<='9') x=(x<<3)+(x<<1)+(c^48),c=getchar();
	return x;
}
signed main()
{
	n=read(),k=read();
	for(int i=1;i<=n;i++) h[i]=read();
	for(int i=1;i<=n;i++) a[i]=read();
	for(int i=1;i<=n;i++)
	{
		s[i]=h[i]-a[i];
		if(s[i]<0) s[i]=s[i]*k;
	}
	for(int i=1;i<=n;i++) qz[i]=qz[i-1]+s[i];
	chuli(1,n);
	printf("%lld",ans);
	return 0;
}
```
