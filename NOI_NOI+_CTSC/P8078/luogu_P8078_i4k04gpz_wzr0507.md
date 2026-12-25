首先我想到翻转坐标系。接下来值域变成序列，序列变成值域。死活卡不过加强版但是这题能跑进 $2$s。

然后相当于求只保留值域介于 $(l,r)$ 之间的数之后，相邻两个数的差的绝对值之和。

于是序列分块，预处理离散化表，每个块对应的所有离散化之后的区间的第一个数和最后一个数，以及每个块值域区间内的答案即可。

需要对 $l$ 排序保证连续访问，然后逐块扫描，离散化表只能 $O(n)$ 空间且不连续访问，但是由于 $l$ 单调你可以写滚动数组把离散化之后的区间的第一个数和最后一个数，以及每个块值域区间内的答案滚调，会快很多。

然后就是离散化之后的区间的第一个数和最后一个数其实就是 RMQ，但是不要写 st 表，要写暴力会更快，可以二分出第一个改变的点然后对于当前位置到那里整体赋值。

每个块值域区间内的答案，可以动态维护每个位置当前左右侧当前第一个小于它的数，然后就可以拆出贡献。

动态维护每个位置当前左右侧当前第一个小于它的数，可以先跳值域，然后发现这会使左右端点快速向中间靠拢，然后你再跳出在序列向左右扫描即可。

于是好像跑的比所有人的莫队都快了。[AC 记录](https://www.luogu.com.cn/record/275636669)。

果然想要在加强版跑过去就别做白日梦了。我现在连 $1000000$ 都跑不进去更别说 $2000000$。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int B=1700,N=2000010;
const double K=0.25;
int n,m,a[N],p[N];
uint16_t mp[N];
struct node
{
	int l,r,id,cnt=0;
	ll ans=0;
};
node qu[N];
bool cmp(node x,node y)
{
	return x.l>y.l;
}
void solve(int id)
{
	const int l=max(1,id*B),r=min(n,(id+1)*B-1),len=r-l+1;
	int b[B+5],ump[B+5];
	for(int i=l;i<=r;i++)
	ump[i-l+1]=p[i];
	sort(ump+1,ump+len+1);
	ump[len+1]=n+1;
	ump[0]=0;
	for(int i=0;i<=len;i++)
	{
		for(int j=ump[i];j<ump[i+1];j++)
		mp[j]=i;
	}
	uint16_t pos[B+5],a[B+5];
	uint32_t pre[B+5];
	uint16_t stmn[B+5],stmx[B+5];
	for(int i=1;i<=len;i++)
	a[i]=mp[p[i+l-1]],b[i]=p[i+l-1],pos[a[i]]=i;
	
	
	int lmn[B+5],rmn[B+5];//lmn rmn动态维护
	memset(lmn,0,sizeof lmn);
	memset(rmn,0,sizeof rmn);
    int now=len+1;
	for(int i=1;i<=m;i++)
	{
		int x=mp[qu[i].l-1]+1,y=mp[qu[i].r];
        if(now>x)
        {
            for(int l=now-1;l>=x;l--)
			{
				stmx[l]=stmn[l]=pos[l];
				int L=l,R=len,mid;
				while(L<R)
				{
					mid=L+R+1>>1;
					if(stmx[mid]<pos[l])
					L=mid;
					else
					R=mid-1;
				}
				for(int r=l+1;r<=L;r++)
				stmx[r]=pos[l];
				L=l,R=len;
				while(L<R)
				{
					mid=L+R+1>>1;
					if(stmn[mid]>pos[l])
					L=mid;
					else
					R=mid-1;
				}
				for(int r=l+1;r<=L;r++)
				stmn[r]=pos[l];
		        pre[l]=0;
				int p=pos[l],pr=len+1,pl=0;
				for(int r=l+1;r<=min(len,(int)(l+(len-l)*K));r++)
				{
					if(pos[r]<pr&&pos[r]>pl)
					{
						if(p<pos[r])
						pr=pos[r],lmn[r]=ump[l];
						else
						pl=pos[r],rmn[r]=ump[l];
					}
					pre[r]=pre[r-1]+((lmn[r]&&rmn[r])+1)*(ump[r]-max(lmn[r],rmn[r]));
				}
				int premn=1e9;
				for(int i=p-1;i>pl;i--)
		        {
			        if(premn>a[i]&&a[i]>l)
		        	{
				        rmn[a[i]]=ump[l];
				        premn=a[i];
			        }
		        }
		        premn=1e9;
		        for(int i=p+1;i<pr;i++)
		        {
			        if(premn>a[i]&&a[i]>l)
			        {
				        lmn[a[i]]=ump[l];
				        premn=a[i];
			        }
		        }
				for(int r=min(len,(int)(l+(len-l)*K))+1;r<=len;r++)
				pre[r]=pre[r-1]+((lmn[r]&&rmn[r])+1)*(ump[r]-max(lmn[r],rmn[r]));
	        }
            now=x;
        }
        if(x>y)
    	continue;
		if(qu[i].cnt)
		qu[i].ans+=abs(b[stmn[y]]-qu[i].cnt);
		qu[i].cnt=b[stmx[y]];
		qu[i].ans+=pre[y];
	}
	return;
}
int ascmp(node x,node y)
{
	return x.id<y.id;
}
uint8_t buf[1<<20],*p1,*p2;
#define gc() (p1==p2 && (p2=(p1=buf)+fread(buf,1,1<<20,stdin)),*p1++)
int rd()
{
	int k=0,c=gc();
	for(;!isdigit(c);c=gc());
	for(;isdigit(c);c=gc())k=k*10+(c^48);
	return k;
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	n=rd(),m=rd();
	for(int i=1;i<=n;i++)
	a[i]=rd(),p[a[i]]=i;
	for(int i=1;i<=m;i++)
	qu[i].l=rd(),qu[i].r=rd(),qu[i].id=i;
	sort(qu+1,qu+m+1,cmp);
	for(int i=0;i<=n/B;i++)
	solve(i);
	sort(qu+1,qu+m+1,ascmp);
	for(int i=1;i<=m;i++)
	cout<<qu[i].ans<<'\n';
	return 0;
}
```
