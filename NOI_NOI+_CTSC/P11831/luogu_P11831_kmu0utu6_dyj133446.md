时间较大，空间较大，考虑 bitset。

先对于每个点求出其能到达的点，可以用 bitset 做到 $O(\frac{nm}{w})$ 的复杂度。

考虑询问，我们对 $a,b$ 分别开线段树，线段树每个节点存 dag 上哪些点 $a_i$（或 $b_i$）在该节点代表的区间内，用 bitset 存，先区间查询 $a_i$ 在 $[l,r]$ 区间内的点，再在 $b_i$ 的线段树上二分，找到 $b_i$ 最大的符合前面要求的点，暴力建线段树复杂度 $O(\frac{qn\log n}{w})$。

考虑到当线段树节点区间长度较小时，可以暴力枚举查询，没有必要用 bitset，所以当区间长度 $len<=\frac{n}{w}$ 时暴力查询即可，复杂度 $O(\frac{qn\log w}{w})$，总时间复杂度 $O(\frac{nm+qn\log w}{w})$，可以通过。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
int c,tt,n,m,q,len,rd[N],a[N],b[N],pos1[N],pos2[N];
bitset<N>S[N],t[2][2500],T;
vector<int>e[N];
void build(int x,int l,int r)
{
	t[0][x].reset(),t[1][x].reset();
	for(int i=l;i<=r;i++)t[0][x].set(pos1[i]),t[1][x].set(pos2[i]);
	if(r-l+1<=len)return;
	int mid=(l+r)/2;
	build(x<<1,l,mid),build(x<<1|1,mid+1,r);
}
void change(int op,int x,int L,int R,int pos,int p,int val)
{
	t[op][x].set(p,val);
	if(R-L+1<=len)return;
	int mid=(L+R)/2;
	if(pos<=mid)change(op,x<<1,L,mid,pos,p,val);
	else change(op,x<<1|1,mid+1,R,pos,p,val);
}
bitset<N>solve(int x,int L,int R,int l,int r)
{
	if(L>=l&&R<=r)return t[0][x];
	if(min(R,r)-max(L,l)+1<=len)
	{
		bitset<N>a;
		for(int i=max(L,l);i<=min(R,r);i++)a.set(pos1[i]);
		return a;
	}
	int mid=(L+R)/2;
	if(r<=mid)return solve(x<<1,L,mid,l,r);
	if(l>mid)return solve(x<<1|1,mid+1,R,l,r);
	return solve(x<<1,L,mid,l,r)|solve(x<<1|1,mid+1,R,l,r);
}
int solve(int x,int l,int r)
{
	if(r-l+1<=len)
	{
		for(int i=r;i>=l;i--)if(T[pos2[i]]==1)return i;
	}
	int mid=(l+r)/2;
	if((T&t[1][x<<1|1]).any())return solve(x<<1|1,mid+1,r);
	return solve(x<<1,l,mid);
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>c>>tt;
	while(tt--)
	{
		cin>>n>>m>>q,len=max(1,n/64);
		for(int i=1;i<=n;i++)e[i].clear(),rd[i]=0;
		for(int i=1;i<=m;i++)
		{
			int x,y;
			cin>>x>>y;
			e[y].emplace_back(x),rd[x]++;
		}
		for(int i=1;i<=n;i++)cin>>a[i],pos1[a[i]]=i;
		for(int i=1;i<=n;i++)cin>>b[i],pos2[b[i]]=i;
		queue<int>Q;
		for(int i=1;i<=n;i++)S[i].reset(),S[i].set(i);
		for(int i=1;i<=n;i++)if(!rd[i])Q.emplace(i);
		while(!Q.empty())
		{
			int x=Q.front();Q.pop();
			for(auto y:e[x])
			{
				rd[y]--,S[y]|=S[x];
				if(!rd[y])Q.emplace(y);
			}
		}
		build(1,1,n);
		while(q--)
		{
			int op,x,y,z;
			cin>>op>>x>>y;
			if(op==1)
			{
				change(0,1,1,n,a[x],x,0),change(0,1,1,n,a[y],y,0);
				swap(a[x],a[y]),pos1[a[x]]=x,pos1[a[y]]=y;
				change(0,1,1,n,a[x],x,1),change(0,1,1,n,a[y],y,1);
			}
			if(op==2)
			{
				change(1,1,1,n,b[x],x,0),change(1,1,1,n,b[y],y,0);
				swap(b[x],b[y]),pos2[b[x]]=x,pos2[b[y]]=y;
				change(1,1,1,n,b[x],x,1),change(1,1,1,n,b[y],y,1);
			}
			if(op==3)
			{
				cin>>z;
				T=S[x]&solve(1,1,n,y,z);
				if(!T.count())cout<<"0\n";
				else cout<<solve(1,1,n)<<'\n';
			}
		}
	}
	return 0;
}

```
