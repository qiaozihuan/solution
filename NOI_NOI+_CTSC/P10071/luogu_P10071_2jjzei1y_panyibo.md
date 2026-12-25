# 题意

Alice 有一些长度为 $i$ 数量为 $a_i$ 的小木棒，同时给出 $q$ 个询问，每次将长度为 $l$ 的小木棒的数量变化 $d$ 个，问最多能拼成多少个等腰三角形。

# 思路

假设我们钦定要组成 $k$ 个等腰三角形，由于腰越长越好，底越短越好，可以贪心的凑出最大的若干对腰。检查是否合法是一个二分图匹配状物，这个匹配的模型是，一对长度为 $l$ 的腰，底边要 $\le 2 \times l - 1$ ，可以贪心，第 $r$ 短的腰匹配第 $r$ 短的底，故能匹配上的充要条件就是，每个前缀都够用，形式化的说：

- 令 $a_x$ 表示长度 $x$ 的腰选了几对，$b_x$ 表示长度为 $x$ 的腰总共能选出多少个合法的底，则对于所有 $x$ 有 $a_x < b_x$。

考虑这样一个过程：先不管是否合法，配出最多的腰，然后拆散一些腰作为底使其合法。

我们需要能维护区间最值区间修改的数据结构去维护 $a_x - b_x$ 的最大值，算法的瓶颈所在。

拆散一对腰会使一个后缀的 $a_x - b_x$ 减去 $a_x - b_x$（$a_x$ 减去 $3$，$b_x$ 加上 $2$），你需要把所有数变到 $0$ 及以下，只需要从前往后拆，容易发现无论如何拆 $\lceil \frac{\max (a_x,b_x)} {3} \rceil$ 次就行。

# 核心代码


```cpp
void solve()
{
	cin>>n>>q;
	int s=0;
	for(int i=1;i<=n;i++) cin>>a[i],update(1,1,n,i,n,a[i]/2),update(1,1,n,i/2+1,n,-(a[i]%2)),s+=a[i]/2;
	while(q--)
	{
		int x,y;
		cin>>x>>y;
		update(1,1,n,x,n,-(a[x]/2)),update(1,1,n,x/2+1,n,(a[x]%2)),s-=a[x]/2;
		a[x]+=y;
		update(1,1,n,x,n,a[x]/2),update(1,1,n,x/2+1,n,-(a[x]%2)),s+=a[x]/2;
		cout<<s-(max(0LL,t[1])+2)/3<<"\n";
		
	 } 
}
```
# 如何实现区间操作

显然的，可以用线段树去维护。本题中大多数题解使用了线段树，但是注意到本题的数据范围仅有          $2\times10^5$，我们可以考虑使用分块，时间复杂度为 $O(Q\times \sqrt{N})$，可以勉强通过本题的数据，使用分块时注意好对块长的处理，本人亲测，使用块长 $B= \sqrt {N\times5/8}$ 时跑的最快。
## 代码1
暴力维护分块

![](https://cdn.luogu.com.cn/upload/image_hosting/3z5872v3.png)

```cpp
int B;
int bsum[N * 2],tag[N * 2],mi[N * 2];
int xb;
void init()
{
    if(n <= 5000) B = sqrt(n);
	else B = sqrt((5 * n) / 8);
	memset(mi,0x3f,sizeof(mi));
	for(int i = 1;i <= 2 * n;i++)
	{
		bsum[i] = (i - 1) / B + 1;
	}
}
void update(int l,int r,int w)
{
	int sum = B;
	long long minn = 1e18 + 7;
	int opt = r;
	if(bsum[l] != bsum[r]) opt = bsum[l] * sum;
	for(int i = (bsum[l] - 1) * sum + 1; i < l; i++) minn = min(minn, a[i] + tag[bsum[i]]);
	for(int i = l;i <= min(r,opt);i ++)
	{
		a[i] += w;
		minn = min(minn,a[i] + tag[bsum[i]]);
	}
	mi[bsum[l]] = minn;
	if(bsum[l] != bsum[r])
	{
		minn = 1e18 + 7;
		int x = bsum[r] * sum;
		if(bsum[r] == bsum[xb]) x = xb;
		for(int i = r + 1; i <= x; i++) minn = min(minn, a[i] + tag[bsum[i]]);
		for(int i = (bsum[r] - 1) * sum + 1;i <= r;i++)
		{
			a[i] += w;
			minn = min(minn,a[i] + tag[bsum[i]]);
		}	
		mi[bsum[r]] = minn;
	}
	for(int i = bsum[l] + 1;i <= bsum[r] - 1;i++)
	{
		tag[i] += w;
		mi[i] += w;
	}	
}
int get_min(int l,int r)
{
	int sum = B;
	int ret = 1e18; 
	for(int i = 1;i <= min(r,sum);i++)
		ret = min(ret,a[i] + tag[bsum[i]]);
	if(bsum[l] != bsum[r])
	{
		for(int i = (bsum[r] - 1) * sum + 1;i <= r;i++)
			ret = min(a[i] + tag[bsum[i]],ret);
	}
	for(int i = 1;i <= bsum[r] - 1;i++)
		ret = min(ret,mi[i]);
	return ret;
}
```

## 代码2

使用动态开点线段树

![](https://cdn.luogu.com.cn/upload/image_hosting/bmw6uqhg.png)

```cpp
int rc[N * 40],rt,lc[N * 40],ncnt,sum[N * 40],lazy[N * 40],minn[N * 40];
int get(int &pos)
{
	if(pos == 0) pos = ++ncnt; 
	return pos;
}
void push_up(int o)
{
	//sum[o] = sum[rc[o]] + sum[lc[o]];
	minn[o] = min(minn[rc[o]],minn[lc[o]]);
}
void push_down(int o)
{
	//int mid = l + r >> 1;
	//sum[get(lc[o])] += (mid - l  + 1)  * lazy[o];
	//sum[get(rc[o])] += (r - mid)  * lazy[o];
	minn[get(lc[o])] += lazy[o];
	minn[get(rc[o])] += lazy[o];
	lazy[rc[o]] += lazy[o];
	lazy[lc[o]] += lazy[o];
	lazy[o] = 0;
	return;
}
void update(int &o,int l,int r,int L,int R,int val)
{
	if(!o) o = ++ncnt;
		
	if(L <= l && r <= R)
	{
		//sum[o] += (r - l + 1) * val;
		minn[o] += val;
		lazy[o] += val;
		return;
	}
	
	if(lazy[o] != 0) push_down(o);
	
	int mid = (l + r) >> 1;
	if(L <= mid) update(lc[o],l,mid,L,R,val);
	if(R > mid) update(rc[o],mid + 1,r,L,R,val);
	push_up(o);
}
int ask(int o,int l,int r,int L,int R)
{
	if(!o) return 1e18;
	if(lazy[o]) push_down(o);
	
	int ans = 1e18;
	if(L <= l && r <= R) return minn[o];
	int mid = l + r >> 1;
	if(L <= mid) ans  = min(ans,ask(lc[o],l,mid,L,R));
	if(R > mid) ans = min(ask(rc[o],mid + 1,r,L,R),ans);
	push_up(o);
	return ans;
}
```
# 闲话

好像分块跑的比动态开点线段树快？


# 特别鸣谢

[@what_else](https://www.luogu.com.cn/user/539495) 

[@nameko](https://www.luogu.com.cn/user/511411)

放弃午休帮忙调题 3 小时，总共历时 3 天，对本篇题解及代码修改方面提供的巨大帮助！
