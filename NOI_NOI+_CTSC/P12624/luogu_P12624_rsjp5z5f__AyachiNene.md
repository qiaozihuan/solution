# 思路：
考虑如何判断一个区间是否合法，首先按题意模拟可以求出交换前的答案，考虑交换哪个位置，显然是 $h_i-a_i$ 最大的位置。有了这个性质，容易想到笛卡尔树分治，设分治中心为 $p$，那么这个位置的贡献有 $-(k+1)\times (h_p-a_p)$，设前 $i$ 个位置交换前的答案为 $sum_i$，那么一个区间交换后的答案就为 $sum_r-sum_{l-1}-(k+1)\times (h_p-a_p)$。每次分治时直接枚举短的一边，用主席树维护另一边即可。

# Code：
```cpp
#include<bits/stdc++.h>
#define int long long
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
int n,m;
int h[200005],a[200005];
namespace Shiki
{
	struct segt
	{
		int l,r,val;
	}t[200005*55];
	#define mid (l+r>>1)
	int rt[200005],cnt;
	int insert(int x,int root,int l=-1e15,int r=1e15)
	{
		int cur=++cnt;t[cur]=t[root];
		++t[cur].val;
		if(l==r) return cur;
		if(x<=mid) t[cur].l=insert(x,t[cur].l,l,mid);
		else t[cur].r=insert(x,t[cur].r,mid+1,r);
		return cur;
	}
	int query(int x,int y,int root,int l=-1e15,int r=1e15)
	{
		if(!root) return 0;
		if(l>=x&&r<=y) return t[root].val;
		int res=0;
		if(x<=mid) res+=query(x,y,t[root].l,l,mid);
		if(y>mid) res+=query(x,y,t[root].r,mid+1,r);
		return res;
	}
}using namespace Shiki;
namespace Aoko
{
	int lg[200005],st[200005][20];
	inline void bld()
	{
		for(int i=1;i<=n;i++) st[i][0]=i;
		for(int i=2;i<=n;i++) lg[i]=lg[i/2]+1;
		for(int j=1;j<20;j++)
			for(int i=1;i+(1<<j)-1<=n;i++) 
				st[i][j]=h[st[i][j-1]]-a[st[i][j-1]]>h[st[i+(1<<j-1)][j-1]]-a[st[i+(1<<j-1)][j-1]]?st[i][j-1]:st[i+(1<<j-1)][j-1];
	}
	inline int query(int l,int r)
	{
		int k=lg[r-l+1];
		return h[st[l][k]]-a[st[l][k]]>h[st[r-(1<<k)+1][k]]-a[st[r-(1<<k)+1][k]]?st[l][k]:st[r-(1<<k)+1][k];
	}
}
int sum[200005];
int ans;
void solve(int l,int r)
{
	if(l>r) return;
	if(l==r) return ans+=(h[l]==a[l]),void();
	int p=Aoko::query(l,r);
	int w=0;
	if(h[p]>=a[p]) w=(h[p]-a[p])*(m+1);
	if(p-l+1<=r-p) for(int i=l;i<=p;i++) ans+=query(w+sum[i-1],1e15,rt[r])-query(w+sum[i-1],1e15,rt[p-1]);
	else for(int i=p;i<=r;i++) ans+=query(-1e15,sum[i]-w,rt[p-1])-((l>1)?query(-1e15,sum[i]-w,rt[l-2]):0);
	solve(l,p-1);solve(p+1,r);
}
signed main()
{
//	freopen("P12624_3.in","r",stdin);
//	freopen(".out","w",stdout);
	read(n,m);
	for(int i=1;i<=n;i++) read(h[i]);
	for(int i=1;i<=n;i++) read(a[i]);
	rt[0]=insert(0,0);
	for(int i=1;i<=n;i++) 
	{
		sum[i]=sum[i-1];
		if(h[i]>=a[i]) sum[i]+=h[i]-a[i];
		else sum[i]-=(a[i]-h[i])*m;
		rt[i]=insert(sum[i],rt[i-1]);
	}
//	for(int i=1;i<=n;i++) cout<<sum[i]<<" ";cout<<endl;
	Aoko::bld();
	solve(1,n);
	write(ans);
	flush();
	return 0;
}
```
