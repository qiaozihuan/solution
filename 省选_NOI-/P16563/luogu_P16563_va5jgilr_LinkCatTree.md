首先把 `unbounded` 判掉，可以发现其充要条件是区间长度**小于** $m$。下面为了模意义方便，我们不妨让下标从 $0$ 开始。

将 $s$ 相邻的两项相减我们可以得到：$a_{i+m}=a_i+(s_{i+1}-s_i)$，这启示我们用序列的前 $m$ 个数去表示整个序列。具体的，记 $a_{i}=a_{i\%m}+b_{i}$。

接下来我们考虑一段区间的最大值是长什么样的。不妨将模 $m$ 意义下相同的位合并到一起，我们得到最大值形如：$\max_{0\leq i <m}\{a_i+\max b_j\}$。假设有关 $\max b_j$ 的一项的和为 $x$，不难发现该区间的最大值即为 $\left\lceil \dfrac{s_0+x}m\right\rceil$。

:::info[可结合样例理解]

我们首先得出 $b$ 数组：`0 0 0 0 -8 6 4 -1`。

对于询问 $1$，将 $2$ 到 $6$ 的区间（注意我们是 0-Index！）拿出来 `0 0 -8 6 4`，这意味着：

* $a_2=a_2+0$。

* $a_3=a_3+0$。

* $a_4=a_0-8$。

* $a_5=a_1+6$。

* $a_6=a_2+4$。

我们将模意义下相同的项合并仅保留最大值，也就是 $\max \{(a_0-8), (a_1+6), (a_2+4), (a_3+0)\}$。

我们需要分配 $a$ 的值最小化式，由于 $s_0=4$ 是已知的，也就是说上面四项的和为 $6$。为了使最大值最小，鸽笼原理告诉我们至少有一个的项大于等于 $\lceil 6/4\rceil$，而尽量平均分配取到等号。

也就是说该询问的答案为 $\lceil 6/4\rceil=2$。

:::

于是我们思考如何维护 $\max b_j$ 的和。我们考虑将询问离线下来放在区间右端点上，然后我们发现对于所有的 $\max b_j$，都满足随询问区间左端点 $l$ 的**减小**而**单调不降**，这显然是一个单调栈状物。我们考虑维护 $m$ 个单调栈来表示不同 $\max b_j$ 所对应的的区间左端点的取值区间。

具体的，当我们为了压入 $b_i$ 而弹出了 $b_j,\cdots$，我们发现 $i\%m$ 对于 $\sum \max b_j$ 在 $(k,i]$ 上的贡献全部变为 $b_i$，其中 $k$ 为弹剩下的栈顶元素，而询问时只需查询 $l$ 上的值。**区间加减，单点查询**，直接树状数组即可。

可能描述的有点模糊，可结合代码理解。和上面讲的不同，代码中是 1-index 的。有一个小 trick 是在栈底加入一个 $b_0$ 为无穷大的坐标 $0$，可以减少一些特判让代码更流畅一些 qaq。

```cpp
%:include <bits/stdc++.h>
using namespace std;

using ll=long long;
const int N=2e5+5;
const ll QAQ=1e18;
int n,m,q,a[N]; ll b[N],ans[N];
vector<pair<int,int> > qur[N];
stack<int> stk[N];

#define il inline
#define lowbit(x) (x&-x)
ll t[N];
il void modify(int p,ll val) {for(;p<=n;p+=lowbit(p)) t[p]+=val;}
il void change(int l,int r,ll val) {modify(l,val),modify(r+1,-val);}
il ll query(int p) {ll x=0; for(;p;p-=lowbit(p)) x+=t[p]; return x;}

ll tmp[N];

int main() {
	scanf("%d%d",&n,&m);
	for(int i=m;i<=n;i++) scanf("%d",&a[i]);
	scanf("%d",&q);
	for(int i=1,l,r;i<=q;i++) {
		scanf("%d%d",&l,&r);
		if(r-l+1<m) ans[i]=QAQ;
		else qur[r].emplace_back(l,i);
	}
	b[0]=QAQ;
	for(int i=1;i<=m;i++) stk[i].emplace(0),stk[i].emplace(i);
	for(int i=m,j=m;i<=n;i++,(++j>m)?(j=1):0) {
		if(i>m) {
			b[i]=a[i]-a[i-1]+b[i-m];
			for(;stk[j].size()&&b[i]>=b[stk[j].top()];) {
				int cur=stk[j].top(); stk[j].pop();
				change(stk[j].top()+1,cur,-b[cur]);
			}
			change(stk[j].top()+1,i,b[i]),stk[j].emplace(i);
		}
		for(auto [k,id]:qur[i]) {
			ll x=(ll)a[m]+query(k);
			if(x<0) ans[id]=x/m;
			else ans[id]=x/m+!!(x%m);
		}
	}
	for(int i=1;i<=q;i++)
		if(ans[i]==QAQ) printf("unbounded\n");
		else printf("%lld\n",ans[i]);
	return 0;
}
```
