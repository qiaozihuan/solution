非常典型的一类题目，一定要理解理解再理解。

下文中：

- 用 $\textrm{A}(X,Y)$ 表示从 $X$ 个不同元素中找 $Y$ 个，将其排成一行的方案数。
- 用 $\textrm{mex}(S)$ 表示 $S$ 中第一个未出现的**正整数**。**注意该定义与通常的 $\bf{mex}$ 不同！**

**引理**：设已经选的元素的 $t$ 值为 $t_1,t_2, \dots , t_v$，则 $\forall i \in [1,v]$，有 $t_i \le v+1$。

**证明**：若对任意 $v$ 都有 $t_v \le v+1$，则可用归纳法证明原命题。由题意得 $t_v$ 是 $\{t_1, t_2, t_3, \dots ,t_{v-1}, c\}$ 的 $\textrm{mex}$。显然 $v$ 个元素的 $\textrm{mex}$ 一定不会超过 $v+1$，所以命题得证。$\square$


因此根据这个结论，加上 $t$ 不能相同，在 $t_{1 \sim v}$ 中，必定存在恰好一个数字不在 $[1,v+1]$ 内。下面我们称其为“空泡”，设它的下标为 $q$。

对 $t_{1 \sim q-1}$ 套用结论，其中 $q$ 不出现在 $t_{1 \sim v}$ 中。所以 $t_{1 \sim q-1}$ 的值域是 $[1,q-1]$，意味着它必定是一个 $1 \sim q-1$ 的排列。

考察 $t_{q,v}$，发现其中所有元素的 $c$ 值都必须等于 $q$，否则和假设矛盾。所以对于 $i \in (q,v]$，都有 $t_i=i+1$。

在此阶段下，当 $c_i$ 等于 $q$ 的时候，新的空泡会即刻突变成 $q'=i+1$，其左侧所有元素变成排列。

考虑找到所有这些点，并凭其位置分割整个排列 $p$。那么每个完整段的 $t$ 值就形如：

$$
(t_{l},t_{l+1},t_{l+2}, \dots t_r) = (l+1,l+2,l+3,\dots,l)
$$

且 $\forall i \in [l,r-1]$，$c_i = l$；$c_r \neq l$。考察这一段对答案的贡献：

$$
\delta_{l,r} = \Big( \prod_{i=l}^{r-1} (a_i (i+1) + b_i) \Big) \cdot (la_r + b_r) 
$$

$l=r$ 或 $r=n$ 时另议，此处不再展开。

消掉排列贡献。如果已经固定了 $c$，定义剩余满足 $c_i=w$ 的元素个数为 $\textrm{left}_i$。那么该段的选择方案数就是：

$$
\textrm{A}(\textrm{left}_i,r-l) = \dfrac{\textrm{left}_i!}{(\textrm{left}_i + l - r)!}
$$

这样排列 $p$ 本身就彻底没用了！有用的只是 $c$ 的值，难点在要让它在中途贡献中不重不漏。

---

同一段内，$[l,r-1]$ 内的 $c$ 都相同，这是相对容易钦定的。而 $r$ 的 $c$ 值可以是任意的，所以考虑延迟钦定 dp。

现在对于每一段的结尾 $r$，我们就把它看作一个洞，其 $t$ 固定为 $q$，但是 $c$ 值不固定。等其它时候再择机将 $c$ 填入。

假设已经给定了一种分段方案。设洞的集合是 $H$，对于其中一个洞 $h$，其在 $[l_h,h]$ 段内。

根据上述定义，此处填入合法当且仅当不在 $h$ 处填入 $c = l_h$ 的元素。套路地，考虑使用二项式反演刻画：

定义 $B_h$ 表示剩余所有使 $c_x = l_h$ 的元素 $x$ 所组成的集合，$Q$ 表示剩余同学数。

则合法填法的个数就是：

$$
\sum_{S \subseteq H} (-1)^{|S|} \Big( \prod_{x \in S} |B_x| \Big) (Q-|S|)!
$$

看到这个柿子，我们可以考虑在延迟钦定的同时边容斥边 dp 了。

---

定义 $f_{i,j}$ 表示当前已经有 $i$ 位同学的发言被覆盖在完整块组内，其中还有 $j$ 个洞时的权值之和。

那么欲分段 $[l,r]$ 时就要从 $f_{l-1}$ 转移到 $f_r$ 了。显然有两种转移：

- 不钦定段尾的洞：

$$
f_{r,k+1} \overset{+}{\gets} f_{l-1,k} \cdot A(\textrm{cnt}_l,r-l) \cdot \delta_{l,r}
$$

- 钦定段尾的洞：

$$
f_{r,k} \overset{-}{\gets} f_{l-1,k} \cdot A(\textrm{cnt}_l,r-l+1) \cdot \delta_{l,r}
$$

这里的 $\textrm{cnt}$ 是静态的，原因非常显然：只有至多一个长段的左端点是 $l$。

最后的答案统计也比较麻烦，因为前面也提过一嘴 $r=n$ 时不一定满足普通区间的定义。

- 最后一段满足 $c_i = l ,c_r \neq l$ 时：

$$
\textrm{answer} \overset{+}{\gets} f_{n,j} \cdot j!
$$

- 最后一段满足 $c_i = l$ 时：

$$
\textrm{answer} \overset{+}{\gets} f_{l-1,j} \cdot j! \cdot \textrm{A}(\textrm{cnt}_{l},n-l+1) \cdot \delta'(l,n)
$$

其中 $\delta'(l,r)$ 是 $c$ 相同的末段的特殊贡献函数：

$$
\delta'(l,r) = \prod_{i=l}^{r} (a_i(i+1) + b_i)
$$

---

这些转移看起来是 $\mathcal{O}(n^3)$ 的，但你忽略掉所有 $>n+1$ 的 $c$ 后，注意到一个关键性质：

$$
\mathcal{O}(\Sigma \textrm{cnt})  = \mathcal{O}(n)
$$

这和转移式中的 $r-l+1$ 直接相关哦。

所以恭喜你找到了一个 $\mathcal{O}(n^2)$ 做法，此题可解。


```cpp line-numbers
#include<bits/stdc++.h>
#define p 998244353
#define N 5005
using namespace std;
int n,c;
int cnt[N],fac[N],ifac[N],inv[N],f[N][N];
int del[N][N],delp[N],a[N],b[N],ans;
inline int A(int x,int y){
	if(y<0 or y>x) return 0;
	return 1ll*fac[x]*ifac[x-y]%p;
}
int main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n;
	fac[0]=fac[1]=1;
	inv[0]=inv[1]=1;
	ifac[0]=ifac[1]=1;
	for(int i=2; i<=n; i++){
		fac[i]=(1ll*fac[i-1]*i%p);
		inv[i]=(1ll*inv[p%i]*(p-p/i)%p);
		ifac[i]=(1ll*ifac[i-1]*inv[i]%p);
	}
	for(int i=1; i<=n; i++){
		cin>>c;
		if(c>n+1) continue;
		cnt[c]++;
	}
	for(int i=1; i<=n; i++) cin>>a[i];
	for(int i=1; i<=n; i++) cin>>b[i];
	for(int l=1; l<=n; l++){
		int mul=1;
		del[l][l]=(1ll*l*a[l]%p+b[l])%p;
		for(int r=l+1; r<=n; r++){
			mul=1ll*mul*(1ll*a[r-1]*r%p+b[r-1])%p;
			del[l][r]=1ll*mul*(1ll*a[r]*l%p+b[r])%p;
		}
	}
	int mul=1;
	for(int l=n; l>=1; l--){
		mul=1ll*mul*(1ll*(l+1)*a[l]%p+b[l])%p;
		delp[l]=mul;
	}
	f[0][0]=1;
	for(int l=1; l<=n; l++){
		for(int r=l; r<=n and r<=cnt[l]+l; r++){
			for(int k=0; k<l; k++){
				f[r][k+1]+=1ll*(1ll*f[l-1][k]*A(cnt[l],r-l)%p)*del[l][r]%p;
				f[r][k+1]%=p;
				f[r][k]-=1ll*(1ll*f[l-1][k]*A(cnt[l],r-l+1)%p)*del[l][r]%p;
				f[r][k]+=p; f[r][k]%=p;
			}
		}
	}
	for(int j=0; j<=n; j++) ans=(ans+1ll*f[n][j]*fac[j]%p)%p;
	for(int l=n; l>=1; l--){
		for(int j=0; j<=n; j++) ans=(ans+1ll*delp[l]*(1ll*(1ll*f[l-1][j]*fac[j]%p)*A(cnt[l],n-l+1)%p)%p)%p;
	}
	cout<<ans;
	return 0;
}

```
