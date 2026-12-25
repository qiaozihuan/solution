极其优秀的题。随便翻的笛卡尔树题，题解没看懂，让老师给我讲了，故作此题解。

首先注意到对于任何跨过 $1$ 的区间，如果其端点不是 $1$，那么必定不合法，于是 $1$ 左侧无法到右侧，反之亦然。而对于更小的区间，如 $2$ 成为最值时也是类似的，但是可能会受到上一个更小的数的影响。

  于是考虑类似最值分治的做法。对于分治出来的一段区间，我们需要记录有哪些地方是受到比当前值更小的值管辖的范围。因此设 $f(l,r,xl,xr)$ 表示当前区间为 $[l,r]$，而从 $l$ 开始向右 $xl$ 以及 $r$ 开始向左 $xr$ 都被管辖的 $a_l$ 到 $a_r$ 排列的方案数。

### 情况 1

![](https://cdn.luogu.com.cn/upload/image_hosting/a1ukkgme.png)

如图，如果 $xl+xr > r-l+1$，那么一定可以在这段任意重排，那么方案数就是区间长度的阶乘。
____
如果没被完全覆盖，则需要考虑区间最小值的位置。我们这里设区间最小值的位置为 $pos$。

### 情况 2

![](https://cdn.luogu.com.cn/upload/image_hosting/vn8oeg03.png)

如图，如果最小值没有被管辖，那么我们应该对于左右两端进行分治。比如，对于左边的一段，就是 $f(l,pos-1,xl,c)$，因为左侧管辖范围没有变，而右侧成为了 $pos$ 所管辖的范围。

但是这里存在一个优先级的问题。我们知道最值分治的特性：出了当前这个区间 $pos$ 就不再是最小值。那么如果 $c$ 比左边的区间要长，那么实际上它是管不住的，因为出了这个区间有比他更小的。于是这里有一个特判：如果 $pos - l<c$，那么方案数就是 $xl$ 的阶乘，因为实际上这个所谓的 $pos$ 压根产生不了贡献。

右侧是对称的就不特殊说了。

### 情况 3
![](https://cdn.luogu.com.cn/upload/image_hosting/jkv13zq0.png)

我认为这是最难理解的一段。

如图，如果当前最小值被一边包裹，我们这里以被左边包裹为例，那么实际上它能在 $[l,l+xl-1]$ 之内随意动。我们注意到，$pos$ 被安置到哪里是没有本质区别的，因为它可以先被排列到 $l+xl-1$，然后再进行操作。因此它有 $xl$ 种可以选择的位置，这便是它的贡献。

那么接下来怎么递归计算呢？我们考虑分治的本质就是不断将大问题拆分为更易解决的小问题，而 $pos$ 的贡献就是 $xl$，因此我们只需考虑 $[l,r]$ 区间内扣去 $pos$ 的贡献。于是将 $pos$ 和 $l$ 互换位置（当然，在代码实现中我只将 $pos$ 替换为了 $l$，因为 $l$ 的位置不会再被用到了，所以修改与否没有区别），于是新区间就是 $[l+1,r]$。而至于管辖的区间，右边肯定没变，左边就是 $pos$ 在 $l+xl-1$ 的位置，那个管辖的最大的范围：$xl+c-1$。

右边同理，不再赘述。

至于如何实现修改与最值分治，由于存在修改操作，所以放弃使用笛卡尔树，维护一棵线段树用于存贮区间最小值以及其位置即可。

细节可以参考代码进行理解。

```cpp
#include<bits/stdc++.h>
#define lson(root) (root << 1)
#define rson(root) ((root << 1) | 1)
#define int long long
using namespace std;
const int mod = 998244353; 
struct node
{
    int mn , pos;
}tree[2000010];
int n , c , a[500010] , fac[500010];
void pushup(int root)
{
	if(tree[lson(root)].mn < tree[rson(root)].mn) tree[root] = tree[lson(root)];
	else tree[root] = tree[rson(root)];
}
void update(int root , int l , int r , int pos , int val)
{
    if(l == r)
    {
    	tree[root].mn = val;
        return;
    }
    int mid = (l + r) >> 1;
    if(pos <= mid) update(lson(root) , l , mid , pos , val);
    else update(rson(root) , mid + 1 , r , pos , val);
    pushup(root);
}
node query(int root , int l , int r , int L , int R)
{
    if(L <= l && R >= r) return tree[root];
    int mid = (l + r) >> 1;
    node ans = {INT_MAX , -1};
    if(L <= mid)
    {
    	node res = query(lson(root) , l , mid , L , R);
    	if(ans.mn > res.mn) ans = res;
	}
    if(R > mid)
    {
    	node res = query(rson(root) , mid + 1 , r , L , R);
    	if(ans.mn > res.mn) ans = res;
	}
    return ans;
}
void build(int root , int l , int r)
{
    if(l == r) return tree[root].mn = a[l] , tree[root].pos = l , void();
    int mid = (l + r) >> 1;
    build(lson(root) , l , mid);
    build(rson(root) , mid + 1 , r);
    pushup(root);
}
int dfs(int l , int r , int xl , int xr)
{
	int len = r - l + 1;
	if(len <= 0) return 1;
	if(len < xl + xr) return fac[len]; // 如果整个区间都被控制 
	int pos = query(1 , 1 , n , l , r).pos;
	int L = pos - l , R = r - pos;
	bool flagl = (L + 1 <= xl); // 左侧至少包到了 pos 
	bool flagr = (R + 1 <= xr);
	if(!flagl && !flagr)
	{
		int x = (L < c) ? fac[xl] : dfs(l , pos - 1 , xl , c);
		int y = (R < c) ? fac[xr] : dfs(pos + 1 , r , c , xr);
		return x * y % mod;
	}
	else if(flagl)
	{
		update(1 , 1 , n , pos , query(1 , 1 , n , l , l).mn);
		return xl * dfs(l + 1 , r , xl + c - 1 , xr) % mod;
	}
	else if(flagr)
	{
		update(1 , 1 , n , pos , query(1 , 1 , n , r , r).mn);
		return xr * dfs(l , r - 1 , xl , xr + c - 1) % mod;
	}
	__builtin_unreachable(); assert(0);
}
void solve()
{
	scanf("%lld%lld" , &n , &c);
    for(int i = 1 ; i <= n ; i ++) scanf("%lld" , &a[i]);
    build(1 , 1 , n);
    printf("%lld\n" , dfs(1 , n , 0 , 0));
}
signed main()
{
	fac[0] = 1;
	for(int i = 1 ; i <= 500000 ; i ++) fac[i] = fac[i - 1] * i % mod;
	int T; scanf("%lld" , &T);
	while(T --) solve(); 
    return 0;
}
/*
1
5 3
3 4 2 1 5
*/
```
