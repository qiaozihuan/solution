## 前言
[题目链接](https://www.luogu.com.cn/problem/P4698)，[个人博客](https://www.luogu.com.cn/blog/Hok/solution-p4698)内食用也许不会更佳。

~~模拟赛题+1。~~
## 思路分析
首先这题看到我的第一反应是个背包，但是一看维度数果断放弃。

再仔细一看，求获得钱的最大值，那是不是可以贪心呢？

如果要贪心的话首先按照房间能容纳人数从大到小排序，旅客则按照给的租金从大到小排序。

那旅客应该去哪个房间呢？

这个时候想到了二分，二分出旅客前往的最优的房间。

但是如果有冲突呢？

想到了使用并查集如果有冲突就去选择次优选择尝试。

那一个房间的次优是什么呢？

肯定是上一个，因为下一个一定不满足人数限制（因为这个是最优的就应该是边界）这个房间又已经有人了所以一定是上一个。

然后记录每团旅客住下来的收益，取最优的前面几个就行了。
## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
struct node
{int x,y;}a[500010],b[500010];
int n,m,q,tot,Ans;
int f[500010],ans[500010],mp[500010];
int read()
{
	char c=getchar();int x=0,f=1;
	while(!isdigit(c)){if(c=='-') f=-1;c=getchar();}
	while(isdigit(c)) x=(x<<1)+(x<<3)+(c^48),c=getchar();
	return x*f;
}
bool cmp1(node x,node y){return x.y>y.y?true:x.y==y.y&&x.x>y.x?true:false;}
bool cmp2(node x,node y){return x.x>y.x?true:x.x==y.x&&x.y>y.y?true:false;}
bool cmp(int x,int y){return x>y;}
int find(int x)
{
	if(f[x]==x) return x;
	else return f[x]=find(f[x]);
}
signed main()
{
	freopen("hot.in","r",stdin);
	freopen("hot.out","w",stdout);
	n=read(),m=read(),q=read();
	for(int i=1;i<=n;i++) a[i].x=read(),a[i].y=read(),f[i]=i;
	for(int i=1;i<=m;i++) b[i].x=read(),b[i].y=read();
	sort(a+1,a+1+n,cmp1);sort(b+1,b+1+m,cmp2);
	for(int i=1;i<=m;i++)
	{
		int l=1,r=n,res=-1;
		while(l<=r)
		{
			int mid=(l+r)>>1;
			if(a[mid].y>=b[i].y) l=mid+1,res=mid;
			else r=mid-1;
		}
		if(res==-1) continue;
		if(!mp[res])
		{
			if(b[i].x-a[res].x<=0) continue;
			mp[res]=1,f[res]=res-1,ans[++tot]=b[i].x-a[res].x;
		}
		else
		{
			int fa=find(res);
			if(b[i].x-a[fa].x<=0||!fa) continue;
			mp[fa]=1,f[fa]=fa-1,ans[++tot]=b[i].x-a[fa].x;
		}
	}
	sort(ans+1,ans+1+tot,cmp);
	for(int i=1;i<=min(tot,q);i++) Ans+=ans[i];
	printf("%lld",Ans);
	return 0;
}
```
