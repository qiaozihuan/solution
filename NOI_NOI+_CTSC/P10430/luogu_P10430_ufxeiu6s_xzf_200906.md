首先可以发现原问题等价于以下问题：
> 构造一个长度相等的序列 $A_i$，满足以下约束且最小化 $\sum_{i=1}^{n}\frac{C_i-A_i}{D}$：
>1. $0\leq A_i \leq C_i$。
>2. $A_i\leq A_{i+1}$
>3. $A_i\equiv C_i \pmod D$

记 $B_i=\lfloor\frac{A_i}{D}\rfloor$，则目标等价于最大化 $\sum_{i=1}^{n}B_i$。下文全部讨论此问题。

先考虑如何判断有无解。考虑构造一个最小的解。如果 $C_i \bmod D<C_{i-1} \bmod D$，则令 $B_i=B_{i-1}+1$，否则令 $B_i=B_{i-1}$，不难发现序列 $B$ 的每一项都是可行解中最小的，也是最容易满足要求的。先预处理整个序列的 $B_{all}$，则对于区间 $[l,r]$ 对应的数组 $B$ 有 $B_i=B_{all,i}-B_{all,l}$，该区间有解当且仅当 $\min_{l\leq i \leq r}\{\lfloor\frac{C_i}{D}\rfloor-(B_{all,i}-B_{all,l})\}\geq 0$。

现在我们有了一组合法解，但是它并不是最优解。考虑在这个解的基础上扩展以得到更优的解。记最优解为 $B'$，$E_i=B'_i-B_i$，则根据上述合法解的构造过程可知 $B'_i-B'_{i-1}\geq B_i-B_{i-1}$，也就是说 $E_i\geq E_{i-1}$。又根据约束1可知 $B'_i\leq \lfloor\frac{C_i}{D}\rfloor$，即 $E_i\leq \lfloor\frac{C_i}{D}\rfloor-B_i$，则 $E_i=\min_{i\leq j \leq r}\{\lfloor\frac{C_j}{D}\rfloor-B_j\}$。最终答案即为：
$$\begin{aligned}
&\sum_{i=1}^{n}\lfloor\frac{C_i}{D}\rfloor-B'_i
\\=&\sum_{i=1}^{n}\lfloor\frac{C_i}{D}\rfloor-(B_i+E_i)
\\=&\sum_{i=l}^{r}\lfloor\frac{C_i}{D}\rfloor-(B_{all,i}-B_{all,l})-\min_{i\leq j \leq r}\{\lfloor\frac{C_j}{D}\rfloor-B_{all,j}+B_{all,l}\}
\\=&\sum_{i=l}^{r}\lfloor\frac{C_i}{D}\rfloor-B_{all,i}-\min_{i\leq j \leq r}\{\lfloor\frac{C_j}{D}\rfloor-B_{all,j}\}
\end{aligned}$$

前两项使用前缀和维护，第三项为对区间内后缀最小值求和，不难想到使用扫描线+单调栈+线段树维护。判断有无解使用数据结构维护区间最小值即可。细节详见代码。

Code:
```cpp
#include <bits/stdc++.h>
#define LL long long
using namespace std;
const LL inf=1e18;
LL c[1000000],pre[1000000],pre2[1000000],num[1000000],ans[1000000];
int stk[1000000],top=0;
vector<pair<int,int> > qry[1000000];
LL tag[3000000],sum[3000000];
void up(int p){
	sum[p]=sum[p<<1]+sum[p<<1|1];
}
void dn(int p,int l,int r){
	if(tag[p]!=inf){
		int mid=(l+r)>>1;
		sum[p<<1]=tag[p]*(mid-l+1);
		sum[p<<1|1]=tag[p]*(r-mid);
		tag[p<<1]=tag[p<<1|1]=tag[p];
		tag[p]=inf;
	}
}
void change(int p,int l,int r,int ql,int qr,LL val){
	if(ql<=l&&qr>=r){
		tag[p]=val;
		sum[p]=val*(r-l+1);
		return;
	}
	int mid=(l+r)>>1;
	dn(p,l,r);
	if(ql<=mid) change(p<<1,l,mid,ql,qr,val);
	if(qr>mid) change(p<<1|1,mid+1,r,ql,qr,val);
	up(p);
}
LL query(int p,int l,int r,int ql,int qr){
	if(ql<=l&&qr>=r) return sum[p];
	int mid=(l+r)>>1;
	LL ret=0;
	dn(p,l,r);
	if(ql<=mid) ret=query(p<<1,l,mid,ql,qr);
	if(qr>mid) ret+=query(p<<1|1,mid+1,r,ql,qr);
	return ret;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int n,q;
	LL d;
	cin>>n>>d;
	for(int i=1;i<=n;i++){
		cin>>c[i];
		pre[i]=pre[i-1];//相当于 B_{all}
		if(c[i]%d<c[i-1]%d) pre[i]++;
		num[i]=c[i]/d-pre[i];
		pre2[i]=pre2[i-1]+c[i]/d-pre[i];
	}
	cin>>q;
	for(int i=1;i<=q;i++){
		int l,r;
		cin>>l>>r;
		qry[r].push_back({l,i});
	}
	for(int i=1;i<=n;i++){
		while(top&&num[stk[top]]>=num[i]) top--;
		change(1,1,n,stk[top]+1,i,num[i]);
		stk[++top]=i;
		for(auto it:qry[i]){
			if(query(1,1,n,it.first,it.first)+pre[it.first]<0)
				ans[it.second]=-1;
			else ans[it.second]=pre2[i]-pre2[it.first-1]-query(1,1,n,it.first,i);
		}
	}
	for(int i=1;i<=q;i++) cout<<ans[i]<<'\n';
	return 0;
}
```
