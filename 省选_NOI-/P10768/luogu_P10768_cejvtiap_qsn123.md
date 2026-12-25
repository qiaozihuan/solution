## p10768 落月摇情


[题目链接](https://www.luogu.com.cn/problem/P10768)

好题，~~如果不卡常就更好了~~。

NOIP 之前写题解，RP++，也祝大家都能 RP++。

很自然地，我们将本题分为两（但实际上是四）部分解决：

#### STEP 1：求最小生成树

---

首先，题中规定最后的无向图要联通且无重边无自环，所以要尽可能先通过连接负权边来构建初始的最小生成树来保证全图联通。

注意到边权只由其端点的点权决定，故对于一个正数点权的点，将其与当前最小点权的点联通一定更优，而负权点则应连接当前最大的点。此处要注意不要出现重边，即把最小点和最大点连接两次的情况，以及排序时维护好每个点初始的下标。

---

#### STEP 2：连接非树边

---

此时应剩下 $m-n+1$ 条非树边没有连接。由于全图已经联通，我们不需要再考虑连通性的问题，因此此时尽可能连接边权更小的边。

对于非树边，我们仍然应该先从负权边连起，即应先尽可能将正权点与负权点联通。此时可以进行特判，如果连完所有负权边仍不能满足题意则直接联通所有负权边，反之则需要对决策进行排序。

首先，易知对于一个正权点 $A$，与其连接的负权点 $B$ 越小，则形成的边的边权一定更小。而对于一个负权点 $A$，则与其连接的正权点 $B$ 越大越好。因此，我们对正数降序排序，对负数升序排序。    

假设我们当前选择了一条边 $(A_i,B_j)$，若其为当前的最小边，则确保比其大的边中，最小的就是  $(A_{i+1},B_{j})$ 和 $(A_i,b_{j+1})$。

因此，我们将每一个新扩展出的可能的决策 $(A_i,B_j)$ 都插入一个堆中，每次选取最小边权的边扩展即可，初始边则为次大正权点与次小负权点之间产生。

最后，若所有负权边均已被选择而仍不够 $m$ 条边，则要从正权边中尽可能选小者，此时需要将正权点中尽可能小的互相连接，负权点中尽可能大的互相连接，此时将正权点和负权点中的决策都放入同一个堆中一起扩展即可。注意一个细节：当出现了一个决策为 $(A_i,A_{i+1})$ 时，特判，以防止将形如 $(A_i,A_{i+1})$ 的错误决策放入堆中，影响正确答案。

此处要注意一个很重要的点：用这种方式扩展边，可能会导致一条边被扩展多次。所以需要使用 map 等方式存储下已被扩展的边，以防止扩展到重边。

---

#### STEP3：卡常

---

你说得对，但是这种做法的常数还是蛮大的，所以你需要卡常才能 AC，否则 80pts。

以下是本人用到的一些卡常方法：

1. 使用快读和快写，尤其是快写，在本题需要输出方案的情况下对于速度的提升极大。

2. 使用 unordered_map 替代 map，可以减小一些常数。

3. 函数开 inline。

4. 第一步的树边无需判重，也不用插入 map，因为它们不可能在后续的扫描中被扩展到。同理，如果你连接了所有的负权边，那么它们也不用判重或插入 map。

---

#### STEP4：代码部分

---

本人马蜂并不怎么良好，见谅。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1000050;
struct nb{
	long long num;
	int id;
};
inline bool cmq(nb x,nb y)
{
	if(x.num==y.num)return x.id<y.id;
	return x.num<y.num;
}
nb a[N]={0};
struct qp{
	long long num;
	int i,j;
	int op;
};
inline bool operator <(const qp &x,const qp &y)
{
	return x.num>y.num;
}
priority_queue<qp>q;
vector<nb>s[10];
int ans[N][2]={0};
unordered_map<unsigned long long,bool>mp;
inline long long read(){
	long long x=0,f=1;
	char ch=getchar_unlocked();
	while(!isdigit(ch)){
		if(ch=='-') 
			f=-1;
		ch=getchar_unlocked();
	}
	while(isdigit(ch)){
		x=(x<<1)+(x<<3)+(ch^48);
		ch=getchar_unlocked();
	}
	return x*f;
}
void write(long long x) 
{
	if(x<0) 
	{
		putchar('-');
		x=-x;
	}
	if(x>=10)
		write(x/10);
	putchar(x%10+'0');
}
int main()
{
	long long n,m,tt=0;
	long long cnt=0;
	n=read(),m=read();
	for(int i=1;i<=n;i++)
	{
		a[i].num=read();
		a[i].id=i;
	}
	if(n==1)
	{
		cout<<0;
		return 0;
	}
	sort(a+1,a+n+1,cmq);
	int mn=a[1].id,mx=a[n].id;
	for(int i=2;i<n;i++)
	{
		tt++;
		ans[tt][1]=a[i].id;
		if(a[i].num>=0)
		{
			cnt+=a[i].num*a[1].num;
			ans[tt][2]=mn;
			s[1].push_back(a[i]);
		}
		else
		{
			cnt+=a[i].num*a[n].num;
			ans[tt][2]=mx;
			s[2].push_back(a[i]);
		}
	}
	tt++;
	ans[tt][1]=a[1].id;
	ans[tt][2]=a[n].id;
	cnt+=a[1].num*a[n].num;
	reverse(s[1].begin(),s[1].end());
	if(s[1].size()&&s[2].size())
	{
		qp x;
		x.i=x.j=0;
		x.num=s[1][0].num*s[2][0].num;
		x.op=0;
		q.push(x);
		while(q.size()&&tt<m)
		{
			x=q.top();
			q.pop();
			if(mp.find(((unsigned long long)s[1][x.i].id<<32)|s[2][x.j].id)!=mp.end())continue;
			qp y=x,z=x;
			if(y.i+1<s[1].size())
			{
				y.i++;
				y.num=s[1][y.i].num*s[2][y.j].num;
				q.push(y);
			}
			if(z.j+1<s[2].size())
			{
				z.j++;
				z.num=s[1][z.i].num*s[2][z.j].num;
				q.push(z);
			}
			tt++;
			ans[tt][1]=s[1][x.i].id;
			ans[tt][2]=s[2][x.j].id;
			cnt+=s[1][x.i].num*s[2][x.j].num;
			mp[((unsigned long long)s[1][x.i].id<<32)|s[2][x.j].id]=1;
			mp[((unsigned long long)s[2][x.j].id<<32)|s[1][x.i].id]=1;
		}
	}
	reverse(s[1].begin(),s[1].end());
	reverse(s[2].begin(),s[2].end());
	if(a[1].num<0)s[2].push_back(a[1]);
	if(a[n].num>=0)s[1].push_back(a[n]);
	qp x;
	x.i=0,x.j=1;
	if(s[1].size()>1)
	{
		x.num=s[1][0].num*s[1][1].num;
		x.op=1;
		q.push(x);
	}
	if(s[2].size()>1)
	{
		x.num=s[2][0].num*s[2][1].num;
		x.op=2;
		q.push(x);
	}
	while(q.size()&&tt<m)
	{
		x=q.top();
		q.pop();
		if(mp.find(((unsigned long long)s[x.op][x.i].id<<32)|s[x.op][x.j].id)!=mp.end())continue;
		qp y=x,z=x;
		if(y.i+1<s[y.op].size()&&y.i+1<y.j)
		{
			y.i++;
			y.num=s[y.op][y.i].num*s[y.op][y.j].num;
			q.push(y);
		}
		if(z.j+1<s[z.op].size())
		{
			z.j++;
			z.num=s[z.op][z.i].num*s[z.op][z.j].num;
			q.push(z);
		}
		tt++;
		ans[tt][1]=s[x.op][x.i].id;
		ans[tt][2]=s[x.op][x.j].id;
		cnt+=s[x.op][x.i].num*s[x.op][x.j].num;
		mp[((unsigned long long)s[x.op][x.i].id<<32)|s[x.op][x.j].id]=1;
		mp[((unsigned long long)s[x.op][x.j].id<<32)|s[x.op][x.i].id]=1;
	}
	write(cnt);
	printf("\n");
	for(int i=1;i<=tt;i++)
	{
		write(ans[i][1]);
		printf(" ");
		write(ans[i][2]);
		printf("\n");
	}
	return 0;
}
```

[提交记录](https://www.luogu.com.cn/record/183982990)

**祝大家 NOIP RP++！！！**
