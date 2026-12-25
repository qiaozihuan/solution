## 题意
给定一个长度为 $n$ 的序列 $p$，定义一个区间 $[l,r]$ 的权值如下：
- 若 $i\in[l,r]$，则汉诺塔的第 $p_i$ 根柱子上有一个大小为 $i$ 的圆环，将所有圆环移动到第 $1$ 根柱子的最小移动次数即为这个区间的权值。

你需要维护如下两个操作：
- 单点修改。
- 查询区间 $[l,r]$ 的权值。
## 做法
先考虑正着做，发现将所有圆环移动到 $1$ 有点难做，考虑转换。显然将所有圆环移动到 $1$ 等价于将一个位于 $1$ 的完整汉诺塔的所有圆环移动到对应位置。

先考虑暴力怎么写。贪心地想，从大到小枚举圆环并将它们移动到对应位置显然是最优的，考虑计算这次移动的贡献。设这个圆环是第 $i$ 小的圆环（目标位置为 $p_x$），所处位置为 $pos$，若 $p_x=pos$ 则显然不需要管它，否则就将 $1\sim i-1$ 的汉诺塔移动到除 $p_x$ 和 $pos$ 的那个柱子（该柱子即为新的 $pos$），将第 $i$ 小的圆环移动到 $p_x$。可知这个圆环贡献为 $2^i$。按照这个我们就可以得到 $O(nq)$ 的暴力。

考虑优化这个东西，由于一个位置 $i$ 的贡献只与到 $l$ 的距离和处理到 $i$ 时汉诺塔的位置有关，同时汉诺塔的位置只有 $3$ 种，故考虑用线段树维护。具体的，对于每个节点，维护 $sum_{1/2/3}$ 表示答案，$pos_{1/2/3}$ 表示从汉诺塔初始在 $1/2/3$，放完这个区间的数后汉诺塔所处的位置。合并是简单的。

时间复杂度 $O(q\log n)$。
## 代码
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5+5,mod=998244353;
int pw[N];
struct data1{int len,sum[3],pos[3];};
data1 operator+(const data1&ls,const data1&rs)
{
	data1 u;u.len=ls.len+rs.len;
	for(int i:{0,1,2})
	{
		int pos=rs.pos[i];
		u.sum[i]=(ls.sum[pos]+rs.sum[i]*pw[ls.len])%mod;
		u.pos[i]=ls.pos[pos];
	}
	return u;
}
#define ls (u<<1)
#define rs (u<<1|1)
class SegmentTree
{
	private:
		data1 node[N<<2];
		void modify(int u,int k)
		{
			node[u].len=1,k--;
			for(int i:{0,1,2})
			{
				if(k==i)node[u].pos[i]=i,node[u].sum[i]=0;
				else
				{
					int tmp,mn=min(i,k),mx=max(i,k);
					if(mn==0&&mx==1)tmp=2;
					if(mn==0&&mx==2)tmp=1;
					if(mn==1&&mx==2)tmp=0;
					node[u].sum[i]=1,node[u].pos[i]=tmp;
				}
			}
		}
		void PushUp(int u){node[u]=node[ls]+node[rs];}
	public:
		void init(int u,int l,int r,int*a)
		{
			if(l==r){modify(u,a[l]);return;}
			int mid=(l+r)>>1;
			init(ls,l,mid,a),init(rs,mid+1,r,a);
			PushUp(u);
		}
		void update(int u,int l,int r,int x,int k)
		{
			if(l==r){modify(u,k);return;}
			int mid=(l+r)>>1;
			if(x<=mid)update(ls,l,mid,x,k);
			else update(rs,mid+1,r,x,k);
			PushUp(u);
		}
		data1 query(int u,int l,int r,int x,int y)
		{
			if(x<=l&&r<=y)return node[u];
			int mid=(l+r)>>1;
			if(y<=mid)return query(ls,l,mid,x,y);
			if(x>mid)return query(rs,mid+1,r,x,y);
			return query(ls,l,mid,x,y)+query(rs,mid+1,r,x,y);
		}
}tr;
#undef ls
#undef rs
int a[N];
signed main()
{
	cin.tie(0)->sync_with_stdio(0);
	pw[0]=1;
	for(int i=1;i<N;i++)pw[i]=pw[i-1]*2%mod;
	int n,q;cin>>n>>q;
	for(int i=1;i<=n;i++)cin>>a[i];
	tr.init(1,1,n,a);
	for(int x,y;q;q--)
	{
		char op;cin>>op>>x>>y;
		if(op=='s')cout<<tr.query(1,1,n,x,y).sum[0]<<'\n';
		else tr.update(1,1,n,x,y);
	}
	return 0;
}
```
