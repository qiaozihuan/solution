线段树优化 dp 好题！

### 思路

题目中的条件是 $c_i=c_j$（颜色相同）**或** $[l_i,r_i]\cap [l_j,r_j]=\varnothing$（不相交）。

可以先将线段按左端点排序，由于我们只关心颜色和相交情况，故可以设 $dp(r_i,c_i)$ 表示满足「选的线段中右端点最大的线段是 $i$，其右端点为 $r_i$ 颜色为 $c_i$」的权值和的最大值。

或是难以直接处理的，考虑拆成两种情况：必需满足颜色相同、必须满足不相交。

分别对应下面转移转移式中 $\max$ 的后两项：

$$
dp(r_i,c_i)\gets\max\left\{dp(r_i,c_i),\,{\color{red}w_i+\max_{j=1}^{r_i}dp(j,c_i)},\,{\color{blue}w_i+\max_k\max_{j=1}^{l_i-1}dp(j,k)}\right\}
\tag{1}
$$

但这样无法解决包含的情况，所以：

$$
\forall j>r_i,\,dp(j,c_i)\gets dp(j,c_i)+w_i
\tag{2}
$$

注意，$(2)$ 是在 $(1)$ 之前就完成了的。

不难发现 dp 的状态数是比较少的，只有 $O(m)$ 个，可以直接动态开点线段树维护。

$(1)$ 中红色转移、$(2)$ 中的转移都不困难，分别区间查最大值和区间加即可。但是 $(1)$ 中蓝色转移需要两层 $\max$，无法遍历所有颜色，需要记录新增哪些颜色，一一取 $\max$。具体可以看代码。

问：为什么是按左端点排序？能按右端点排序吗？

答：因为左端点排序才能在可接受复杂度内完成蓝色转移，按右端点排序无法实现。

### 代码

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

using std::cin;
typedef long long ll;
constexpr int N=114514,M=N<<2;
int n;
struct inr{int l,r,c,w;};
inline bool operator < (inr u,inr v){return u.l==v.l?u.r<v.r:u.l<v.l;}
// inline bool cmp(inr x,inr y){return x.c==y.c?x.r<y.r:x.c<y.c;}
inr a[N];

template<typename T>
void get_max(T &x,T y){x=std::max(x,y);}

struct node{int ls,rs,max,tag;};
node t[int(2e7)];
int nodecnt;
int new_node(){return ++nodecnt;}
struct sgt // to dp
{
#define now (t[pos])
#define mid ((l+r)>>1)
	int rt;
	// void init(){rt=new_node();}
	void mktag(int pos,int mv){pos&&(now.tag+=mv,now.max+=mv);}
	void pdtag(int pos){(pos&&now.tag)&&(mktag(now.ls,now.tag),mktag(now.rs,now.tag),now.tag=0);}
	void modify(int mp,int mv,int l,int r,int &pos)
	{
		if(!pos)pos=new_node();
		if(l==r)return void(get_max(now.max,mv));
		pdtag(pos);
		if(mp<=mid)modify(mp,mv,l,mid,now.ls);
		else modify(mp,mv,mid+1,r,now.rs);
		now.max=std::max(t[now.ls].max,t[now.rs].max);
	}
	int query(int ql,int qr,int l,int r,int &pos)
	{
		if(qr<ql)return 0;
		if(!pos)pos=new_node();
		if(ql<=l&&r<=qr)return now.max;
		pdtag(pos);
		if(qr<=mid)return query(ql,qr,l,mid,now.ls);
		if(mid<ql)return query(ql,qr,mid+1,r,now.rs);
		return std::max(query(ql,qr,l,mid,now.ls),query(ql,qr,mid+1,r,now.rs));
	}
	void modify(int ml,int mr,int mv,int l,int r,int &pos)
	{
		if(mr<ml)return;
		if(!pos)pos=new_node();
		if(ml<=l&&r<=mr)return mktag(pos,mv);
		pdtag(pos);
		if(ml<=mid)modify(ml,mr,mv,l,mid,now.ls);
		if(mid<mr)modify(ml,mr,mv,mid+1,r,now.rs);
		now.max=std::max(t[now.ls].max,t[now.rs].max);
	}
#undef now
#undef l
#undef r
};
sgt dp[M];
std::vector<int> cs,es,ep[M];

int main()
{
	std::ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cin>>n;
	for(int i=1;i<=n;i++)
	{
		cin>>a[i].l>>a[i].r>>a[i].c>>a[i].w;
		cs.push_back(a[i].c);
		es.push_back(a[i].l);
		es.push_back(a[i].r);
	}
	std::sort(cs.begin(),cs.end());
	cs.resize(std::unique(cs.begin(),cs.end())-cs.begin());
	std::sort(es.begin(),es.end());
	es.resize(std::unique(es.begin(),es.end())-es.begin());
	for(int i=1;i<=n;i++)
	{
		a[i].l=std::lower_bound(es.begin(),es.end(),a[i].l)-es.begin()+1;
		a[i].r=std::lower_bound(es.begin(),es.end(),a[i].r)-es.begin()+1;
		a[i].c=std::lower_bound(cs.begin(),cs.end(),a[i].c)-cs.begin()+1;
		// if(!dp[a[i].c].rt)dp[a[i].c].init();
	}
	std::sort(a+1,a+n+1);
	int ans=0;
	for(int i=1,j=1,pre=0,tmp;i<=n;i++)
	{
		ep[a[i].r].push_back(a[i].c); // 缓存颜色
		for(;j<a[i].l;j++) // 取 max（蓝色）
		{
			for(int c:ep[j])
			{
				get_max(pre,dp[c].query(1,a[i].l-1,1,es.size(),dp[c].rt));
			}
		}
		tmp=std::max(pre,dp[a[i].c].query(1,a[i].r,1,es.size(),dp[a[i].c].rt))+a[i].w;
		get_max(ans,tmp);
		dp[a[i].c].modify(a[i].r,tmp,1,es.size(),dp[a[i].c].rt);
		dp[a[i].c].modify(a[i].r+1,es.size(),a[i].w,1,es.size(),dp[a[i].c].rt);
		get_max(ans,t[dp[a[i].c].rt].max);
	}
	printf("%d",ans);
	return 0;
}
```
