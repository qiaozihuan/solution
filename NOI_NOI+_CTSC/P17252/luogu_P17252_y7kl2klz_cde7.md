我从比赛结束前 1h 开始做此题，最后一分钟得了 $20$ 分。今天上午乱搞一通终于切了这道题。

来讲讲我的思路吧。

### 20pts(Sub 01)：

每次操作，直接暴力枚举新增的那种元素与原有的所有元素的反应的贡献，这个贡献直接按照定义 $O(k)$ 暴力计算，时间复杂度 $O((n+q)^2k)$。

因为贡献只需要加加减减，那么所谓“操作 2”本质上和“操作 1”没有区别。把它当成一种新的元素就可以了。

当然，由于 $|A|$ 是 $O(qw_i)$ 的，$ans_i$ 是 $O(|A|^2a_i)$，的，所以按照最大的数据范围去计算，$ans_i$ 大概是 $10^{38}$ 级别的，要开 __int128。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
ll b[300005],n,k,q,a[600010],w[600010],c;
__int128 ans,sum;
ll cal(ll x,ll y,ll d){
	if(x==y)return 0;
	if(d==c)return x^y;
	ll res=0,dig=1;
	while(x>0||y>0){
		res+=cal(x%b[d],y%b[d],d+1)*dig;
		x/=b[d];y/=b[d];dig*=b[d];
	}
	return res;
}
void print(__int128 x){
	if(!x)return;
	print(x/10);
	putchar(x%10+'0');
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>k>>q;
	for(ll i=1;i<=k;i++)cin>>b[i];
	c=k;
	for(ll i=1;i<=n;i++)cin>>a[i],w[i]=1;
	for(ll i=1;i<=n;i++)
		for(ll j=1;j<i;j++)ans+=cal(a[i],a[j],1);
	sum=ans;
	for(ll i=1,op;i<=q;i++){
		cin>>op>>w[n+i]>>a[n+i];
		if(op&2)w[n+i]=-w[n+i];
		for(ll j=1;j<n+i;j++)sum+=(__int128)w[n+i]*w[j]*cal(a[j],a[n+i],1);
		ans^=sum;
	}
	print(ans);
	return 0;
}
```

### 25pts(Sub 012)：

我们可以想一下如果 $k=1$，$b$ 只有 $2$，也就是纯粹的异或怎么做。

注意到每一位都不互相干扰，所以可以先求和，再用桶统计每一位的 $1$ 的个数，每次要处理一种新的元素，如果其某一位是 $1$，那么应该减去的贡献就是“这一位是 $1$ 的旧元素数量”乘“新的元素数量”乘“这一位的权重（$2^0,2^1,…$）”乘“$2=(1+1)-(1\oplus 1)$”。

时间复杂度 $O(n\log V)$。

### 40pts（Sub 0156）：

我们不妨延伸一下上面的思路。依旧是先求和，再减去 $\oplus_1$ 理应扣掉的贡献。当然，与 $b$ 只有 $2$ 时每个元素只有 $O(\log V)$ 位不同，现在每个元素应该是有 $O(k)$ 位的。

具体来说，为了防止“递归拆解”导致的恶心效应，我们可以将元素 $a$ 对于序列 $b$ 反复进行“末位拆解”，即每次将 $b_i$ 进制下的结果只拿出末位去表示成 $b_{i+1}$ 进制，然后前面的直接保留。如此就可以弄出一个 $k+1$ 位数，即 $(c_1,c_2,…,c_k,c_{k+1})$，使得 $a=b_1c_1+b_2c_2+…+b_kc_k+b_{k+1}c_{k+1}$，其中我们令 $b_{k+1}=1$。

寻找这个神秘东西的性质。由于每次都是拆解末位，那么我们就有 $\forall 2\le i\le k,b_{i-1}>b_ic_i+…+b_kc_k+c_{k+1}$。也就是说，$\forall i$，如果有 $c_i\ne 0$ 即 $c_i\ge 1$，那么 $b_ic_i$ 一定占据了它所拆解东西的一半以上，也因此第 $j$ 个不为 $0$ 的 $c_i$ 一定满足 $b_ic_i>\frac a{2^j}$。那么最后一个（第 $l$ 个）不为 $0$ 的 $c_i$ 有 $1\le b_ic_i<\frac a{2^l}$，也因此 $l<\log_2a$。

那么我们就知道看似元素变成了 $O(k)$ 位，实则由于 $\forall i,j,(i\oplus_j 0)=0$，因此我们要减去理应扣掉的贡献时只要找到这 $l$ 位不为 $0$ 的就可以啦。那么要找的位数还是 $O(\log V)$。

但是此时又有问题了，由于每次拆解，末位之前的东西我们直接留下，也就是说 $c_i$ 中可能有很大的数，这个只能暴力处理，最坏还是 $O(n)$ 的，而确实也能卡到 $O(n)$。具体就是在桶中 $c$ 每一位最多有 $ \min(b_{i-1}/b_{i},n)$ 种可能，每种可能要减去的贡献都得算一次。

时间复杂度 $O((n+q)^2\log V\log k)$。

然后为了防止计算时 $k$ 死灰复燃，我们寻找不为 $0$ 的下一位时应该用倍增，而不能直接枚举。然后为了防止倍增次数太多可以对 $\oplus_i$ 的计算加一个记忆化。

实际上跑得很快（相对于理论复杂度）。[记录](https://www.luogu.com.cn/record/292997185)。

### 100pts：

现在的瓶颈就是某一些位的 $c$ 有太多种可能。$c_i$ 太大的根源是 $b_{i-1}/b_i$ 太大。那么我们不妨把 $b_i$ 的间距缩小。

把 $b_i$ 间距缩小，我们就要增多 $b_i$，并且保持结果不变。不难发现，如果有 $j$ 满足 $j>i,b_{j-1}\ge b_{i-1}/b_i> b_j$，那么由于 $b_{i-1}\le b_ib_{j-1}\le b_i^2$，$b_{i-1}$ 拆解 $a$ 后的末位再经过 $b_i$ 拆解，最多 2 位。那么对于经过 $b_i$ 拆解的倒数第二位就会最先由 $b_j$ 拆解，而这样拆解的结果与 $b_{i-1}$ 拆解完，再由 $b_ib_j$ 拆解，再由 $b_i$ 拆解是一样的。

同时，如果有 $b_i^{t+1}\ge b_{i-1}>b_i^{t}$，那么在中间补上 $b_i^t,…,b_i^2$ 也不影响结果。

那么我们就进行多轮补 $b$ 即可。补完后的最终情况一定有任意 $b_{i-1}/b_i\le 2$，因为如果有大于 2 的我们可以在中间补一个 $2b_i$。

所以我们在 $b$ 中到底补了多少个数？首先，$b_{i-1}/b_i>2$ 的地方至多 $\log V$ 个，每个这种地方都先补上 $b_i$ 的次幂，然后相邻两个次幂 $b_i^{t+1},b_i^t$ 间补上的数都是 $b_i^t$ 的倍数，最多补 $b_i$ 个。所以补的数的上限是 $\sum\limits_{b_{i-1}/b_i>2}\min(\frac{b_{i-1}}{b_i},b_i\log_{b_i}b_{i-1})$。我们固定 $b_{i-1}$，发现 $\frac{b_{i-1}}{b_i}$ 单减，$b_i\log_{b_i}b_{i-1}$ 单增。二者相等时 $\min$ 最小，此时有 $\frac{b_i^2}{\ln b_i}=\frac{b_{i-1}}{\ln{b_{i-1}}}$。忽略常数则有 $b_i=O(\sqrt{b_{i-1}})$。由此可知 $\min(\frac{b_{i-1}}{b_i},b_i\log_{b_i}b_{i-1})\le O(\sqrt{b_{i-1}})$。因此总共补的数的级别应该是 $O\big(\sum\limits_{b_{i-1}/b_i>2}\min(\frac{b_{i-1}}{b_i},b_i\log_{b_i}b_{i-1})\big)\le O\big(\sum\limits_{b_{i-1}/b_i>2}\sqrt{b_{i-1}}\big)\le O\big(\sum\limits_{b_{i-1}/b_i>2}\sqrt{\frac{b_1}{2^{i-1}}}\big)=O(\frac{\sqrt{b_1}}{\sqrt2-1})=O(\sqrt V)<O(k)$。

由此我们就可以保证补 $b$ 之后任何 $c_i$ 都是 $0$ 或 $1$ 了，那么与 Sub2 就本质相同了。

也就是说那个暴力计算 $\oplus_i$ 的函数就没必要了。同时由于 $c_i$ 只要记录 $1$ 的个数，$c$ 是数组就行。

时间复杂度 $O((n+q)\log k\log V)$。瓶颈在计算，对于每次询问都要处理 $O(\log V)$ 位 $c_i=1$，并且找到任意一位都可以用倍增找到小于当前值的 $b_i$，所以找 $O(\log k)$ 次。

以下给出 AC 代码，它补 $b$ 的部分比较暴力，应该是 $O(n\sqrt V\log k)$ 的，但是能过。[记录](https://www.luogu.com.cn/record/293055134)。所以我就没有写理论复杂度更低的了。如果每轮不扫完整个数组，而是只扫一开始 $b_{i-1}/b_i>2$ 的 $O(\log V)$ 个地方，这部分应该可以达到 $O(\sqrt V\log V\log k)$，所以如果严格按照这个实现的话，它不是瓶颈。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll _=600010;
ll b[_],B[_],n,k,q,cc,t,a,w,c[_];
__int128 ans,sum,s;
inline void pro(ll x,ll W){
	for(ll j=0;x>0&&j<=cc;){
		ll nj=j;
		for(ll l=18;~l;l--)
			if(b[nj+(1<<l)]>x)nj+=(1<<l);
		nj++;
		sum+=(__int128)W*c[nj]*b[nj]*(-2);
		c[nj]+=W;j=nj;x-=b[nj];
	}
}
void print(__int128 x){
	if(!x)return;
	if(x<0)putchar('-'),x=-x;
	print(x/10);
	putchar(x%10+'0');
}
int main(){
	scanf("%lld%lld%lld",&n,&k,&q);
	for(ll i=1;i<=k;i++)scanf("%lld",&B[k+1-i]);
	B[++k]=1000000000;
	while(1){
		b[cc=1]=2;
		for(ll i=2;i<=k;i++){
			if(B[i]>b[cc]*2){
				if(B[i]%b[cc])b[cc+1]=b[cc]*(*(upper_bound(B+1,B+k+1,B[i]/b[cc])-1));
				else b[cc+1]=b[cc]*(*(lower_bound(B+1,B+k+1,B[i]/b[cc])-1));
				cc++;
			}
			b[++cc]=B[i];
		}
		ll fl=1;
		for(ll i=1;i<cc;i++)
			if(b[i]*2<b[i+1])fl=0;
		if(fl)break;
		for(ll i=1;i<=cc;i++)B[i]=b[i];
		k=cc;
	}
	for(ll i=1;i<=cc/2;i++)swap(b[i],b[cc+1-i]);
	b[cc+1]=1;
	for(ll i=1;i<=n;i++)scanf("%lld",&a),s+=a,t=i,pro(a,1);
	sum+=s*(n-1);
	ans=sum;
	for(ll i=1,op;i<=q;i++){
		cin>>op>>w>>a;
		if(op&2)w=-w;
		sum+=s*w+(__int128)w*a*t;
		s+=w*a;t+=w;pro(a,w);
		ans^=sum;
	}
	print(ans);
	return 0;
}
```
