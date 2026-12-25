### P13842 篱莘龙

首先考虑全是 $a<b$ 的情况。

注这里为了行文方便，令 $a_i,b_i$ 指 $a>b$ 的情况，
令 $a_j,b_j$ 指 $a<b$ 的情况。

一种比较显然的暴力是枚举 $limit$ 加入 $a\le limit,b\ge limit$ 的线段。

然后你考虑优化这个暴力，不就是线段树的区间加和区间 $\max$ 吗？

然后考虑 $b<a$ 的情况，不难发现只会有一个 $b<a$ 被加入答案，考虑维护这个东西。

我们继续发掘性质，考虑如果 $[b_i,a_i]$ 这个区间与其他的 $[a_j,b_j]$ 区间是相交，而非包含，显然我们只能保留其中一个，那么考虑删除 $[b_i,a_i]$ 是不劣的。

注意到这里的包含是指 $[a_j,b_j]$ 包含 $[b_i,a_i]$ 这种情况，如果不是这种包含，那么显然也是不合法的，此时去除 $[b_i,a_i]$ 这个区间同样不劣。

那么我们现在变为处理是否包含了，我们考虑区间 $[b_i,a_i]$ 是不是内部只要没有 $b_j/a_j$ 的点就行了，我们考虑把区间变为两个端点，直接放进去。

判断是否合法就是看区间权值是否不为 $0$ 了。

然而这个是不好维护删除操作的。

我们考虑切换方法，我们现在只考虑 $[b_i,a_i]$ 右端点，考虑对于 $[a_j,b_j]$ 的区间打上一个 $tag$，即区间 $tag$ 对 $b_j$ 取 $\min$，然后我们判断一个 $[b_i,a_i]$ 能不能计入答案就看是否 $a_i<tag_{b_i}$ 但是你发现这个东西是不全面的，他会漏掉一种相交的情况，即与右端点 $a_i$ 相交的情况，但是，我们考虑将贡献加到右端点上，欸，我们的贡献就不会算到这个区间里取，我们也就不难维护这个东西了。

然后我们要考虑删除线段，其实也是容易的，每一次提取 $[b_i,a_i]$ 这些区间中右端点被包含在当前加入区间 $[a_j,b_j]$ 中最大的 $a_i$ 即可，判断方法同理，如果不合法直接删贡献和标记直到全合法为止。

最后总结一下，你只需要维护全局最值，区间 $b_j$ 的 $tag$ 最小值，区间加，区间 $tag$，单点加贡献，以及打上 $a_i$ 的 $tag$，以及查找最大的 $a_i$ 的 $tag$ 即可。

输入输出量有点大，建议快读快写。

::::info[Code]
```cpp
struct segment_tree
{
	int maxx;
	int lazy;
	int val,loc;
	int minn;
}t[N<<2];
int a[N],b[N];
int stk1[N],top1;
int stk2[N],top2;
int n;

void push_up(int k)
{
	t[k].maxx=max(t[lson].maxx,t[rson].maxx);
	t[k].val=max(t[lson].val,t[rson].val);
	if(t[k].val==t[lson].val) t[k].loc=t[lson].loc;
	else t[k].loc=t[rson].loc;
}

void push_down(int k)
{
	if(!t[k].lazy) return;
	t[lson].lazy+=t[k].lazy;
	t[rson].lazy+=t[k].lazy;
	t[lson].maxx+=t[k].lazy;
	t[rson].maxx+=t[k].lazy;
	t[k].lazy=0;
}

void build(int k,int l,int r)
{
	t[k].minn=n<<1|1;
	if(l==r)
	{
		t[k].loc=l;
		return;
	}
	int mid=(l+r)>>1;
	build(lson,l,mid);
	build(rson,mid+1,r);
	push_up(k);
}

void update1(int k,int l,int r,int ln,int rn,int x)
{
	if(ln<=l&&r<=rn)
	{
		t[k].lazy+=x;
		t[k].maxx+=x;
		t[k].minn=min(t[k].minn,rn);
		return;
	}
	push_down(k);
	int mid=(l+r)>>1;
	if(rn<=mid) update1(lson,l,mid,ln,rn,x);
	else if(ln>mid) update1(rson,mid+1,r,ln,rn,x);
	else update1(lson,l,mid,ln,rn,x),update1(rson,mid+1,r,ln,rn,x);
	push_up(k);
}

int query_min(int k,int l,int r,int loc)
{
	if(l==r) return t[k].minn;
	push_down(k);
	int mid=(l+r)>>1;
	if(loc<=mid) return min(t[k].minn,query_min(lson,l,mid,loc));
	else return min(t[k].minn,query_min(rson,mid+1,r,loc));
}

void update2(int k,int l,int r,int loc,int x)
{
	if(l==r)
	{
		t[k].maxx++;
		t[k].val=x;
		return;
	}
	push_down(k);
	int mid=(l+r)>>1;
	if(loc<=mid) update2(lson,l,mid,loc,x);
	else update2(rson,mid+1,r,loc,x);
	push_up(k);
}

pair<int,int> query_max(int k,int l,int r,int ln,int rn)
{
	if(ln<=l&&r<=rn) return {t[k].val,t[k].loc};
	int mid=(l+r)>>1;
	push_down(k);
	if(rn<=mid) return query_max(lson,l,mid,ln,rn);
	else if(ln>mid) return query_max(rson,mid+1,r,ln,rn);
	else return max(query_max(lson,l,mid,ln,rn),query_max(rson,mid+1,r,ln,rn));
}

void update3(int k,int l,int r,int loc)
{
	if(l==r)
	{
		t[k].val=0;
		t[k].maxx--;
		return;
	}
	push_down(k);
	int mid=(l+r)>>1;
	if(loc<=mid) update3(lson,l,mid,loc);
	else update3(rson,mid+1,r,loc);
	push_up(k);
}

void solve()
{
	cin>>n;
	build(1,1,n<<1);
	int a,b;
	for(int i=1;i<=n;i++)
	{
		cin>>a>>b;
		if(a<b)
		{
			update1(1,1,n<<1,a,b,1);
			while(1)
			{
				pair<int,int> res=query_max(1,1,n<<1,a,b);
				if(res.first<b) break;
				update3(1,1,n<<1,res.second);
			}
		}
		else
		{
			if(a<query_min(1,1,n<<1,b))
				update2(1,1,n<<1,b,a);
		}
		cout<<t[1].maxx<<endl;
	}
}

```
::::
