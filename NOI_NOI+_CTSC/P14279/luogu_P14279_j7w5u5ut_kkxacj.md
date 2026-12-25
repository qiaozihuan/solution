#### 思路

题目给出的若干限制都可以转化为两两连边，然后形如 $a > b$，如果能快速建出这个图，直接跑一遍拓扑即可，然后给每个点按访问顺序赋深度大小，这个是容易的。

$m$ 个钻井单调递增，所以每个岩层它覆盖的钻井一定是一段区间，然后其中有一些它会被挖，另外的**全都是要大于那里最深点的深度**，我们考虑线段树优化建图，因为 $\sum k_i \le 10^6$，所以我们最多也就分出大概 $n+\sum k_i$ 个区间，每个区间放线段树里面去连边，然后线段树的叶子结点，也就是每一个矿井，直接与挖到的最深的那个点连边，每个矿井挖到的点在按顺序连边即可，时间复杂度大致是 $O\left(\left(n+\sum k_i\right)\log m\right)$，能够通过。

**code**
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ls (p<<1)
#define rs ((p<<1)+1)
#define mid ((c[p].l+c[p].r)>>1)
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
const int N = 1e6+10;
int n,m,x,cnt,head[N],id[N],in[N],Id[N];
int T[N],bj[N],cnt1,l,r,T1[N],f[N],cnt2,cnt3,col;
struct w
{
	int x,k;
}Q[N];
struct w1
{
	int l,r;
}a[N];
vector<int>v[N],v1[N];
struct w2
{
	int l,r,id;
}c[N<<1];
struct w3
{
	int to,nxt;
}b[N<<5];
inline void add(int x,int y)
{
	b[++cnt3].nxt = head[x]; in[y]++;//y加度数 
	b[cnt3].to = y;
	head[x] = cnt3;
}
void build(int p,int l,int r)
{
	c[p].l = l,c[p].r = r; c[p].id = ++cnt;
	if(l == r)
	{
		Id[l] = c[p].id;//矿井的下标 
		return;
	}
	build(ls,l,mid),build(rs,mid+1,r);
	add(c[ls].id,c[p].id); add(c[rs].id,c[p].id);
}
void change(int p,int l,int r,int x)
{
	if(l <= c[p].l && c[p].r <= r)
	{
	//	cout<<x<<" "<<c[p].l<<" && "<<c[p].r<<'\n';
		add(c[p].id,x);
		return;
	}
	if(l <= mid) change(ls,l,r,x);
	if(mid < r) change(rs,l,r,x);
}
queue<int>p; 
signed main()
{
//	freopen("noip6.in","r",stdin);
//	freopen("noip.out","w",stdout);
	read(n);
	for(int i = 1;i <= n;i++) read(a[i].l),read(a[i].r); cnt = n;
	read(m);
	build(1,1,m);
	for(int i = 1;i <= m;i++)
	{
		read(Q[i].x),read(Q[i].k); T[++cnt1] = Q[i].x;
		if(!Q[i].k) continue;//没用 
		for(int j = 1;j <= Q[i].k;j++) read(x),v[i].push_back(x);
		for(int j = 1;j < Q[i].k;j++) add(v[i][j-1],v[i][j]);
		add(v[i][Q[i].k-1],Id[i]);
		for(int j = 0;j < Q[i].k;j++) v1[v[i][j]].push_back(i);
	} T[++cnt1] = 1e9+2;
	for(int i = 1;i <= n;i++)
	{
		l = lower_bound(T+1,T+1+cnt1,a[i].l)-T;
		r = upper_bound(T+1,T+1+cnt1,a[i].r)-T-1; cnt2 = 0;
		T1[++cnt2] = l-1;
		for(int j = 0;j < v1[i].size();j++) T1[++cnt2] = v1[i][j];
		T1[++cnt2] = r+1;
	//	cout<<i<<" *** "<<l<<" "<<r<<" "<<cnt2<<'\n';
	//	for(int j = 1;j <= cnt2;j++) cout<<T1[j]<<" &&&&\n";
		for(int j = 1;j < cnt2;j++)
			if(T1[j]+2 <= T1[j+1]) change(1,T1[j]+1,T1[j+1]-1,i);
	}// cout<<cnt3<<'\n';
//	return 0;
	for(int i = 1;i <= cnt;i++)
		if(!in[i]) 
		{
			if(i <= n) f[i] = ++col;
			bj[i] = 1,p.push(i);
		}
	while(!p.empty())
	{
		x = p.front(); p.pop();// cout<<x<<" ** "<<f[x]<<'\n';
		for(int i = head[x];i;i = b[i].nxt)
			if(!bj[b[i].to])
			{
				in[b[i].to]--;
				if(!in[b[i].to]) 
				{
					if(b[i].to <= n) f[b[i].to] = ++col;
					bj[b[i].to] = 1,p.push(b[i].to);
				}
			}
	}
	for(int i = 1;i <= n;i++) id[f[i]] = i;
	for(int i = 1;i <= n;i++) print(id[i]),pc(' ');
	flush();
	return 0;
}
/*
线段树优化建图，又是学习构造的一天
有很多方式，来一个简单的
你直接点连线段树然后连矿井，有环之类的不好搞
考虑这样，对于矿井建线段树，然后取一个区间
然后对于k_i的那些数，每次相当于去下传标记（因为你(i,i)不能覆盖，你要删掉这一个）
嗯然后就好了 
*/
```
