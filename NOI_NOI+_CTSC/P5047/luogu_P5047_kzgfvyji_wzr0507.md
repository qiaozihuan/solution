科技 $2$ 目前的唯一非二离莫队做法还跑得飞快直接跑进 $400$ms。最优解了。

先转成排列先，然后~来搬一下我科技 $1$ 的题解~讲解一下怎么值域分块。公式写的不是很好将就着看吧。下文说是反转坐标轴实际上就是值域分块。

首先我们要求的是 $\{(a_i,a_j)|(i<{j}\land{a_i>{a_j}})\}$ 的对数。预处理 $ans_j=\{(a_i,a_j)|(i<{j}\land{a_i>{a_j}})\}$，然后把区间 $(l,r)$ 的答案拆分为 $$ans=\sum_{i=l}^rans_i-\{(a_i,a_j)|(i<l\land{l\le{j}}\land{j\le{r}}\land{a_i>{a_j}})\}$$。

然后交换坐标轴（同理 $a_i$ 重新定义为交换后的原数组），我们发现那个式子变成了求 $\{(a_i,a_j)|(a_j<l\land{l\le{a_i}}\land{a_i\le{r}}\land{i<j})\}$！此时重要的性质有两个，一是我们直接把散块给干没了，二是我们此时只要满足上面那个条件就自动保证 $a_i>a_j$。所以只要考虑整块对整块和整块内部两种情况。

考虑整块对整块。对每个块开一个离散化数组，按照整块一个一个块扫描。离散化后 $x$ 对应的下标就是块内小于 $x$ 的个数，利用这一原理处理出前 $i$ 个块介于 $l,r$ 之间的数量乘上当前块小于 $l$ 的数量即可。

考虑整块内部。注意到二元组 $(a_i,a_j)$ 会对所有满足 
$\{(l-1,r)|l-1\le{a_j}\land{a_j<r}\land{r\le{a_i}}\}$ 二元组 $(l-1,r)$ 造成贡献。然后把这个贡献做一遍二维前缀和预处理出来即可，查询时查表就行。

这样在线分块是线性空间的。使用科技离线逐块扫描，做到线性空间。

为了卡常数尽量少排序，将快排换为鸡排，写压位树状数组。并且对查询按 $l$ 排序使得连续访问。尽可能给离散化数组开成 uint16_t。二维前缀和可以按行，列扫两次这样三次运算降低到了两次。同时只对 $l<r$ 进行，卡掉一半常数。

给出没怎么卡 $n\log{n}$ 常数的代码。懒得卡，也没什么意义。有兴趣的可以写个飞快的排序来踩我。[记录](https://www.luogu.com.cn/record/282662126)。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int B=511;
#define ll long long
int n,m,a[100010],p[100010];
uint16_t mp[100010];
uint16_t pre[B+5][B+5];
int ds[B+5];
struct que
{
    int l,r,id;
    int cnt=0;
    ll ans;
}qu[100010];
void update(int x)
{
    while(x<=B)
	ds[x]++,x+=x&(-x);
}
int query(int x)
{
    int ans=0;
    while(x)
	ans+=ds[x],x-=x&(-x);
    return ans;
}
void init(int id)
{
	const int l=max(1,id*B),r=min(n,(id+1)*B-1);
	int b[B+5];
	b[0]=0;
	for(int i=l;i<=r;i++)
	b[i-l+1]=p[i];
	b[r-l+2]=n+1;
	sort(b+1,b+(r-l+1)+1);
	for(int i=0;i<=r-l+1;i++)
	{
		for(int j=b[i];j<b[i+1];j++)
		mp[j]=i;
	}
	for(int i=l;i<=r;i++)
	a[i]=mp[p[i]];
	memset(ds,0,sizeof ds);
    for(int i=r;i>=l;i--)
    update(a[i]),pre[a[i]][a[i]]-=query(a[i]-1);
	for(int i=l;i<=r;i++)
	b[a[i]]=i-l;
	const int lim=r-l+1;
	for(int i=1;i<=lim;i++)
	{
		for(int j=i+1;j<=lim;j++)
		pre[i][j]=(b[j]<b[i]);
		for(int j=i;j<=lim;j++)
		pre[i][j]+=pre[i-1][j];
	}
	for(int i=1;i<=lim;i++)
	{
		pre[i][i]+=pre[i-1][i-1];
		for(int j=i+1;j<=lim;j++)
		pre[i][j]+=pre[i][j-1];
	}
    for(int i=1;i<=m;i++)
    {
    	const int y=mp[qu[i].r],x=mp[qu[i].l];
    	qu[i].ans-=x*qu[i].cnt+pre[x][y];
    	qu[i].cnt+=y-x;
	}
	return;
}
#define ull unsigned long long
struct BIT
{
    int s[(100005>>6)+5];
    ull b[(100005>>6)+5];
    ull ini[100];
    void init()
    {
    	for(int i=0;i<64;i++)
    	ini[i]=(i==63?0:(1ull<<(i+1)))-1;
	}
    inline void update(int i)
	{
        b[i>>6]|=1ull<<(i&63),i>>=6,i++;
        while(i<=(n>>6))
		++s[i],i+=i&(-i);
    }
    inline int query(int i)
	{
        int res=__builtin_popcountll(b[i>>6]&ini[i&63]);
        i>>=6;
        while(i)
		res+=s[i],i-=i&(-i);
        return res;
    }
}tr;
ll pr[100010];
uint8_t buf[1<<20],*p1,*p2;
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<20,stdin)),*p1++)
inline int rd()
{
    int k=0,c=gc();
	for (;!isdigit(c);c=gc());
	for(;isdigit(c);c=gc())k=k*10+(c^48);
	return k;
}
struct func
{
    int x,id;
}O[100010];
inline bool CMP(func x,func y)
{
    if(x.x!=y.x)
    {
        return x.x<y.x;
    }
    return x.id<y.id;
}
void F()
{
    for(int i=1;i<=n;i++)
    {
        O[i].x=p[i];
        O[i].id=i;
    }
    sort(O+1,O+n+1,CMP);
    for(int i=1;i<=n;i++)
    p[O[i].id]=i;
    return;
}
bool chk(que x,que y)
{
	return x.l<y.l;
}
int ne[100010],h[100010];
que Q[100010];
int main()
{
    ios::sync_with_stdio(false);
    cout.tie(0);
    tr.init();
    memset(h,-1,sizeof h);
	n=rd();
    m=rd();
	for(int i=1;i<=n;i++)
	p[i]=rd();
    F();
    for(int i=1;i<=n;i++)
	tr.update(p[i]),pr[i]=i-tr.query(p[i]);
	for(int i=1;i<=n;i++)
	pr[i]+=pr[i-1];
	for(int i=1;i<=n;i++)
	a[p[i]]=i;
	for(int i=1;i<=n;i++)
	p[i]=a[i];
	ll ans=0,l,r;
	for(int i=1;i<=m;i++)
	{
		l=rd(),r=rd();
        l--;
        qu[i].l=l;
        qu[i].r=r;
        qu[i].id=i;
		qu[i].ans=pr[r]-pr[l];
	}
	for(int i=1;i<=m;i++)
	ne[i]=h[qu[i].l],h[qu[i].l]=i;
	int xx=0;
	for(int i=0;i<=n;i++)
	{
		for(int j=h[i];j!=-1;j=ne[j])
		Q[++xx]=qu[j];
	}
	memcpy(qu,Q,sizeof qu);
	for(int i=0;i<=n/B;i++) 
    init(i);
    for(int i=1;i<=n;i++)
    a[qu[i].id]=i;
    for(int i=1;i<=m;i++)
    cout<<qu[a[i]].ans<<'\n';
	return 0;
}
```
