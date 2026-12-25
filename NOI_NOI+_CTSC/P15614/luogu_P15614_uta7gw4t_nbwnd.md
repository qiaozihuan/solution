### P15614 [ICPC 2021 Jakarta R] Happy Travelling

转移式显然是：

$$
f_{i}=\max_{j} f_{j}-\lfloor
\frac{i-j}{K} \rfloor D+H_i
$$

考虑处理一下向下取整这个东西，不妨令为 $i'=i\bmod K$，然后重新排列一下，但转移顺序不变。

考虑 $j\to i$ 的情况：

1. $j'>i'$ 那么显然的是 $\lfloor
   \frac{i-j}{K} \rfloor = \lfloor\frac{i}{K}\rfloor-\lfloor\frac{j}{K}\rfloor-1$
2. $j'\le i'$ 那么显然的是 $\lfloor
   \frac{i-j}{K} \rfloor = \lfloor\frac{i}{K}\rfloor-\lfloor\frac{j}{K}\rfloor$

直接开一棵线段树，依据 $i'$ 重新排列每个点的位置，维护一个优先队列，用于处理一个点什么时候该弹出，然后查两边的最优答案，最后合并即可。

:::info[Code]
```cpp
const int N=1e6+15;
const int inf=1e18;

struct segment_tree
{
	int maxloc;
	int maxx;
}t[N<<2];
priority_queue<pair<int,int>,vector<pair<int,int>>,greater<pair<int,int>>> q;
int val[N];
int f[N];
int ne[N];
int n,K,D;
pair<int,int> stk[N];
int top;
int loc[N],last[N];

void push_up(int k)
{
	if(t[lson].maxx>=t[rson].maxx)
		t[k]=t[lson];
	else t[k]=t[rson];
}

void build(int k,int l,int r)
{
	if(l==r)
	{
		t[k].maxx=-inf;
		t[k].maxloc=l;
		return;
	}
	int mid=(l+r)>>1;
	build(lson,l,mid);
	build(rson,mid+1,r);
	push_up(k);
}

void update(int k,int l,int r,int loc,int x)
{
	if(l==r)
	{
		t[k].maxx=x;
		return;
	}
	int mid=(l+r)>>1;
	if(loc<=mid) update(lson,l,mid,loc,x);
	else update(rson,mid+1,r,loc,x);
	push_up(k);
}

segment_tree query(int k,int l,int r,int ln,int rn)
{
	if(ln>rn) return {-inf,-inf};
	if(ln<=l&&r<=rn)
	{
		return t[k];
	}
	int mid=(l+r)>>1;
	if(rn<=mid) return query(lson,l,mid,ln,rn);
	else if(ln>mid) return query(rson,mid+1,r,ln,rn);
	else 
	{
		segment_tree resl=query(lson,l,mid,ln,rn);
		segment_tree resr=query(rson,mid+1,r,ln,rn);
		if(resl.maxx>=resr.maxx) return resl;
		else return resr;
	}
}

void solve()
{
	cin>>n>>K>>D;
	for(int i=1;i<=n;i++) cin>>val[i];
	build(1,1,n);
	for(int i=1;i<n;i++) 
		cin>>ne[i],q.push({i+ne[i],i});
	for(int i=1;i<=n;i++)
		stk[++top]={i%K,i};
	sort(stk+1,stk+top+1);
	int suf=n+1;
	for(int i=n;i>=1;i--)
	{
		loc[stk[i].second]=i;
		last[stk[i].second]=suf;
		if(stk[i].first!=stk[i-1].first)
			suf=i;
	}
	f[1]=val[1];
	update(1,1,n,loc[1],f[1]+1/K*D);
	for(int i=2;i<=n;i++)
	{
		int resl=query(1,1,n,1,last[i]-1).maxx;
		int resr=query(1,1,n,last[i],n).maxx+D;
		if(resl<=resr) f[i]=resr+val[i]-i/K*D;
		else f[i]=resl+val[i]-i/K*D;
		update(1,1,n,loc[i],f[i]+i/K*D);
		while(!q.empty()&&q.top().first<=i)
		{
			update(1,1,n,loc[q.top().second],-inf);
			q.pop();
		}
	}
	cout<<f[n]<<endl;
}
```
:::
