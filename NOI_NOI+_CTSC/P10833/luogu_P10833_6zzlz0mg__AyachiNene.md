# 思路：
考虑如何确定一个区间是排列，如果一个区间的最大值等于区间长度，且没有重复数字那么这个区间显然是个排列。

发现有最大值的限制，考虑上笛卡尔树分治，每次分治时找到权值最大的点作为分治中心，那么区间长度和最大值就确定了。之后枚举区间长度较小的一边，判断每个区间是否有重复数字即可。对于判断是否有重复数字，可以先做一次扫描线，对于每一种数 $x$ 维护一个 $pre_x$，表示扫到当前位置上一次 $x$ 出现的位置，查询一个区间是否有重复数字直接用区间最小 $pre_x$ 和端点比较即可，直接用数据结构维护每个位置的 $pre_x$ 即可。

用 st 表维护即可做到 $O(n\log n)$。
# Code：
```cpp
#include<bits/stdc++.h>
using namespace std;
namespace IO
{
	char buff[1<<21],*p1=buff,*p2=buff;
	char getch(){return p1==p2&&(p2=((p1=buff)+fread(buff,1,1<<21,stdin)),p1==p2)?EOF:*p1++;}
	template<typename T>void read(T &x){char CH=getch();int fl=1;x=0;while(CH>'9'||CH<'0'){if(CH=='-')fl=-1;CH=getch();}while(CH<='9'&&CH>='0'){x=x*10+CH-48;CH=getch();}x*=fl;}
	template<typename T>void read_s(T &x){x="";char CH=getch();while(!(CH>='a'&&CH<='z')&&!(CH>='A'&&CH<='Z'))CH=getch();while((CH>='a'&&CH<='z')||(CH>='A'&&CH<='Z')){x+=CH;CH=getch();}}
	template<typename T,typename ...Args>void read(T &x,Args& ...args){read(x);read(args...);}
	char obuf[1<<21],*p3=obuf;
	void putch(char CH) {if(p3-obuf<(1<<21))*p3++=CH;else fwrite(obuf,p3-obuf,1,stdout),p3=obuf,*p3++=CH;}
	char CH[100];
	template<typename T>void write(T x) {if(!x)return putch('0');if(x<0)putch('-'),x*=-1;int top=0;while(x)CH[++top]=x%10+48,x/=10;while(top)putch(CH[top]),top--;}
	template<typename T,typename ...Args>void write(T x,Args ...args) {write(x);putch(' ');write(args...);}
	void put(string s){for(int i=0;i<s.size();i++)putch(s[i]);}
	void flush(){fwrite(obuf,p3-obuf,1,stdout);}
}
using namespace IO;
int n;
int a[1000005];
#define pii pair<int,int>
#define fi first
#define se second
struct Shiki
{
	pii st[1000005][20];
	int lg[1000005];
	void bld()
	{
		for(int i=2;i<=n;i++) lg[i]=lg[i/2]+1;
		for(int j=1;j<20;j++)
			for(int i=1;i+(1<<j)-1<=n;i++) st[i][j]=max(st[i][j-1],st[i+(1<<j-1)][j-1]);
	}
	inline pii query(int l,int r)
	{
		int k=lg[r-l+1];
		return max(st[l][k],st[r-(1<<k)+1][k]);
	}
}t[2];
int p[1000005];
int ans;
void solve(int l,int r)
{
	if(l>r) return;
	if(l==r) return ans+=(a[l]==1),void();
	int p=t[0].query(l,r).se;
	if(p-l+1<=r-p)
	{
		for(int i=l;i<=p;i++) 
			if(i+a[p]-1<=r&&i+a[p]-1>=p&&t[1].query(i,i+a[p]-1).fi<i) ++ans;
	}
	else
	{
		for(int i=p;i<=r;i++) 
			if(i-a[p]+1>=l&&i-a[p]+1<=p&&t[1].query(i-a[p]+1,i).fi<i-a[p]+1) ++ans;
	}
	solve(l,p-1);solve(p+1,r);
}
int main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	read(n);
	for(int i=1;i<=n;i++) 
	{
		read(a[i]);
		t[0].st[i][0]={a[i],i};
		if(p[a[i]]) t[1].st[i][0]={p[a[i]],i};
		p[a[i]]=i;
	}
	t[0].bld();t[1].bld();
	solve(1,n);
	write(ans);
	flush();
	return 0;
}
```
