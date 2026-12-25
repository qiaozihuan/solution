首先看到矩阵修改的第一反应肯定是离线下来以后对其中一维进行扫描线，然后另一位转化为区间加/减 $1$ ，然后我们会发现我们此时需要求的其实是全局的 $\frac{n}{m}$ 种数的个数，我们期望能有一个 $O(\sqrt{n})-O(1)$ 的分块做法，但这不太现实，只能做到 $O(\sqrt{n})-O(\sqrt{n})$ 的做法。

我们可以换一个思路，改为维护每一个块内的最小值和最大值（设其差值为 $len$ ），每次对于一个块内的枚举就只枚举有效值，也就是在最小值到最大值之间的值。来对答案做贡献。我们现在证明为什么这样做复杂度是对的。

我们先对原数组做一个差分，容易发现 $len$ 应该等于差分数组上块的左端点加一到块的右端点的和，每一次修改都会让一个位置加一，一个位置减一，贡献是 $O(1)$ 的。那么 $O(n)$ 次修改就会造成 $O(n)$ 次贡献，所以一步的贡献为 $O(n)$ ，则一次询问的复杂度为 $O(\frac{n}{m})=O(\sqrt{n})$ ，所以总共 $O(n)$ 次修改，复杂度为 $O(n\sqrt{n})$ 。证毕。

由于分块的数组要开 $O(n\sqrt{n})$ 的，所以空间可能会卡得比较紧，可以通过开 short 来解决。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define il inline
#define ll long long
bool St;
struct IO
{
	static const int Size=(1<<21);
	char buf[Size],*p1,*p2;
	int st[105],Top;
	~IO(){clear();}
	il void clear(){fwrite(buf,1,Top,stdout);Top=0;}
	il char gc(){return p1==p2&&(p2=(p1=buf)+fread(buf,1,Size,stdin),p1==p2)?EOF:*p1++;}
	il void pc(const char c){Top==Size&&(clear(),0);buf[Top++]=c;}
	il IO& operator >>(char& c){while(c=gc(),c==' ' || c=='\n' || c=='\r');return *this;}
	template<typename T>il IO& operator >>(T& x)
	{
		x=0;bool f=0;char zxc=gc();
		while(!isdigit(zxc)){if(zxc=='-') f=1;zxc=gc();}
		while(isdigit(zxc)){x=(x<<1)+(x<<3)+(zxc^48);zxc=gc();}
		f?x=-x:0;
		return *this;
	}
	il IO& operator >>(string& s)
	{
		s="";char c=gc();
		while(c==' ' || c=='\n' || c=='\r') c=gc();
		while(c!=' ' && c!='\n' && c!='\r' && c!=EOF) s+=c,c=gc();
		return *this;
	}
	il IO& operator <<(const char c){pc(c);return *this;}
	template<typename T> il IO& operator <<(T x)
	{
		if(x<0) pc('-'),x=-x;
		do st[++st[0]]=x%10,x/=10;while(x);
		while(st[0]) pc(st[st[0]--]+'0');
		return *this;
	}
	il IO& operator <<(const string s){for(auto c:s) pc(c);return *this;}
	il IO& operator <<(const char* c){for(int i=0;c[i];i++) pc(c[i]);return *this;}
} fin,fout;
const int N=300010,B=550;
int mn[N],mx[N],a[N],val[N],b[N],fl[N],n,m;
ll ans[N];
short mp[N/B+10][N];
il void del(int idx)
{
	for(int i=(mx[idx]+fl[idx])/m*m;i>=mn[idx]+fl[idx];i-=m) val[i/m]-=mp[idx][i-fl[idx]-mn[idx]];
}
il void add(int idx)
{
	for(int i=(mx[idx]+fl[idx])/m*m;i>=mn[idx]+fl[idx];i-=m) val[i/m]+=mp[idx][i-fl[idx]-mn[idx]];
}
il void del_mp(int idx)
{
	for(int i=(idx-1)*B+1;i<=min(n,idx*B);i++) mp[idx][a[i]-mn[idx]]--;
}
il void rebuild(int idx)
{
	mn[idx]=1e9;mx[idx]=-1e9;
	for(int i=(idx-1)*B+1;i<=min(n,idx*B);i++)
	{
		mx[idx]=max(mx[idx],a[i]);
		mn[idx]=min(mn[idx],a[i]);
	}
	for(int i=(idx-1)*B+1;i<=min(n,idx*B);i++) mp[idx][a[i]-mn[idx]]++;
}
il void add(int l,int r,int k)
{
	if(b[l]==b[r])
	{
		del(b[l]);
		del_mp(b[l]);
		for(int i=l;i<=r;i++) a[i]+=k;
		rebuild(b[l]);
		add(b[l]);
		return;
	}
	del(b[l]);
	del_mp(b[l]);
	for(int i=l;i<=b[l]*B;i++) a[i]+=k;
	rebuild(b[l]);
	add(b[l]);
	
	
	del(b[r]);
	del_mp(b[r]);
	for(int i=(b[r]-1)*B+1;i<=r;i++) a[i]+=k;
	rebuild(b[r]);
	add(b[r]);
	
	
	for(int i=b[l]+1;i<b[r];i++) del(i),fl[i]+=k,add(i);
}
struct node
{
	int l,r,val;
};
vector<node> tmp[N];
bool Ed;
signed main()
{
//	freopen("count.in","r",stdin);
//	freopen("count.out","w",stdout);
	cerr<<(&St-&Ed)/1024.0/1024.0<<"\n";
	fin>>n>>m;
	for(int i=1;i<=n;i++) b[i]=(i-1)/B+1;
	for(int i=1;i<=n;i++)
	{
		int x,xx,y,yy;fin>>x>>xx>>y>>yy;
		tmp[x].push_back({y,yy-1,1});
		tmp[xx].push_back({y,yy-1,-1});
	}
	for(int i=1;i<=b[n];i++) mp[i][0]=min(B,n-(i-1)*B);
	for(int i=1;i<=n;i++)
	{
		for(auto j:tmp[i]) add(j.l,j.r,j.val);
		for(int j=1;j<=n/m;j++) ans[j]+=val[j];
	}
	for(int i=1;i<=n/m;i++) fout<<ans[i]<<"\n";
	return 0;
}
```
