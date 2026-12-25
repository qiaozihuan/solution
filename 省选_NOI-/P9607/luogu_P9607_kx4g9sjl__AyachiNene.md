来一发笛卡尔树分治题解。
# 思路：
首先看到题目要求区间最大值乘区间 gcd，很容易想到笛卡尔树分治，每次找到最大值，以最大值为中点，算短的一半区间对长的一半的贡献即可。对于这道题，算贡献的难度主要在于区间 gcd。可以发现，gcd 是会单调递减的，且从一个点出发最多会有 $\log n$ 段 gcd 值不同的区间，因为如果两个数如果互质，那么 gcd 就直接为 $1$ 了，不然如果要 gcd 之后的值发生改变，至少都要除以 $2$。所以直接上数据结构维护从每个位置开始分的段就行了。具体的，可以用 st 表加二分，复杂度 $\log^3 n$ 总的段数和二分和 st 表都是 $\log n$。这里好像有均摊 $O(1)$ 求 gcd 的做法，但我太菜了不会。之后正常上分治还有一个 $\log n$ 肯定跑不过，所以把分的段预处理出来就可以了。总复杂度 $O(n\log^3n)$。这道题还卡空间，直接存分的段会超一点，我的解决办法是分两次跑分治，一次跑短边在左边的一次右边的。
# Code：
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
namespace IO
{
	char buff[1<<21],*p1=buff,*p2=buff;
	char getch(){return p1==p2&&(p2=((p1=buff)+fread(buff,1,1<<21,stdin)),p1==p2)?EOF:*p1++;}
	template<typename T>void read(T &x){char ch=getch();int fl=1;x=0;while(ch>'9'||ch<'0'){if(ch=='-')fl=-1;ch=getch();}while(ch<='9'&&ch>='0'){x=x*10+ch-48;ch=getch();}x*=fl;}
	template<typename T>void read_s(T &x){char ch=getch();while(ch<'a'||ch>'z')ch=getch();while(ch>='a'&&ch<='z'){x+=ch;ch=getch();}}
	template<typename T,typename ...Args>void read(T &x,Args& ...args){read(x);read(args...);}
	char obuf[1<<21],*p3=obuf;
	void putch(char ch) {if(p3-obuf<(1<<21))*p3++=ch;else fwrite(obuf,p3-obuf,1,stdout),p3=obuf,*p3++=ch;}
	char ch[100];
	template<typename T>void write(T x) {if(!x)return putch('0');if(x<0)putch('-'),x*=-1;int top=0;while(x)ch[++top]=x%10+48,x/=10;while(top)putch(ch[top]),top--;}
	template<typename T,typename ...Args>void write(T x,Args ...args) {write(x);write(args...);}
	void put(string s){for(int i=0;i<s.size();i++)putch(s[i]);}
	void flush(){fwrite(obuf,p3-obuf,1,stdout);}
}
using namespace IO;
const int mod=1e9+7;
int n,a[200005];
vector<pair<int,int> >posl[200005];
vector<int>gcdl[200005];
int lg[200005];
namespace Elaina
{
	int st[200005][19];
	void bld()
	{
		for(int i=1;i<=n;i++) st[i][0]=i;
		for(int j=1;j<=18;j++)
			for(int i=1;i+(1<<j)-1<=n;i++)
				if(a[st[i][j-1]]<a[st[i+(1<<(j-1))][j-1]]) st[i][j]=st[i+(1<<(j-1))][j-1];
				else st[i][j]=st[i][j-1];
	}
	int query(int l,int r)
	{
		int k=lg[r-l+1];
		return a[st[l][k]]<a[st[r-(1<<k)+1][k]]?st[r-(1<<k)+1][k]:st[l][k];
	}
}
namespace Chtholly
{
	int st[200005][19];
	void bld()
	{
		a[0]=a[1];
		for(int i=0;i<=n;i++) st[i][0]=a[i];
		for(int j=1;j<=18;j++)
			for(int i=1;i+(1<<j)-1<=n;i++)
				st[i][j]=__gcd(st[i][j-1],st[i+(1<<(j-1))][j-1]);
	}
	int query(int l,int r)
	{
		int k=lg[r-l+1];
		return __gcd(st[l][k],st[r-(1<<k)+1][k]);
	}
}
ll ans;
void dcrs_solve1(int l,int r)
{
	if(l>r) return;
	if(l==r)
	{
		ans=(ans+1ll*a[l]*a[l])%mod;
		return;
	}
	int pos=Elaina::query(l,r);
	dcrs_solve1(l,pos-1);dcrs_solve1(pos+1,r);
	if(pos-l<=r-pos)
		for(int i=l;i<=pos;i++)
			for(int j=0;j<posl[i].size();j++)
				if(posl[i][j].second>=pos&&posl[i][j].first<=r)
					ans=(ans+1ll*a[pos]*gcdl[i][j]%mod*(min(r,posl[i][j].second)-max(pos,posl[i][j].first)+1))%mod;
}
void dcrs_solve2(int l,int r)
{
	if(l>=r) return;
	int pos=Elaina::query(l,r);
	dcrs_solve2(l,pos-1);dcrs_solve2(pos+1,r);
	if(pos-l>r-pos)
		for(int i=pos;i<=r;i++)
			for(int j=0;j<posl[i].size();j++)
				if(posl[i][j].first<=pos&&posl[i][j].second>=l)
					ans=(ans+1ll*a[pos]*gcdl[i][j]%mod*(min(pos,posl[i][j].second)-max(l,posl[i][j].first)+1))%mod;
}
int main()
{
	read(n);
	for(int i=2;i<=n;i++) lg[i]=lg[i/2]+1;
	for(int i=1;i<=n;i++) read(a[i]);
	Elaina::bld();
	Chtholly::bld();
	for(int i=1;i<=n;i++)
	{
		int p=i;
		while(p<=n)
		{
			int l=p,r=n,res=p;
			while(l<=r)
			{
				int mid=l+r>>1;
				if(Chtholly::query(i,mid)<Chtholly::query(i,p)) r=mid-1;
				else  res=mid,l=mid+1;
			}
			posl[i].push_back({p,res});
			gcdl[i].push_back(Chtholly::query(i,res));
			p=res+1;
		}
	}
	dcrs_solve1(1,n);
	for(int i=1;i<=n;i++) posl[i].clear(),gcdl[i].clear();
	for(int i=n;i>=1;i--)
	{
		int p=i;
		while(p>=1)
		{
			int l=1,r=p,res=p;
			while(l<=r)
			{
				int mid=l+r>>1;
				if(Chtholly::query(mid,i)<Chtholly::query(p,i)) l=mid+1;
				else res=mid,r=mid-1;
			}
			posl[i].push_back({res,p});
			gcdl[i].push_back(Chtholly::query(res,i));
			p=res-1;
		}
	}
	dcrs_solve2(1,n);
	write(ans);
	flush();
}
```
