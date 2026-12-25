## 常数大到 $72$ 分的摩尔排序矩形分块 + 二维偏序

我们发现只要找到每个位置的绝对众数后就二维偏序做矩形加问题即可。

摩尔排序没有可减性，所以我们思考怎么只加，我没有很聪明就写的矩形分块，维护一下每个块的懒标记和每个块内的行懒标记和列懒标记就好了。


时间复杂度：$O(qn+(q+n^2)\log q)$。  
空间复杂度：$O(n^2\sqrt n)$。  
时间复杂度中的 $qn$ 带了个 $9$ 的常数直接 TLE 了，但是我都写了就放一下吧。



## 代码
[评测记录。](https://www.luogu.com.cn/record/246388755)
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int QAQ=1100,ovo=5e5+1,lim=34;
int n,q,len;
struct ccc {int s;ll cnt;} ans[QAQ][QAQ];
int kuai[QAQ],zb[QAQ],yb[QAQ];
ccc hang[lim][lim][lim],lie[lim][lim][lim],cf[lim][lim];
inline void jia(ccc &a,ccc b)
{
	if(a.s==b.s) a={a.s,a.cnt+b.cnt};
	else if(a.cnt>=b.cnt) a={a.s,a.cnt-b.cnt};
	else a={b.s,b.cnt-a.cnt};
}
struct ddd {int op,x,y;ll cnt;} ;
vector<ddd> cun[ovo];
int da[QAQ][QAQ],cnt;
ll roxy[QAQ][QAQ];
ddd d[ovo*4+QAQ*QAQ];
bool cmp(ddd a,ddd b)
{
	if(a.x==b.x)
	{
		if(a.y==b.y) return a.op<b.op;
		return a.y<b.y;
	}
	return a.x<b.x;
}
ll s[QAQ];
inline int lbd(int x) {return x&(-x);}
inline void jia(int x,ll c) {for(int i=x;i<=n;i+=lbd(i)) s[i]+=c;}
inline ll cha(int x)
{
	ll da=0;
	for(int i=x;i;i-=lbd(i)) da+=s[i];
	return da;
}
inline void read(int &x)
{
	x=0;char c=getchar();
	while(c<'0'||c>'9') c=getchar();
	while(c>='0'&&c<='9') x=(x<<3)+(x<<1)+(c^48),c=getchar();
}
inline void write(int x)
{
	if(!x) return ;
	write(x/10);
	putchar('0'+x%10);
}
signed main()
{
	read(n),read(q);
	len=sqrt(n);
	for(int i=1;i<=n;i++)
	{
		kuai[i]=(i-1)/len+1;
		if(!zb[kuai[i]]) zb[kuai[i]]=i;
		yb[kuai[i]]=i;
	}
	for(int i=1,x,y,a,b,c,k;i<=q;i++)
	{
		read(x),read(y),read(a),read(b),read(c),read(k);
		ccc nw={c,k};
		if(kuai[x]==kuai[a]&&kuai[y]==kuai[b])
		{
			for(int i=x;i<=a;i++)
				for(int j=y;j<=b;j++)
					jia(ans[i][j],nw);
		}
		else if(kuai[y]==kuai[b])
		{
			for(int i=x;i<=yb[kuai[x]];i++)
				for(int j=y;j<=b;j++)
					jia(ans[i][j],nw);
			for(int i=zb[kuai[a]];i<=a;i++)
				for(int j=y;j<=b;j++)
					jia(ans[i][j],nw);
			for(int i=kuai[x]+1;i<kuai[a];i++)
				for(int j=y;j<=b;j++)
					jia(lie[i][kuai[b]][j-zb[kuai[b]]],nw);
		}
		else if(kuai[x]==kuai[a])
		{
			for(int i=x;i<=a;i++)
				for(int j=y;j<=yb[kuai[y]];j++)
					jia(ans[i][j],nw);
			for(int i=x;i<=a;i++)
				for(int j=zb[kuai[b]];j<=b;j++)
					jia(ans[i][j],nw);
			for(int j=kuai[y]+1;j<kuai[b];j++)
				for(int i=x;i<=a;i++)
					jia(hang[kuai[x]][j][i-zb[kuai[x]]],nw);
		}
		else
		{
			for(int i=x;i<=yb[kuai[x]];i++)
				for(int j=y;j<=yb[kuai[y]];j++)
					jia(ans[i][j],nw);
			for(int i=x;i<=yb[kuai[x]];i++)
				for(int j=zb[kuai[b]];j<=b;j++)
					jia(ans[i][j],nw);
			for(int i=zb[kuai[a]];i<=a;i++)
				for(int j=y;j<=yb[kuai[y]];j++)
					jia(ans[i][j],nw);
			for(int i=zb[kuai[a]];i<=a;i++)
				for(int j=zb[kuai[b]];j<=b;j++)
					jia(ans[i][j],nw);
			for(int j=kuai[y]+1;j<kuai[b];j++)
				for(int i=x;i<=yb[kuai[x]];i++)
					jia(hang[kuai[x]][j][i-zb[kuai[x]]],nw);
			for(int j=kuai[y]+1;j<kuai[b];j++)
				for(int i=zb[kuai[a]];i<=a;i++)
					jia(hang[kuai[a]][j][i-zb[kuai[a]]],nw);
			for(int i=kuai[x]+1;i<kuai[a];i++)
				for(int j=y;j<=yb[kuai[y]];j++)
					jia(lie[i][kuai[y]][j-zb[kuai[y]]],nw);
			for(int i=kuai[x]+1;i<kuai[a];i++)
				for(int j=zb[kuai[b]];j<=b;j++)
					jia(lie[i][kuai[b]][j-zb[kuai[b]]],nw);
			for(int i=kuai[x]+1;i<kuai[a];i++)
				for(int j=kuai[y]+1;j<kuai[b];j++)
					jia(cf[i][j],nw);
		}
		cun[c].push_back({1,x,y,k});
		cun[c].push_back({1,x,b+1,-k});
		cun[c].push_back({1,a+1,y,-k});
		cun[c].push_back({1,a+1,b+1,k});
	}
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++)
			jia(ans[i][j],hang[kuai[i]][kuai[j]][i-zb[kuai[i]]]),
			jia(ans[i][j],lie[kuai[i]][kuai[j]][j-zb[kuai[j]]]),
			jia(ans[i][j],cf[kuai[i]][kuai[j]]),
			da[i][j]=ans[i][j].s,cun[ans[i][j].s].push_back({2,i,j,0});
	for(int i1=1;i1<=q;i1++)
	{
		cnt=0;
		for(ddd x:cun[i1]) d[++cnt]=x;
		sort(d+1,d+cnt+1,cmp);
		for(int i=1;i<=cnt;i++)
			if(d[i].op==1) jia(d[i].y,d[i].cnt);
			else d[i].cnt+=cha(d[i].y);
		for(int i=1;i<=cnt;i++)
			if(d[i].op==2)
				roxy[d[i].x][d[i].y]=d[i].cnt;
		for(int i=1;i<=cnt;i++) if(d[i].op==1) jia(d[i].y,-d[i].cnt);
	}
	cnt=0;
	for(int i=1;i<=q;i++) for(ddd x:cun[i]) d[++cnt]=x;
	sort(d+1,d+cnt+1,cmp);
	for(int i=1;i<=cnt;i++)
		if(d[i].op==1) jia(d[i].y,d[i].cnt);
		else d[i].cnt+=cha(d[i].y);
	for(int i=1;i<=cnt;i++)
		if(d[i].op==2)
			if(roxy[d[i].x][d[i].y]<d[i].cnt/2+1)
				da[d[i].x][d[i].y]=-1;
	for(int i=1;i<=n;i++,putchar('\n'))
		for(int j=1;j<=n;j++)
			if(da[i][j]<=0) putchar('-'),putchar('1'),putchar(' ');
			else write(da[i][j]),putchar(' ');
	return 0;
}
```
