首先，将所有向量按极角排序，则答案集合一定是连续的一段。

当答案方向确定时，则一个向量会被选入答案集合当且仅当向量在答案方向上的投影一定都是正的。

所以，两个选中向量中间隔着一个向量，则必然可以将后面所有选中向量均前移一位并使答案不劣。

其次，答案集合中不存在两个向量的极角差超过 $\pi$ 对吧。

显然需要保证的是，答案集合中任意两个向量投影不为负值，否则一定可以通过删去其中一个使答案更优。

最后，当选择的向量集合区间左端点增加时，右端点单调不减。

感性理解，答案向量的极角会在选择的向量区间中某两个相邻向量极角之间。当区间左端点增加时，答案向量的极角必然增加，故右端点不会减少。

于是，将所有向量极角排序后，对所有扫过的极角极差不超过 $\pi$ 的向量区间更新答案即可。


```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=400010;
const double pi=acos(-1.);
int n;
ll ans;
struct P
{
    int x,y; double s;
    bool operator <(const P &a)const
	{ 
		return s<a.s; 
	}
    P operator +(const P &a)const
	{ 
		return (P){x+a.x,y+a.y}; 
	}
    P operator -(const P &a)const
	{ 
		return (P){x-a.x,y-a.y}; 
	}
    ll len()
	{ 
		return 1ll*x*x+1ll*y*y; 
	}
}a[N];
int main()
{
    scanf("%d",&n);
    for(int i=1;i<=n;i++) 
	  scanf("%d%d",&a[i].x,&a[i].y),a[i].s=atan2(a[i].x,a[i].y);
    sort(a+1,a+n+1); 
	P cur=(P){0,0}; 
	int x=0;
    for(int i=1;i<=n;i++)
	  a[i+n]=a[i],a[i+n].s+=2*pi;
    for(int i=1;i<=n;i++)
	{
        while(x<n*2 and a[x+1].s-a[i].s<=pi) 
		  cur=cur+a[++x],ans=max(ans,cur.len());
        cur=cur-a[i]; ans=max(ans,cur.len());
    }
    printf("%lld\n",ans);
    return 0;
}
```
