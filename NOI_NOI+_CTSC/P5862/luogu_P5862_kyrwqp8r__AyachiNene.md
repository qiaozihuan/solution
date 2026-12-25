# 思路：
首先容易发现答案有单调性，如果一个前缀能满足条件，之后每次操作可以把换了的位置换回去。直接二分答案，考虑如何判定。

容易想到一个构造方法，对于每个前缀，维护后缀确定的位置的贡献，即把后缀每个操作做完之后每个位置会移动到哪里。考虑从小到大把每个数归位，如果一个数做完后面的操作不能归位，就操作一次把这个数移到能归位的地方。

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
int n,m,p[600005],tmp[600005],pos[600005];
int x[600005],y[600005];
inline int check(int mid)
{
	memcpy(tmp,p,sizeof tmp);
	for(int i=1;i<=mid;i++) swap(p[x[i]],p[y[i]]);
	for(int i=1;i<=n;i++) pos[p[i]]=i;
	int res=0;
	for(int i=1;i<=n;i++) if(p[i]!=i) ++res,swap(p[i],p[pos[i]]),swap(pos[i],pos[p[pos[i]]]);
	memcpy(p,tmp,sizeof tmp);
	return res<=mid;
}
int id[600005],pid[600005];
inline void print(int mid)
{
	for(int i=1;i<=n;i++) id[i]=i,pid[i]=i;
	for(int i=1;i<=mid;i++) swap(id[x[i]],id[y[i]]);
	for(int i=1;i<=n;i++) pid[id[i]]=i;
	for(int i=1;i<=n;i++) pos[p[i]]=i;
	int cur=1,cnt=0;
	for(int i=1;i<=mid;i++)
	{
		swap(p[x[i]],p[y[i]]);swap(pos[p[x[i]]],pos[p[y[i]]]);
		swap(id[pid[x[i]]],id[pid[y[i]]]);swap(pid[id[pid[x[i]]]],pid[id[pid[y[i]]]]);
		while(id[cur]==pos[cur]&&cur<=n) ++cur;
		if(cur<=n) 
		{
			write(id[cur]-1,pos[cur]-1),putch('\n');
			int tx=id[cur],ty=pos[cur];
			swap(p[tx],p[ty]);swap(pos[p[tx]],pos[p[ty]]);
			++cnt;
		}
	}
	while(cnt<mid) write(0,0),putch('\n'),++cnt;
}
int main()
{
//	freopen("hero.in","r",stdin);
//	freopen("hero.out","w",stdout);
	read(n);
	for(int i=1;i<=n;i++) read(p[i]),++p[i];
	read(m);
	for(int i=1;i<=m;i++) read(x[i],y[i]),++x[i],++y[i];
	while(m<n) x[++m]=1,y[m]=1;
	int l=0,r=n,res=0;
	while(l<=r)
	{
		int mid=l+r>>1;
		if(check(mid)) res=mid,r=mid-1;
		else l=mid+1;
	}
	write(res),putch('\n');
	print(res);
	flush();
	return 0;
}
```
