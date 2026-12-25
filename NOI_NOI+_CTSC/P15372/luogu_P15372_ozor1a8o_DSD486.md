帮出题人（[zhangshirui](/user/1040353)）写的题解。

### Step 0

题目看起来挺复杂的，给了一长串定义，其实也还好。

把题目的式子化简一下。

已知 $\Psi(x, y)= \sum_{d \mid \gcd(x, y)} \frac{\mu^2(d)}{\varphi(d)}$。
由于 $\frac{\mu^2(d)}{\varphi(d)}$ 是积性函数，令 $g(n) = \sum_{d|n} \frac{\mu^2(d)}{\varphi(d)}$，则 $g(n)$ 也是积性函数。
对于质数 $p$ 的幂 $p^k (k \ge 1)$：
$$g(p^k) = \frac{\mu^2(1)}{\varphi(1)} + \frac{\mu^2(p)}{\varphi(p)} + 0 + \dots = 1 + \frac{1}{p-1} = \frac{p}{p-1}$$
又因为欧拉函数的性质 $\frac{\varphi(n)}{n} = \prod_{p|n} \frac{p-1}{p}$，可知其倒数为 $\frac{n}{\varphi(n)} = \prod_{p|n} \frac{p}{p-1}$。
因此：
$$\Psi(x, y) = g(\gcd(x, y)) = \frac{\gcd(x, y)}{\varphi(\gcd(x, y))}$$

---- 

根据题目定义的递归式：
- $E(l, l) = \varphi(s_l)$
- $E(l, r) = E(l, m) \cdot E(m+1, r) \cdot \frac{\gcd(P(l, m), P(m+1, r))}{\varphi(\gcd(P(l, m), P(m+1, r)))}$

利用欧拉函数的一个经典恒等式：$\varphi(a \cdot b) = \frac{\varphi(a) \cdot \varphi(b) \cdot \gcd(a, b)}{\varphi(\gcd(a, b))}$。
观察发现，$E(l, r)$ 的递归定义恰好符合上述性质。通过数学归纳法可得：
$$E(l, r) = \varphi\left( \prod_{i=l}^r s_i \right)$$

----

最终计算结果即为：
$$k^{\varphi\left( \prod_{i=l}^r s_i \right)} \pmod{10^9+7}$$
### Step 1
首先，由于 $P = 10^9+7$ 是质数，对于底数 $k$ 和指数 $E$：
$$k^E \equiv k^{E \pmod{P-1}} \pmod P$$
因此，我们需要计算的是 $\phi(\prod_{i=l}^r s_i) \pmod{10^9+6}$。

::::info[证明]

>**费马小定理：**
>
> 如果 $P$ 是一个**质数**，且底数 $k$ 不是 $P$ 的倍数，那么：
>$$k^{P-1} \equiv 1 \pmod P$$

可以把 $E$ 写成这样：
$$E = q \times (P-1) + r$$
带入公式：
$$k^E = k^{q(P-1) + r}$$
$$k^E = (k^{P-1})^q \times k^r$$

所以：
$$(k^{P-1})^q \equiv 1^q \equiv 1 \pmod P$$
$$k^E \equiv 1 \times k^r \equiv k^r \pmod P$$
得证：
$$k^E \equiv k^{E \pmod{P-1}} \pmod P$$
::::

### Step 2
欧拉函数的计算公式为：
$$\phi(n) = n \prod_{p|n} \left(1 - \frac{1}{p}\right) = n \prod_{p|n} \frac{p-1}{p}$$
应用于区间乘积：
$$\phi\left(\prod_{i=l}^r s_i\right) = \left(\prod_{i=l}^r s_i\right) \times \prod_{p \in S} \frac{p-1}{p}$$
其中 $S$ 是区间 $[l, r]$ 内所有 $s_i$ 的**不同**质因子的集合。

### Step 3
但是，由于指数的模数 $M = 10^9+6$ 不是质数，不能直接用费马小定理求逆元。

注意到 $M=2\times 500000003$，而其中因子都是质数，于是使用 **CRT（中国剩余定理）** 维护。

### Step 4
::::info[代码]

因为是区间去重贡献问题，考虑离线，按右端点 $r$ 排序，配合线段树维护。
*   对于每一个 $s_i$，将其分解质因数为 $p_1^{a_1} p_2^{a_2} \dots$。
*   对于质因子 $p$，它对 $\phi$ 的贡献分为两部分：
    1.  每个 $s_i$ 里的 $p^{a}$ 都要乘进去。
    2.  因子 $\frac{p-1}{p}$ 在区间内无论出现多少次，只计算一次。
*   具体地，遍历到位置 $i$ 时：
    *   先乘上整个 $s_i$。
    *   对于 $s_i$ 的每个质因子 $p$，如果 $p$ 之前在位置 `lst[p]` 出现过，就在线段树的 `lst[p]` 处除掉 $(p-1)/p$，然后在当前位置 $i$ 乘上 $(p-1)/p$。
    *   这样，对于任何询问 $[l, r]$，线段树区间 $[l, r]$ 的乘积正好就是 $\phi(\prod s_i)$。

`modint` 结构体和其中的 CRT 不讲。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define mod 1000000007
#define mod1 500000003
using namespace std;
vector<int> pri;
bool ok[100005];
ll fpow(ll x,ll p){return (p?fpow(x*x%mod,p>>1)*(p&1?x:1)%mod:1);}
ll fpow2(ll x,ll p){return (p?fpow2(x*x%mod1,p>>1)*(p&1?x:1)%mod1:1);}
ll fpow(ll x,ll p,ll md){return (p?fpow(x*x%md,p>>1,md)*(p&1?x:1)%md:1);}
bool prime(ll x){
	if(x==1)return 0; 
	if(x==2)return 1;
	if(!(x&1))return 0;
	ll s[]={2,7,61};
	ll cnt=0,lst=x-1,v,nxt;
	while(!(lst&1))cnt++,lst>>=1;
	for(ll u:s){
		if(u==x)return 1;
		v=fpow(u,lst,x);
		for(int i=1;i<=cnt;i++){
			nxt=v*v%x;
			if(nxt==1&&v!=1&&v!=x-1)return 0;
			v=nxt;
		}
		if(v!=1)return 0;
	}
	return 1;
}
vector<pair<int,int> > fj(int x){
	if(prime(x))return vector<pair<int,int> >(1,{x,1}); 
	vector<pair<int,int> > re;
	for(int i:pri){
		if(i*(ll)i>x)break;
		if(x%i==0)re.push_back({i,0});
		while(x%i==0){
			x/=i;
			re.back().second++;
		}
	}
	if(x>1)re.push_back({x,1});
	return re;
}
ll n,q,ans[100005];
vector<pair<int,int> > s[100005];
struct Q{int l,k,i;};
vector<Q> qs[100005];
map<int,int> lst;
struct modint{
	int md1=1,zs1=0,zs2=0;
	modint(){} 
	modint(int x){
		zs2=__builtin_ctz(x);
		if(x%mod1==0)zs1=1,x/=mod1;
		md1=x%mod1;
	}
	void operator*=(const modint& x){
		md1=(ll)(md1)*x.md1%mod1;
		zs1+=x.zs1;
		zs2+=x.zs2;
	}
	void operator/=(const modint& x){
		md1=(ll)(md1)*fpow2(x.md1,mod1-2)%mod1;
		zs1-=x.zs1;
		zs2-=x.zs2;
	}
	int CRT(){
		int re=((zs1?0:md1)+mod1*(ll)((zs2?0:1)-(zs1?0:md1)))%1000000006;
		if(re<0)re+=1000000006;
		return re;
	}
}tree[400005];
void updata(int i,int tl,int tr,int u,modint& x,bool tag=0){
	if(tl==tr){
		if(!tag)tree[i]*=x;
		else tree[i]/=x;
		return;
	}
	int mid=(tl+tr)>>1;
	if(u<=mid)updata(i<<1,tl,mid,u,x,tag);
	else updata(i<<1|1,mid+1,tr,u,x,tag);
	tree[i]=tree[i<<1];
	tree[i]*=tree[i<<1|1];
}
modint getans(int i,int tl,int tr,int l,int r){
	if(l<=tl&&tr<=r)return tree[i];
	int mid=(tl+tr)>>1;
	modint re;
	if(l<=mid)re*=getans(i<<1,tl,mid,l,r);
	if(r>mid)re*=getans(i<<1|1,mid+1,tr,l,r);
	return re;
}
int main(){
	ios::sync_with_stdio(0);
  	//freopen(".in","r",stdin);
  	//freopen(".out","w",stdout);
	for(int i=2;i<=100000;i++){
		if(!ok[i])pri.push_back(i);
		for(int j:pri){
			if(i*j>100000)break;
			ok[i*j]=1;
			if(i%j==0)break;
		}
	}
	cin>>n>>q;
	int x,l,r;
	for(int i=1;i<=n;i++){
		cin>>x;
		s[i]=fj(x);
	}
	for(int i=1;i<=q;i++){
		cin>>l>>r>>x;
		qs[r].push_back({l,x,i});
	}
	for(int i=1;i<=n;i++){
		for(auto x:s[i]){
			modint x1(x.first),x2(x.first-1);
			if(lst[x.first]){
				updata(1,1,n,lst[x.first],x2,1);
				updata(1,1,n,lst[x.first],x1);
			}
			x2.zs1+=x1.zs1*(x.second-1);
			x2.zs2+=x1.zs2*(x.second-1);
			x2.md1*=fpow2(x1.md1,x.second-1);
			updata(1,1,n,i,x2);
			lst[x.first]=i;
		}
		for(auto x:qs[i])ans[x.i]=fpow(x.k,getans(1,1,n,x.l,i).CRT());
	}
	for(int i=1;i<=q;i++)cout<<ans[i]<<'\n';
}
```

空间复杂度：$O(n \log (\max s_i) + q)$，主要是存储分解后的质因子和询问。

时间复杂度：

*   预处理：$O(\sqrt{\max s_i})$。
*   质因数分解：每个数约 $\log s_i$ 个因子。
*   线段树操作：总共 $O((n \omega(s_i) + q) \log n)$，其中 $\omega(n)$ 是不同质因子个数（$10^9$ 内最多 9 个）。

总时间复杂度为 $O\left( V + N \cdot \frac{\sqrt{X}}{\log \sqrt{X}} + (N \cdot \omega(X) + Q) \cdot \log N \right)$。

其中 $X$ 为值域，$V$ 为筛的范围。
::::
