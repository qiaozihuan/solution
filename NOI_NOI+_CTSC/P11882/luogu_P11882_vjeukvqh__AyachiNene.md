猫树分治做法。

看到绝对众数容易想到摩尔投票。容易发现摩尔投票有交换律和结合律，但是无法差分，难以用树套树做。考虑猫树分治解决一维，再用数据结构解决第二维。先考虑第一维。对于一个被当前分治的区间 $[l,r]$ 包含的区间 $[x,y]$，如果在这个区间在 $mid$ 的左边或者右边向下递归即可，只考虑跨过 $mid$ 的情况。这种情况是简单的，把这个区间在左端点和右端点各挂一个标记，再 $mid$ 两边各做一遍扫描线，用线段树维护第二维即可。最后考虑如何判断是否存在绝对众数，直接按颜色做扫描线用二维树状数组和前缀和判下就行了。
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
	template<typename T>void read_s(T &x){x="";char ch=getch();while(!(ch>='a'&&ch<='z')&&!(ch>='A'&&ch<='Z'))ch=getch();while((ch>='a'&&ch<='z')||(ch>='A'&&ch<='Z')){x+=ch;ch=getch();}}
	template<typename T,typename ...Args>void read(T &x,Args& ...args){read(x);read(args...);}
	char obuf[1<<21],*p3=obuf;
	void putch(char ch) {if(p3-obuf<(1<<21))*p3++=ch;else fwrite(obuf,p3-obuf,1,stdout),p3=obuf,*p3++=ch;}
	char ch[100];
	template<typename T>void write(T x) {if(!x)return putch('0');if(x<0)putch('-'),x*=-1;int top=0;while(x)ch[++top]=x%10+48,x/=10;while(top)putch(ch[top]),top--;}
	template<typename T,typename ...Args>void write(T x,Args ...args) {write(x);putch(' ');write(args...);}
	void put(string s){for(int i=0;i<s.size();i++)putch(s[i]);}
	void flush(){fwrite(obuf,p3-obuf,1,stdout);}
}
using namespace IO;
int n,m;
vector<pair<int,int> >pos[500005];
#define fi first
#define se second
struct Aoko
{
	int col;
	ll cnt;
	Aoko operator+(const Aoko &a)const
	{
		if(col==a.col) return (Aoko){col,cnt+a.cnt};
		if(cnt<a.cnt) return (Aoko){a.col,a.cnt-cnt};
		return (Aoko){col,cnt-a.cnt};
	}
}ans[1005][1005];
struct Soyo{int xl,xr,yl,yr;Aoko val;};
namespace Shiki
{
	#define mid (l+r>>1)
	#define ls (root<<1)
	#define rs (root<<1|1)
	Aoko t[1005<<2];
	void down(int root)
	{
		t[ls]=t[ls]+t[root];t[rs]=t[rs]+t[root];
		t[root].col=t[root].cnt=0;
	}
	void insert(int x,int y,Aoko v,int root=1,int l=1,int r=n)
	{
		if(l>=x&&r<=y) return t[root]=t[root]+v,void();
		down(root);
		if(x<=mid) insert(x,y,v,ls,l,mid);
		if(y>mid) insert(x,y,v,rs,mid+1,r);
	}
	void print(int p,int root=1,int l=1,int r=n)
	{
		if(l==r) return ans[p][l]=ans[p][l]+t[root],void();
		down(root);
		print(p,ls,l,mid);print(p,rs,mid+1,r);
	}
	void init(int root=1,int l=1,int r=n)
	{
		t[root].col=t[root].cnt=0;
		if(l==r) return;
		init(ls,l,mid);init(rs,mid+1,r);
	}
	vector<Soyo>ql[1005],qr[1005];
	void solve(int l,int r,vector<Soyo>v)
	{
		if(l==r)
		{
			init();
			for(Soyo i:v) insert(i.yl,i.yr,i.val);
			print(l);
			return;
		}
		vector<Soyo>vl,vr;
		for(int i=l;i<=r;i++) ql[i].clear(),qr[i].clear();
		for(Soyo i:v) 
		{
			if(i.xr<=mid) vl.push_back(i);
			else if(i.xl>mid) vr.push_back(i);
			else ql[i.xl].push_back(i),qr[i.xr].push_back(i);
		}
		init();
		for(int i=l;i<=mid;i++)
		{
			for(Soyo j:ql[i]) insert(j.yl,j.yr,j.val);
			print(i);
		}
		init();
		for(int i=r;i>mid;i--)
		{
			for(Soyo j:qr[i]) insert(j.yl,j.yr,j.val);
			print(i);
		}
		solve(l,mid,vl);solve(mid+1,r,vr);
	}
}
namespace Oblivions
{
	ll t[1005][1005];
	inline int lowbit(int x){return x&-x;}
	inline void Add(int x,int y,int v)
	{
		for(;x<=n;x+=lowbit(x))
			for(int i=y;i<=n;i+=lowbit(i)) t[x][i]+=v;
	}
	inline ll query(int x,int y)
	{
		ll res=0;
		for(;x;x-=lowbit(x))
			for(int i=y;i;i-=lowbit(i)) res+=t[x][i];
		return res;
	}
	inline void add(int x,int y,int x2,int y2,int v){Add(x,y,v);Add(x,y2+1,-v);Add(x2+1,y,-v);Add(x2+1,y2+1,v);}
}
ll sum[1005][1005];
int x[500005],y[500005],x2[500005],y2[500005],k[500005];
vector<int>q[500005];
signed main()
{
//	freopen("P11882_4.in","r",stdin);
//	freopen(".out","w",stdout);
	read(n,m);
	vector<Soyo>tmp;
	for(int i=1;i<=m;i++)
	{
		int c;read(x[i],y[i],x2[i],y2[i],c,k[i]);
		tmp.push_back((Soyo){x[i],x2[i],y[i],y2[i],(Aoko){c,k[i]}});
		q[c].push_back(i);
		sum[x[i]][y[i]]+=k[i];sum[x[i]][y2[i]+1]-=k[i];sum[x2[i]+1][y[i]]-=k[i];sum[x2[i]+1][y2[i]+1]+=k[i];
	}
	Shiki::solve(1,n,tmp);
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++) sum[i][j]+=sum[i][j-1]+sum[i-1][j]-sum[i-1][j-1],pos[ans[i][j].col].push_back({i,j});
	for(int i=0;i<=m;i++)
	{
		for(int id:q[i]) Oblivions::add(x[id],y[id],x2[id],y2[id],k[id]);
		for(pair<int,int>p:pos[i]) ans[p.fi][p.se].col=Oblivions::query(p.fi,p.se)*2>sum[p.fi][p.se]?i:-1;
		for(int id:q[i]) Oblivions::add(x[id],y[id],x2[id],y2[id],-k[id]);
	}
	for(int i=1;i<=n;i++,putch('\n'))
		for(int j=1;j<=n;j++) write(ans[i][j].col),putch(' ');
	flush();
	return 0;
}
/*
5 1
1 1 3 5 1 3
*/
```
