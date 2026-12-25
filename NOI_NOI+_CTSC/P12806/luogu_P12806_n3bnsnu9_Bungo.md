主要思路参考了[这篇题解](https://www.luogu.com.cn/article/gwn5dtp8)。

首先观察题目，由于一个操作总是在前一个操作结束后开始，于是可以很自然联想到按照移动编号当作时刻。先往一根电缆什么时候断考虑，然后假设我们现在已经知道一条电缆什么时候断开应该怎么做。删边不好维护连通性，于是正难则反，考虑按照每条边删去时间从后往前加边，用并查集维护连通性。假如一个询问的两个点 $(x,y)$ 在时刻 $tim$ 联通，那么意味着这两个点自 $tim$ 后就处于断开状态，即答案就是 $tim$ 。询问可以用 vector 同时存在点 $x$ 和 $y$ 上，然后并查集合并时做启发式合并，把挂在两个点上的询问合在一起时看一下是不是由于这条边使得询问两个点联通就可以了。

那么剩下的难点就在于怎么求得一条边什么时候断开。考虑暴力怎么维护，注意到无人机只会改变高度，而一条边断裂的条件是 $\sqrt{(x_1-x_2)^2+(y_1-y_2)^2+(z_1-z_2)^2} > l^2$ ，推一下式子不难得到 $(z_1-z_2)^2 > C$ ，其中 $C$ 是一个对于每一条边无论怎么操作都不变的数。于是我们可以枚举一条边两个端点中的一个的高度 $z_1$ ，那么 $z_2$ 的取值范围不难确定，数学知识告诉我们只要存在 $z_2 < mn$ 或者 $z_2 > mx$ 那么上面这个不等式就会成立（ $mn$ 和 $mx$ 可以解一下一元二次不等式得到），因此我们只用关注一段区间内 $z_2$ 的最大和最小值即可。于是可以通过把 $z_2$ 的历史高度存进以时间为下标的线段树中，再在它上面做线段树二分解决。但注意最好不要用动态开点权值线段树，亲测会空间爆炸，对于每一个节点单独离散化时间然后开一颗满的线段树即可（可能是我实现太烂了...）。

可是还有一个问题，随机选点的做法可能会被菊花图卡飞，因为可能一直选择菊花中心，那么只要让菊花中心更改次数非常多即可。为了得到一个优雅的时间复杂度我们可以再次考虑启发式的思路，如果我们对于每条边选择其修改次数较少的一端作为枚举点，在另一个上做线段树二分，这个时候时间复杂度就降到了严格的 $O(k \log k)$ 。

这个时候就要引入平面图的性质来证明了，已知平面图总有至少一个度数 $\leq 5$ 的点，且删去这个点后还是一定会有至少一个度数 $\leq 5$ 的点
，直到删完为止。那么我们可以模拟这个删点过程，每次选择一个度数 $\leq 5$ 的点删去，并把和它相连的边也删去，并把这些边定一个方向，指向被删去的那个点 。然后对于每条边由于我们是找移动次数最小的那个端点枚举，所以一条边的枚举次数一定小于等于它指向那个点的移动次数，我们不妨设一条边所指向的那个点的移动次数就是整条边的所需的枚举次数，我们设一个点 $i$ 的改动次数为 $K_i$ ，而一个点最多只会被五条边所指向，那么总的枚举次数一定 $ \leq \sum_{i=1}^{n} 5K_i = 5K$ ，再乘上线段树二分的 $\log k$ ，总的时间复杂度就是 $O(k \log k)$ ，非常优雅。上文所提到的那篇题解的时间复杂度证明好像有些问题，严谨证明还是需要用到平面图的性质。

于是这道题就做完了，总体时间复杂度是 $O(k \log k + q \log q + m \log m)$ 。代码如下，注意一下乘法溢出和开根精度问题，还是挺难写的（码风还请轻点喷...）。

```cpp
#include<bits/stdc++.h>
using namespace std;
struct A
{
	int x,y;
}a[1800000];
struct E
{
	int x,y,v,tim;
	bool operator <(const E &h)const{
		return tim>h.tim;
	}
}e[1800000];
struct Q
{
	int x,k;
}q[1800000];
struct TREE
{
	int l,r;
	long long mx=-1e18,mn=1e18;
}t[30500000];
int tmp;
struct T
{
	int rt;
	void pushup(int rt)
	{
		t[rt].mn=min(t[t[rt].l].mn,t[t[rt].r].mn);
		t[rt].mx=max(t[t[rt].l].mx,t[t[rt].r].mx);
	}
	void build(int &rt,int l,int r)
	{
		if(!rt) rt=++tmp;
		if(l==r)
		{
			return ;
		}
		int mid=(l+r)>>1;
		build(t[rt].l,l,mid);
		build(t[rt].r,mid+1,r);
	}
	void update(int rt,int l,int r,int x,long long v)
	{
		if(l>x||r<x) return ;
		if(l==r)
		{
			t[rt].mn=min(t[rt].mn,v);
			t[rt].mx=max(t[rt].mx,v);
			return ;
		}
		int mid=(l+r)>>1;
		update(t[rt].l,l,mid,x,v);
		update(t[rt].r,mid+1,r,x,v);
		pushup(rt); 
	}
	int find(int rt,int l,int r,int hl,int hr,long long mn,long long mx)
	{
		if(!rt) return 1e9;
		if(l>hr||r<hl) return 1e9;
		if(hl>hr) return 1e9;
		int mid=(l+r)>>1;
		if(hl<=l&&r<=hr)
		{
			if(t[rt].mn>=mn&&t[rt].mx<=mx)
			{
				return 1e9;
			}
			if(l==r)
			{
				return l;
			}
			int res=find(t[rt].l,l,mid,hl,hr,mn,mx);
			if(res==1e9) res=find(t[rt].r,mid+1,r,hl,hr,mn,mx);
			return res;
		}
		int res=find(t[rt].l,l,mid,hl,hr,mn,mx);
		if(res==1e9) res=find(t[rt].r,mid+1,r,hl,hr,mn,mx);
		return res;
	}
}tr[1800000];
long long h[1800000];
struct S
{
	int tim;
	long long h;
	bool operator < (const S& z)const{
		return tim<z.tim;
	}
};
struct ANS
{
	int x,y,id;
};
int ans[1800000];
vector<S> hz[1800000];
int fa[1800000];
int find(int x)
{
	if(fa[x]==x) return x;
	return fa[x]=find(fa[x]);
}
vector<ANS> s[1800000];
long long isqrt(long long x)
{
    if(x<0) return -1;
    long long lo=0,hi=(long long)sqrtl((long double)x)+2;
    while(lo<hi)
	{
        long long mid=lo+(hi-lo+1)/2;
        if((__int128)mid*mid<=x) lo=mid;
        else hi=mid-1;
    }
    return lo;
}
long long compute_goal(int i) {
    long long v=e[i].v;
    long long dx=(long long)a[e[i].x].x-a[e[i].y].x;
    long long dy=(long long)a[e[i].x].y-a[e[i].y].y;
    long long val=v*v-dx*dx-dy*dy;
    return isqrt(val);
}
void sol()
{
	for(int i=0;i<=tmp;i++)
	t[i].mx=-1e18,t[i].mn=1e18,t[i].l=t[i].r=0; 
	tmp=0;
	int n;
	scanf("%d",&n);
	for(int i=1;i<=n;i++)
	{
		fa[i]=i;
		h[i]=0;
		tr[i].rt=0;
		hz[i].clear();
		s[i].clear();
		hz[i].push_back({0,0});
		scanf("%d%d",&a[i].x,&a[i].y);
	}
	int m;
	scanf("%d",&m);
	for(int i=1;i<=m;i++)
	{
		int x,y,v;
		scanf("%d%d%d",&e[i].x,&e[i].y,&e[i].v);
	}
	int Q;
	scanf("%d",&Q);
	for(int i=1;i<=Q;i++)
	{
		scanf("%d%d",&q[i].x,&q[i].k);
		h[q[i].x]+=q[i].k;
		hz[q[i].x].push_back({i,h[q[i].x]});
	}
	for(int i=1;i<=n;i++)
	{
		tr[i].build(tr[i].rt,0,hz[i].size());
		for(int j=0;j<hz[i].size();j++)
		{
			S cur=hz[i][j];
			tr[i].update(tr[i].rt,0,hz[i].size(),j,cur.h);
		}
	}
	int Q2;
	scanf("%d",&Q2);
	for(int i=1;i<=Q2;i++)
	{
		int x,y;
		scanf("%d%d",&x,&y);
		ans[i]=-1;
		s[x].push_back({x,y,i});
		s[y].push_back({x,y,i});
	}
	for(int i=1;i<=m;i++)
	{
		if(hz[e[i].x].size()>hz[e[i].y].size()) swap(e[i].x,e[i].y);
		e[i].tim=Q+1;
		for(int j=0;j<hz[e[i].x].size();j++)
		{
			S cur=hz[e[i].x][j];
			int pl=cur.tim,pr;
			if(j==hz[e[i].x].size()-1) pr=Q;
			else pr=hz[e[i].x][j+1].tim-1;
			int goal=compute_goal(i);
			auto it1=upper_bound(hz[e[i].y].begin(),hz[e[i].y].end(),S{pl,0});
			--it1;
			pl=it1-hz[e[i].y].begin();
			auto it2=upper_bound(hz[e[i].y].begin(),hz[e[i].y].end(),S{pr,0});
			--it2;
			pr=it2-hz[e[i].y].begin();
			int sk=tr[e[i].y].find(tr[e[i].y].rt,0,hz[e[i].y].size(),pl,pr,cur.h-goal,cur.h+goal);
			if(sk<hz[e[i].y].size())
			e[i].tim=min(e[i].tim,max(cur.tim,hz[e[i].y][sk].tim));
		}
	}
	sort(e+1,e+1+m);
	for(int i=1;i<=m;i++)
	{
		int fx=find(e[i].x),fy=find(e[i].y);
		if(fx==fy) continue;
		if(s[fx].size()>s[fy].size()) swap(fx,fy);
		fa[fx]=fy;
		for(const auto& cur:s[fx])
		{
			if(ans[cur.id]!=-1) continue;
			if(find(cur.x)==find(cur.y)) ans[cur.id]=e[i].tim; 
			else s[fy].push_back(cur);
		}
		s[fx].clear();
	}
	for(int i=1;i<=Q2;i++)
	{
		if(ans[i]>Q) printf("-1\n");
		else
		printf("%d\n",ans[i]);
	}
}
signed main()
{
	int T;
	scanf("%d",&T);
	while(T--)
	{
		sol();
	}
}
```
