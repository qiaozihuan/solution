> $n$ 个房间，每个房间有维护费用 $c$ 和容纳人数 $p$。
>
> 有 $m$ 个订单，每个订单有价值 $v$ 和人数 $d$。你最多选择 $k$ 个订单，最大化收益：价值减去维护费用。
>
> 保证若 $p_i<p_j$，则有 $c_i\le c_j$。

考虑先对两个二元组序列分别按照 $p,d$ 排序。

但是订单有最多的限制，而且注意到房间是有不包含的性质的，因此我们考虑枚举房间。

如果我们能确定最终 $k$ 个订单的匹配具体是如何，那么问题就迎刃而解。

考虑一种贪心方案：每个房间去匹配能塞的下的，价值最大的订单。每匹配成功就将订单删去，防止后面再选。

可以证明，最终方案一定是这样选后，前 $k$ 大的边（对 $0$ 取 $\max$）。

![](https://cdn.luogu.com.cn/upload/image_hosting/vsb2gwc6.png)

黑色的边是我们按照贪心方案取得的边，紫色的边是贪心取的的前 $k=3$ 条权值最大的边。

如果存在一个最终方案，不是这三条边，形如左边两种红色边是等价于紫色边，形如右侧这种红色边，一定不优于一条黑色边，而黑色边不优于紫色边。

可以直接双指针 + 优先队列维护，代码非常短。


```cpp
#include <bits/stdc++.h>
#define int long long
#define pii pair<int,int>
#define fi first
#define se second
using namespace std;
int read(){
	char c=getchar();int h=0,tag=1;
	while(!isdigit(c)) tag=(c=='-'?-1:1),c=getchar();
	while(isdigit(c)) h=(h<<1)+(h<<3)+(c^48),c=getchar();
	return h*tag;
}
void fil(){
	freopen("data.in","r",stdin);
	freopen("data.out","w",stdout);
}
const int N=5e5+5;
pii a[N],b[N];
signed main(){
	//fil();
	int n=read(),m=read(),o=read();
	for(int i=1,c,p;i<=n;i++) c=read(),p=read(),a[i]=pii(p,c);
	for(int i=1,v,d;i<=m;i++) v=read(),d=read(),b[i]=pii(d,v);
	sort(a+1,a+1+n);sort(b+1,b+1+m);
	priority_queue<int>q1,q2;
	int j=1;
	for(int i=1;i<=n;i++) {
		while(j<=m&&b[j].fi<=a[i].fi) {
			q2.push(b[j].se);j++;
		}
		if(!q2.empty()) {
			q1.push(-a[i].se+q2.top()),q2.pop();
		}
	}
	int ans=0;
	for(int i=1;i<=o;i++) ans+=max(0ll,q1.top()),q1.pop();
	cout<<ans<<"\n";
	return 0;
}
```
