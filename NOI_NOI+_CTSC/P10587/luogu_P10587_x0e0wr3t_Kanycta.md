42。

![](https://cdn.luogu.com.cn/upload/image_hosting/akn9afgw.webp)

个人所理解的势能线段树就是对于一些很难用传统线段树维护的的东西，在暴力的基础上观察性质，修正到时间复杂度合法。注意到一个很重要的条件：
保证每次操作后 $ 1 \leq a_i \leq 5\times10^5$，这可以得到两个结论：
 
 - 乘法操作最多执行 $\log 5\times10^5 $ 次；

- 喜欢的数只有个位数个；


前者告诉我们可以暴力进行乘操作。定义  $ mix_{l,r}$ 是区间内所有数与第一个比它大的喜欢的数的差的最小值。对于加法操作，考虑什么时候不改变计数。即 $ mix_{l,r} \lt x$，此时可以直接加之后打标记。后者告诉我们，这样的情况是很多的。否则继续下传加。但注意到修改操作会使复杂度得不到保证，可以对于区间，如果最大值等于最小值则视为一个点处理，并打标记。

最后，我们要记录一个节点的这几个量：

- 最大值；
- 最小值；
- $mix$；
- 加法标记；
- 修改标记；
- $mix$ 最小的数的出现次数，这个值仅当 $mix=0$ 时有用。

注意细节：

- 卡空间，现算现用左右儿子；
- 快读快写；
- 跳过乘 $1$。


码风丑陋。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=4e6+5;
int nm[10]={42,424,4242,42424,424242,4242424,42424242};
int a[N],n,m;
struct segt{
	int l,r,min,max,pl,mix;
	int cnt,tag;
}t[N];
void push_up(int nw)
{
	int ls=nw*2,rs=nw*2+1;
	t[nw].max=max(t[ls].max,t[rs].max);
	t[nw].min=min(t[ls].min,t[rs].min);
	t[nw].mix=min(t[ls].mix,t[rs].mix);
	t[nw].cnt=(t[nw].mix==t[ls].mix)*t[ls].cnt+(t[nw].mix==t[rs].mix)*t[rs].cnt;
}
int work(int x)
{
	for(int i=0;i<=5;i++)
		if(nm[i]>=x)return nm[i]-x;
}
void push_down(int nw)
{
	int ls=nw*2,rs=nw*2+1;
	if(t[nw].tag!=0)
	{
		t[ls].pl=t[rs].pl=0;
		t[ls].max=t[ls].min=t[rs].max=t[rs].min=t[nw].tag;
		t[ls].mix=t[rs].mix=work(t[nw].tag);
		t[ls].cnt=t[ls].r-t[ls].l+1,t[rs].cnt=t[rs].r-t[rs].l+1;
		t[ls].tag=t[rs].tag=t[nw].tag;
		t[nw].tag=0;
	}
	
	t[ls].pl+=t[nw].pl;
	t[ls].max+=t[nw].pl,t[ls].min+=t[nw].pl,t[ls].mix-=t[nw].pl;
	t[rs].pl+=t[nw].pl;
	t[rs].max+=t[nw].pl,t[rs].min+=t[nw].pl,t[rs].mix-=t[nw].pl;
	t[nw].pl=0;
	
}

void build(int nw,int l,int r)
{
	t[nw].l=l,t[nw].r=r;
	if(l==r)
	{
		t[nw].max=t[nw].min=a[l];
		t[nw].mix=work(a[l]);
		t[nw].cnt=1;
		return;
	}
	int mid=(l+r)/2;
	build(nw*2,l,mid);
	build(nw*2+1,mid+1,r);
	push_up(nw);
}
void chg1(int nw,int l,int r,int w)
{
	if(t[nw].l>r||t[nw].r<l)return;
	if(t[nw].l>=l&&t[nw].r<=r)
	{
		
		if(w<t[nw].mix)
		{
			t[nw].max+=w,t[nw].min+=w,t[nw].mix-=w;
			t[nw].pl+=w;
			return;
		}
		if(t[nw].min==t[nw].max)
		{
			t[nw].min+=w,t[nw].max+=w;
			t[nw].tag=t[nw].min;
			t[nw].mix=work(t[nw].min);
			t[nw].cnt=t[nw].r-t[nw].l+1;
			t[nw].pl=0;
			return;
		}
	}
	push_down(nw);
	chg1(nw*2,l,r,w);
	chg1(nw*2+1,l,r,w);
	push_up(nw);
}
void chg2(int nw,int l,int r,int w)
{
	if(t[nw].l>r||t[nw].r<l)return;
	if(t[nw].l>=l&&t[nw].r<=r&&t[nw].min==t[nw].max)
	{
		t[nw].min*=w,t[nw].max*=w;
		t[nw].mix=work(t[nw].min);
		t[nw].pl=0;
		t[nw].tag=t[nw].min;
		t[nw].cnt=t[nw].r-t[nw].l+1;
		return;
	}
	push_down(nw);
	chg2(nw*2,l,r,w);
	chg2(nw*2+1,l,r,w);
	push_up(nw);
}
void chg3(int nw,int l,int r,int w)
{
	if(t[nw].l>r||t[nw].r<l)return;
	if(t[nw].l>=l&&t[nw].r<=r)
	{
	//	cout<<"<"<<nw<<" "<<w<<"\n";
		t[nw].min=w,t[nw].max=w;
		t[nw].mix=work(t[nw].min);
		t[nw].cnt=t[nw].r-t[nw].l+1;
		t[nw].tag=w;
		t[nw].pl=0;
		return;
	}
	push_down(nw);
	chg3(nw*2,l,r,w);
	chg3(nw*2+1,l,r,w);
	push_up(nw);
} 
pair<int,int> qry(int nw,int l,int r)
{
	if(t[nw].l>r||t[nw].r<l)return {INT_MAX,0};
	if(t[nw].l>=l&&t[nw].r<=r)
	{
		return {t[nw].mix,t[nw].cnt};
	}
	int cnt=0,k;
	push_down(nw);
	auto lt=qry(nw*2,l,r);
	auto rt=qry(nw*2+1,l,r);
	k=min(lt.first,rt.first);
	cnt=(lt.first==k)*lt.second+(rt.first==k)*rt.second;
	return {k,cnt};
}
inline int read(){
    int x=0;char c=getchar();
    while(c<'0'||c>'9') c=getchar();
    while(c>='0'&&c<='9') x=x*10+(c^48),c=getchar();
    return x;
}
inline void write(int x){
    if(x<0) putchar('-'),x=-x;
    if(x>9) write(x/10);
    putchar(x%10^48);
}
main()
{	
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	n=read(),m=read();
	for(int i=1;i<=n;i++)a[i]=read();
	build(1,1,n);
	for(int i=1,op,l,r,x;i<=m;i++)
	{
		op=read(),l=read(),r=read();
		if(op==1)
		{
			x=read();
			chg1(1,l,r,x);
		}
		if(op==2)
		{
			x=read();
			if(x==1)continue;
			chg2(1,l,r,x);
		}
		if(op==3)
		{
			x=read();
			chg3(1,l,r,x);
		}
		if(op==4)
		{
			auto Maggot=qry(1,l,r);
			if(Maggot.first!=0)write(0),puts("");
			else write(Maggot.second),puts("");
		}
	}
	return 0;
 } 
```
