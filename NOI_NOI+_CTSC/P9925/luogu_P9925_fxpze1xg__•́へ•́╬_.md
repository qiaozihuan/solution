## 思路

简单问题就是按右端点排序然后贪心选。

对于本题，按简单问题可以做出一组大小为 $ans$ 的解，然后可以得到一组对于本题的大小为 $ans-1$ 的解，就是去掉一条线段并把它作为所有的 $v$。

本题瘤于简单问题，所以不可能会有大小超过 $ans+1$ 的解，现在我们只需考察是否有大小恰为 $ans$ 的解。

把这 $k$ 对排序，使得 $u_i$ 在 $u_{i+1}$ 的左侧。

有以下性质：

- $v_i$ 交且仅交于 $u_i$。证明就是不交就有 $ans+1$ 大小的解了，交于其他 $u$ 就不是合法的解了。
- $v_i$ 严格地在 $u_{i-1}$ 和 $u_{i+1}$ 之间。
- $u_i$ 严格地在 $u_{i-1},v_{i-1}$ 和 $u_{i+1},v_{i+1}$ 之间。

根据第一条性质，做法就是直接贪心地两个两个选。实现时注意后两条，$u_i$ 受到 $i-1$ 的限制比 $v_i$ 多，也更多地限制 $i+1$。

## code

```cpp
#include<stdio.h>
#include<algorithm>
#define N 500009
using namespace std;
inline char nc()
{
	static char buf[99999],*l,*r;
	return l==r&&(r=(l=buf)+fread(buf,1,99999,stdin),l==r)?EOF:*l++;
}
inline void read(int&x)
{
	char c=nc();for(;c<'0'||'9'<c;c=nc());
	for(x=0;'0'<=c&&c<='9';x=(x<<3)+(x<<1)+(c^48),c=nc());
}
int n,ans,bns,u[N],v[N];
struct node
{
	int l,r,i;
	inline bool operator<(const node&kkk)const{return r<kkk.r;}
}a[N];
main()
{
	read(n);for(int i=0;i<n;read(a[i].l),read(a[i].r),a[i].i=i+1,++i);
	sort(a,a+n);
	for(int i=0,lst=-1;i<n;++i)if(lst<=a[i].l)++bns,lst=a[i].r;
	for(int i=0,lstu=-1,lstv=-1,thsu,thsv;i<n;++i,u[ans]&&v[ans]&&
		(lstu=thsu,lstv=thsv,++ans))
		if(!u[ans]&&lstu<=a[i].l&&lstv<=a[i].l)u[ans]=a[i].i,thsu=a[i].r;
		else if(!v[ans]&&lstu<=a[i].l)v[ans]=a[i].i,thsv=a[i].r;
	if(ans==bns)
	{
		printf("%d\n",ans);
		for(int i=0;i<ans;printf("%d %d\n",u[i],v[i]),++i);
		return 0;
	}
	ans=0;
	for(int i=0,lst=-1;i<n;++i)if(lst<=a[i].l)u[ans++]=a[i].i,lst=a[i].r;
	for(int i=0;i<ans;v[i++]=u[ans-1]);
	printf("%d\n",ans-1);
	for(int i=0;i<ans-1;printf("%d %d\n",u[i],v[i]),++i);
}
/*
7
1 4
1 4
5 8
6 10
9 15
10 16
10 17

9
1 11
5 21
20 31
25 41
40 51
45 61
60 71
65 81
80 91
*/
```
