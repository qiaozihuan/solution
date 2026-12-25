### 题意：

森林的地图有 $n$ 片地块，其中 $1$ 号地块连接森林的入口。

共有 $n-1$ 条道路连接这些地块，使得每片地块都能通过道路互相到达。

你每天可以选择一个未种树且与某个已种树的地块直接邻接（即通过单条道路相连）的地块，种一棵高度为 $0$ 米的树。

在第 $x$ 天，$i$ 号地块上的树会长高 $\max(b_i + x \times c_i, 1)$ 米。注意这里的 $x$ 是从整个任务的第一天，而非种下这棵树的第一天开始计算。

你想知道：最少需要多少天能够完成你的任务？

### 思路：

显然完成任务的天数符合单调性，如果 $i$ 可以完成，那么 $i \sim \inf$ 都可以，所以可以二分答案，现在想想怎么求 ``check``。

先对于每一个地块求一下第一次使得 $b_i + h_i \times c_i \le 1$ 的某一天 $h_i$，显然如果 $c_i > 0$，那么 $h_i = \inf$。

否则，我们可以二分一下，或者直接解方程：

$$b_i + h_i \times c_i \le 1 \to h_i \times c_i \le 1-b_i \to h_i \le \frac{(1-b_i)}{c_i}$$

可得第一个满足条件的 $h_i=\lfloor \frac{(1-b_i)}{c_i} \rfloor$，则在 $h_i \sim \inf$ 天内每天生长的贡献都是 $1$,

然后考虑写这样一个函数，$\operatorname{F}(i,l,r)$ 表示对于第 $i$ 个地块，从 $l$ 天开始种，种到 $r$ 天之后第 $i$ 个地块生长的高度。

如果 $l > h_i$，那么这 $[l,r]$ 天每天只能生长 $1$ 的高度，直接返回 $r-l+1$；

如果 $r < h_i$，那么 $[l,r]$ 天种每次得到的贡献都是 $b_i + x \times c_i$，总共 $r-l+1$ 个 $b_i$ 相加和 $\sum\limits_{i=l}^r  i \times x$，即有 $l \sim r$ 的和个 $x$，然后用等差数列求和公式：$\frac{(l+r) \times (r-l+1)}{2} \times x$，则汇总起来为 $(r-l+1) \times b_i + \frac{(l+r) \times (r-l+1)}{2} \times x$。

如果上述两个都不成立，那么说明 $h_i$ 在 $[l,r]$ 中间，拆成两部分计算 $[l,h_i-1]$ 和 $[h_i,r]$ 两个区间，按照上述方法计算即可，应为：$(r-h_i)+(h_i-l+1) \times b_i + \frac{(l+h_i) \times (h_i-l+1)}{2} \times c_i$。

这样得出函数式子：

$$\operatorname{F}(i,l,r)=\begin{cases} r-l+1 & l > h_i \\ (r-l+1) \times b_i + \frac{(l+r) \times (r-l+1)}{2} \times x & r < h_i \\ (r-h_i)+(h_i-l+1) \times b_i + \frac{(l+h_i) \times (h_i-l+1)}{2} \times c_i & l \le h_i \le r \end{cases}$$

那么在判断答案 $x$ 时候，对于每一个地块 $i$，如果从时间 $1$ 就开始种（假设），即最早种的话，种到 $x$ 天的高度为 $\operatorname{F}(i,1,x)$，如果该高度还是小于 $a_i$ 的话，那么该答案肯定不行。（即如果最早种就长不到理想高度）

然后我们可以对于每一个地块 $i$，求出最晚种树且到 $x$ 天时能到达 $a_i$ 高度的天数 $k_i$，这个可以二分来求出来。

也就是我们现在需要思考这样一个问题：对于第 $i$ 个点可以在 $1 \sim k_i$ 之间任意一个时间种树，每一个时间只能种一棵树，是否有满足要求的种树方案。

考虑一种贪心的想法。

将 $k_i$ 从小到大进行排序，从 $k_i$ 最小的点开始，如果当前点已经种过树了，那么跳过；

否则，我们将这个地块种树，显然需要先将根节点到该点路径上的所有点给种上树，这个我们可以暴力找，找到该点祖先中第一个被种过树的点 $f_i$（因为这个点被种上了，那么 $f_i$ 到根节点的路径肯定也是被种过树的），然后由上至下依次赋值种植的时间。（如果这个时间 $ > k_v$，那么显然当前答案不符合要求）

若按照上述贪心，对于第 $x$ 块地符合要求。

可以发现，先种 $x$ 号再种 $x+1$ 号形成的种树点集与先种 $x+1$ 号再种 $x$ 号形成的种树点集是一样的。

那么两次种树之后结尾时间是一样的，若是结尾时间都 $>k_{x+1}$ 了，那么肯定是 $>k_x$ 的，所以交换一下种植顺序是无法使得答案符合要求的；若是交换之后都可以符合要求，那么无论换顺序还是不按顺序，都是符合要求的。

时间复杂度为：$O(N \log N \log W)$。

**注意：必须开 __int128，不然只有 25pts。**

### 完整代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef __int128 ll;
typedef double db;
const ll N=100100,INF=1e10;
inline ll read(){
    ll x=0,f=1;
    char c=getchar();
    while(c<'0'||c>'9'){
        if(c=='-')
          f=-1;
        c=getchar();
    }
    while(c>='0'&&c<='9'){
        x=(x<<1)+(x<<3)+(c^48);
        c=getchar();
    }
    return x*f;
}
inline void write(ll x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>9)
	  write(x/10);
	putchar(x%10+'0');
}
struct Node{
	ll x,y;
	bool operator<(const Node&rhs)const{
		return x<rhs.x;
	}
}k[N];
ll n;
ll a[N],b[N],c[N],h[N],p[N],fa[N];
vector<ll> E[N];
bool f[N];
void add(ll u,ll v){
	E[u].push_back(v);
	E[v].push_back(u);
}
void dfs(ll u,ll f){
	for(auto v:E[u]){
		if(v==f)
		  continue;
		fa[v]=u;
		dfs(v,u);
	}
}
ll F(ll i,ll l,ll r){
	ll t=(r-l+1);
	if(h[i]<l)
	  return t;
	if(h[i]>r)
	  return t*b[i]+(((l+r)*t)/2)*c[i];
	return (r-h[i])+(h[i]-l+1)*b[i]+(((l+h[i])*(h[i]-l+1))/2)*c[i];
}
bool check(ll x){
	for(int i=1;i<=n;i++){
		if(F(i,1,x)<a[i])
		  return 0;
		ll l=1,r=n;
		while(l<r){
			ll mid=(l+r+1)>>1;
			if(F(i,mid,x)>=a[i])
			  l=mid;
			else
			  r=mid-1;
		}
		k[i]={l,i};
		p[i]=k[i].x;
	}
	memset(f,0,sizeof(f));
	sort(k+1,k+n+1);
	f[0]=1;
	ll h=0;
	for(int i=1;i<=n;i++){
		stack<ll> d;
		ll t=k[i].y;
		while(!f[t]){
			d.push(t);
			f[d.top()]=1;
			t=fa[t];
		}
		while(!d.empty()){
			++h;
			if(p[d.top()]<h)
			  return 0;
			d.pop();
		}
	}
	return 1;
}
int main(){
	n=read();
	for(int i=1;i<=n;i++){
		a[i]=read();
		b[i]=read();
		c[i]=read();
	}
	for(int u,v,i=1;i<n;i++){
		u=read(),v=read();
		add(u,v);
	}
	for(int i=1;i<=n;i++){
		if(c[i]>=0)
		  h[i]=INF;
		else
		  h[i]=(1-b[i])/c[i];
	}
	dfs(1,1);
	ll l=n,r=1e9;
	while(l<r){
		ll mid=(l+r)>>1;
		if(check(mid))
		  r=mid;
		else
		  l=mid+1;
	}
	write(l);
	return 0;
}
```
