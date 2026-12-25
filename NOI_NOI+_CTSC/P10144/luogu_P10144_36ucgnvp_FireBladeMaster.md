无脑做法。考虑相邻三个点 $x,y,z$，为了合法，分类讨论其大小关系将 $2L$ 限制在哪个区间。

![](https://cdn.luogu.com.cn/upload/image_hosting/uzen4tag.png)

限制全都形如 $(-\infty,x)$ 或者 $(x,+\infty)$。

现在你可以随便维护了。

我场上写的是考虑分治，每次统计跨过 $[mid-1,mid+1]$ 的区间的贡献。可以对一侧的限制处理后双指针。

时间复杂度 $O(n\log n)$。且不需要写数据结构，常数非常小。

当然你可以用 rmq+双指针，这样可以做到线性。

```cpp
#include <stdio.h>
#include <string.h>
#include <algorithm>
#include <vector>
#define int long long
inline int read()
{
    int num=0,f=1;char c=getchar();
    while(c<48||c>57){if(c=='-')f=-1;c=getchar();}
    while(c>47&&c<58)num=num*10+(c^48),c=getchar();
    return num*f;
}
int a[1234567],res=0;
const int inf=0x3f3f3f3f3f3f3f3f;
using pi=std::pair<int,int>;
pi get(int x,int y,int z)
{
	if(x==y&&y==z)return {inf,-inf};
	if(x<y&&y<z)return {-inf,inf};
	if(x>y&&y>z)return {-inf,inf};
	if(x<z&&z<y)return {x+y+1,inf};
	if(x>z&&z>y)return {-inf,x+y-1};
	if(y<x&&x<z)return {-inf,y+z-1};
	if(y>x&&x>z)return {y+z+1,inf};
	if(x==y&&x<z)return {-inf,y+z-1};
	if(x==y&&x>z)return {y+z+1,inf};
	if(y==z&&x<y)return {y+x+1,inf};
	if(y==z&&x>y)return {-inf,x+y-1};
	if(x==z&&y<x)return {-inf,x+y-1};
	if(x==z&&y>x)return {z+y+1,inf};
}
pi ins(pi x,pi y)
{
	return {std::max(x.first,y.first),std::min(x.second,y.second)};
}
int len(pi x){return x.second>=x.first;}
void fz(int l,int r)
{
	if(r-l+1==2)res++;
	else if(r-l+1==3)res+=(a[l]==a[l+1]&&a[l+1]==a[r]?2:3);
	else
	{
		int m=l+r>>1;
		fz(l,m);fz(m,r);
		std::vector<pi> x,y;
		x.reserve(r-m);y.reserve(m-l);
		for(int i=m+1;i<=r;i++)x.push_back(get(a[i-2],a[i-1],a[i]));
		for(int i=m-1;i>=l;i--)y.push_back(get(a[i],a[i+1],a[i+2]));
		for(int i=1;i<x.size();i++)x[i]=ins(x[i],x[i-1]);
		for(int i=1;i<y.size();i++)y[i]=ins(y[i],y[i-1]);
		int nw=y.size()-1;
		for(int i=0;i<x.size();i++)
		{
			while(nw>=0&&!len(ins(x[i],y[nw])))nw--;
			res+=nw+1;
		}
	}
}
signed main()
{
	int n=read();
	for(int i=1;i<=n;i++)a[i]=read()*14;
	fz(1,n);
	printf("%lld\n",res);
	return 0;
}
```
