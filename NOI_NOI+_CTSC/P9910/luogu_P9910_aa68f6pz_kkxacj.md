#### 前言

来分享一下我的最劣解做法，非要找优势的话可能就是不怎么需要脑子吧。

#### 思路

显然，对于一对 $i,j$，若 $a_i<a_j$ 且没有 $j < z$ 满足 $a_j<a_z$ 的话，那么就会计入一次贡献，因为这样 $a_i,a_j$ 会出去后排序使得之后按顺序出去，造不成贡献。

那么对于一个 $j$，若它右边没有比它小的，那么就加上前面比它大的数个数，否则不加，这个很容易，你随便写个线段树套平衡树就好了。

不过需要带修改，怎么办捏，我们先把修改离线下来，对于每个点看右边比它小的数最大删除时间，或者没有返回 $0$。

然后考虑每次修改会发生什么。

1. 当前点右边还有比它大的，那么不管左边的点，否则减去左边剩余比它大的点。
2. 看右边有几个比它小的点且没被删除，同时那些点**右边没有比它小的点**。

然后执行所有最大删除时间为 $i$ 的操作，如果这个点已经被删了，那就不管了，否则就标记为**右边没有比它小的点**，然后加上左边比它大的点的个数。

然后就没了，十分无脑，代码长度虽长但都是基本操作，比较好写，其实这个写法也可以在线，但麻烦一点点就算了。


```cpp
#include<bits/stdc++.h>
#define mid ((c[p].l+c[p].r)>>1)
#define ls (p<<1)
#define rs ((p<<1)+1) 
using namespace std;
#define getchar() (p1 == p2 && (p2 = (p1 = buf1) + fread(buf1, 1, 1 << 21, stdin), p1 == p2) ? EOF : *p1++)
char buf1[1 << 23], *p1 = buf1, *p2 = buf1, ubuf[1 << 23], *u = ubuf;
namespace IO
{
	template<typename T>
	void read(T &_x){_x=0;int _f=1;char ch=getchar();while(!isdigit(ch)) _f=(ch=='-'?-1:_f),ch=getchar();while(isdigit(ch)) _x=_x*10+(ch^48),ch=getchar();_x*=_f;}
	template<typename T,typename... Args>
	void read(T &_x,Args&...others){Read(_x);Read(others...);}
	const int BUF=20000000;char buf[BUF],to,stk[32];int plen;
	#define pc(x) buf[plen++]=x
	#define flush(); fwrite(buf,1,plen,stdout),plen=0;
	template<typename T>inline void print(T x){if(!x){pc(48);return;}if(x<0) x=-x,pc('-');for(;x;x/=10) stk[++to]=48+x%10;while(to) pc(stk[to--]);}
}
using namespace IO;
const int N = 2e5+10; 
int n,q,f[N],b[N],T[N],o,o1,L,R,Mid,cnt,fl,fr,fz,V[N],L1;
long long ans;
struct w1
{
	int x,id;
}d[N];
struct w
{
	int l,r,root,root1;
	vector<int>v,v1;
}c[N<<2];
struct w2
{
	int l,r,siz,key,val;
}a[N<<8];
inline bool cmp(w1 x,w1 y){return x.x > y.x;}
inline bool cmp1(w1 x,w1 y){return x.x < y.x;}
inline void push_up(int p){a[p].siz = a[a[p].l].siz+a[a[p].r].siz+1;}
inline int add(int x){a[++cnt].siz = 1,a[cnt].val = x,a[cnt].key = rand(); return cnt;}
int merge(int l,int r)//默认l.val < r.val 
{
	if(!l || !r) return l+r;
	if(a[l].key < a[r].key)
	{
		a[l].r = merge(a[l].r,r);
		push_up(l);
		return l;
	}
	else
	{
		a[r].l = merge(l,a[r].l);
		push_up(r);
		return r;
	}
}
void spilt(int p,int &l,int &r,int x)//按x分裂 
{
	if(!p) { l = r = 0; return; }
	if(a[p].val <= x)
	{
		l = p;  
		spilt(a[l].r,a[l].r,r,x);
	}
	else
	{
		r = p;
		spilt(a[r].l,l,a[r].l,x);
	}
	push_up(p);
}
void build(int p,int l,int r)
{
	c[p].l = l,c[p].r = r;
	if(l == r)
	{	c[p].v.push_back(0),c[p].v1.push_back(0);
		c[p].v.push_back(T[l]),c[p].v1.push_back(f[l]);
		return;
	}
	build(ls,l,mid),build(rs,mid+1,r); c[p].v.push_back(0),c[p].v1.push_back(0);
	for(int i = l;i <= r;i++) d[i].x = f[i],d[i].id = i,c[p].v.push_back(0),c[p].v1.push_back(0);
	sort(d+l,d+r+1,cmp); o = T[d[r].id],o1 = 1,c[p].v[o1] = o,o1++; 
	for(int i = r-1;i >= l;i--) o = max(o,T[d[i].id]),c[p].v[o1] = o,o1++;
	o1 = r-l+1; 
	for(int i = l;i <= r;i++) c[p].v1[o1] = d[i].x,o1--;
}
int query_tim(int p,int l,int r,int k)//询问最大时间，需要<k 
{
	if(l <= c[p].l && c[p].r <= r)
	{
		L = 1,R = c[p].r-c[p].l+1,o = 0;
		while(L <= R)
		{
			Mid = ((L+R)>>1);
			if(c[p].v1[Mid] <= k) L = Mid+1,o = Mid;
			else R = Mid-1;
		}
		if(o == 0) return 0;
		return c[p].v[o];
	}
	int ans = 0;
	if(l <= mid) ans = query_tim(ls,l,r,k);
	if(mid < r) ans = max(ans,query_tim(rs,l,r,k));
	return ans;
}
int query_siz(int p,int l,int r,int k)//询问个数，需要>k 
{
	if(l <= c[p].l && c[p].r <= r)
	{
		L = 1,R = c[p].r-c[p].l+1,o = 0;
		while(L <= R)
		{
			Mid = ((L+R)>>1);
			if(c[p].v1[Mid] > k) R = Mid-1,o = Mid;
			else L = Mid+1;
		}
		spilt(c[p].root,fl,fr,k);
		o1 = a[fr].siz; c[p].root = merge(fl,fr);
	//	cout<<c[p].l<<" ** "<<c[p].r<<" "<<o<<" "<<c[p].v1[o]<<" "<<k<<endl;
		if(o == 0) return 0;
		return (c[p].r-c[p].l+1-o+1)-o1;
	}
	int ans = 0;
	if(l <= mid) ans = query_siz(ls,l,r,k);
	if(mid < r) ans += query_siz(rs,l,r,k);
	return ans;
}
int query_siz1(int p,int l,int r,int k)//询问个数，需要<k 
{
	if(l <= c[p].l && c[p].r <= r)
	{
		L = 1,R = c[p].r-c[p].l+1,o = 0;
		while(L <= R)
		{
			Mid = ((L+R)>>1);
			if(c[p].v1[Mid] > k) R = Mid-1;
			else L = Mid+1,o = Mid;
		}
		spilt(c[p].root,fl,fr,k-1);
		o1 = a[fl].siz; c[p].root = merge(fl,fr);
		spilt(c[p].root1,fl,fr,k-1);
		o1 += a[fl].siz; c[p].root1 = merge(fl,fr);
		if(o == 0) return 0;
		return o-o1;
	}
	int ans = 0;
	if(l <= mid) ans = query_siz1(ls,l,r,k);
	if(mid < r) ans += query_siz1(rs,l,r,k);
	return ans;
}
void change(int p,int l,int k)//删点 
{
	spilt(c[p].root,fl,fr,k-1);
	c[p].root = merge(merge(fl,add(k)),fr);
	if(l == c[p].l && c[p].r == l) return;
	if(l <= mid) change(ls,l,k);
	else change(rs,l,k); 
}
void change1(int p,int l,int k)//加点 
{
	spilt(c[p].root1,fl,fr,k-1);
	spilt(fr,fr,fz,k);
	c[p].root1 = merge(fl,fz);
	if(l == c[p].l && c[p].r == l) return;
	if(l <= mid) change1(ls,l,k);
	else change1(rs,l,k); 
}
void change2(int p,int l,int k)//删点 
{
	spilt(c[p].root1,fl,fr,k-1);
	c[p].root1 = merge(merge(fl,add(k)),fr);
	if(l == c[p].l && c[p].r == l) return;
	if(l <= mid) change2(ls,l,k);
	else change2(rs,l,k); 
}
signed main()
{
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	read(n),read(q); srand(time(0));
	for(int i = 1;i <= n;i++) read(f[i]),T[i] = q+1;
	for(int i = 1;i <= q;i++) read(b[i]),T[b[i]] = i;
	build(1,1,n);
	for(int i = 1;i <= n;i++) ans += query_siz(1,1,i-1,f[i])+1;
	for(int i = 1;i <= n;i++) 
		if(query_tim(1,i+1,n,f[i])) 
			ans -= query_siz(1,1,i-1,f[i]),change2(1,i,f[i]),V[i] = 1;
	for(int i = 1;i <= n;i++) d[i].x = query_tim(1,i+1,n,f[i]),d[i].id = i;
	sort(d+1,d+1+n,cmp1); L1 = 1;
	while(L1 <= n && d[L1].x == 0) L1++;//没有的
	print(ans),pc(' ');
	for(int i = 1;i <= q;i++)
	{
		ans--; change(1,b[i],f[b[i]]);
		if(V[b[i]]) change1(1,b[i],f[b[i]]),V[b[i]] = 0; 
		else ans -= query_siz(1,1,b[i]-1,f[b[i]]);
		ans -= query_siz1(1,b[i]+1,n,f[b[i]]);
		while(L1 <= n && d[L1].x == i) 
		{
			if(T[d[L1].id] > i) V[d[L1].id] = 0,change1(1,d[L1].id,f[d[L1].id]),ans += query_siz(1,1,d[L1].id-1,f[d[L1].id]);
			L1++;
		}
		print(ans),pc(' ');
	}
	flush();
	return 0;
}
/*
显然，出去的人回来必须按a_i排序
对于(i,j)(a_j < a_i && i < j) i不用出去当且仅当存在 j < z && a_j > a_z
i<j<z,a_z<a_j<a_i
看j，然后看前面有几个小的，后面有几个大的
每次删除时将前面比它大的都减个值
每个点有(i,a_i)，不妨线段树套平衡树
不过我们需要考虑离线，然后就可以求出比它大的最大t值是多少了
然后在那里求出前面还有多少点，删去贡献
每次删点就直接删,复杂度nlog^2
线段树需要维护区间，平衡树需要维护点值，同时要求后缀最大值，这个vector数组记一下就好了
*/
```
