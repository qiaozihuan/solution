设 $f_{x,v}$ 表示结点 $x$ 为根的子树内变得合法，且 $a_x \to v$ 的最小次数。我们发现，转移为：

$$f_{x,v} = \min_{l+r=v} \Bigl(f_{L_x,l}+f_{R_x,r}+|v-a_x|\Bigr) $$

---

怎么维护修改呢？考虑暴力修改父亲链，我们希望一个结点的 $f$ 重构是 $\mathcal O(N)$ 的。我们把 $f_{x,v}$ 拆分成若干绝对值函数的和，也即

$$f_{x,v}=\sum\limits_{j} |v-b_{x,j}|$$

我们断言：每个 $f_{x,v}$ 一定能拆分成这种形式。

+ 叶子结点 $i$：

这显然是 $|x-a_i|$ 的形式，不表。

+ 其他结点 $i$：

我们归纳证明，假设它的左右儿子 $L,R$ 满足如上性质，有

$$\begin{aligned} f_{i,v} &= \min_{l+r=v} \Bigl(f_{L,l}+f_{R,r}+|v-a_i|\Bigr) \\&= \min_{l+r=v}\Bigl( \sum_j |l-b_{L,j}|+\sum_k |r-b_{R,k}| \Bigr)+|v-a_i| \end{aligned}$$

那么我们有引理：

> 对于两个长度为 $s$ 的非降序列 $p,q$，有
>
> $$\min_l \Bigl( \sum_{j=1}^s |l-p_j| + \sum_{j=1}^s |l-(v-q_j)| \Bigr) = \sum_{j=1}^s |v-(p_j+q_j)|$$
>
> 如何证明？考虑三角不等式，由
>
> $$|l-p_j|+|l-(v-q_j)| \ge |v-(p_j+q_j)|$$
>
> 所以左边不小于右边，考虑是否存在 $l$ 使得所有 $s$ 个不等式取等号。这个式子取等当且仅当
>
> $$l \in [\min(p_j,v-q_j),\max(p_j,v-q_j)]$$
>
> 令 $\alpha=\max_j \min(p_j,v-q_j),\beta=\min_j\max(p_j,v-q_j)$，只需要证明 $\alpha \le \beta$。
>
> + 若 $\alpha = p_{j^*}$：
>
> 对 $m \ge j^*$，$p_m \ge p_{j^*}$，故 $\max(p_m,\cdot) \ge \alpha$；
>
> 对 $m<j^*$，$v-q_m \ge v-q_{j^*} \ge p_{j^*} = \alpha$，故 $\max(\cdot,v-q_m) \ge \alpha$。
>
> + 若 $\alpha = v-q_{j^*}$：
>
> 读者自证不难，留作课后习题。

由此，我们得到了一个非常简洁的结论：只需要把左右子树的 $b_{L/R,j}$ 按位相加，最后插入一个 $a_x$ 即可！

---

那么最后怎么求最小值呢？我们考虑绝对值的几何意义。由初中数学有引理：

> 使得 $\sum\limits_{i} |x-a_i|$ 最小的 $x$ 可以为 $a$ 的中位数。

于是我们取 $v$ 为 $b_1$ 的中位数，求值即可。

---

时间复杂度 $\mathcal O(N2^N+QN^2)$，但是常数非常小。由于这道题是冷门题所以抢了个最优解。

```cpp
#include<bits/stdc++.h>
using namespace std; 
typedef long long ll;

const int N=270000;
int n,m,q,lf,a[N];
vector<ll>b[N];

inline void solve(int x){
	if(x>=lf){
		b[x]={a[x]};
		return;
	}
	int l=2*x,r=2*x+1;
	auto&bl=b[l],&br=b[r];
	int sz=bl.size();
	vector<ll>conv(sz+1);
	for(int j=0;j<sz;j++)conv[j]=bl[j]+br[j];
	int pos=0;
	while(pos<sz&&conv[pos]<a[x])pos++;
	for(int j=sz-1;j>=pos;j--)conv[j+1]=conv[j];
	conv[pos]=a[x];
	b[x]=move(conv);
}

inline ll calc(){
	auto&B=b[1];
	int sz=B.size();
	ll x=B[(sz+1)/2-1],S=0;
	for(int i=0;i<sz;i++)S+=abs(x-B[i]);
	return S;
}

int main(){
	cin.tie(0)->sync_with_stdio(false);
	cin>>m;n=(1<<m)-1;lf=(1<<(m-1));
	for(int i=1;i<=n;i++)cin>>a[i];
	for(int i=n;i;i--)solve(i);
	cin>>q;
	for(int i=1,x,v;i<=q;i++){
		cin>>x>>v;a[x]=v;
		while(x){solve(x);x/=2;}
		cout<<calc()<<'\n';
	}
}
```
